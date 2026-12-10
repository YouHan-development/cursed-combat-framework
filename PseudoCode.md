# 核心底层逻辑伪代码（公开示例版 · v2）

> **数据来源**：`数值总表_TABLES_v2.md` **T2.1**。本文只负责「顺序与分支」，**不定义任何新数值**；所有数字后面都标了表号。
> **性质**：伪代码——**不能编译**，用途是锁死「谁先谁后」。
> **免责**：省略护甲、无敌帧、死亡重生动画、法轮独立硬直。

---

## 0. 通用约定

| 项 | 规则 | 依据 |
| :--- | :--- | :--- |
| 服务端权威 | 全部判定在服务端；客户端只做表现 | 1.11 |
| per-player 状态 | 黑闪保底计数、负载、熔断**绑玩家实例**，不做全局 | 1.8 |
| 随机源 | `ServerRandom()`，禁客户端 `Math.random()` | — |
| 一次伤害段 | 只 Roll **一次**暴击；AOE 共享一次；多段每段独立 Roll | 1.8 |
| 多段与破盾保护 | 破盾保护**只作用于「击碎护盾的那一段」** | 1.5 |
| 同一次命中的两种伤害 | 可同时产生**盾伤**与**真伤**；**盾伤先结算，真伤稍后** | 1.66 步 5 |
| 治疗 | **下一帧**才结算（察觉受伤后治，不预判） | 1.66 步 6 |
| 死亡 | **先判濒死，再判死亡重生** | 1.66 步 7 |

---

## 1. 七步管线（1.66 定稿）

```
function ResolveHit(attacker, target, hit):
    // 步 1 命中与朝向
    //   锁定只给「位置 + 朝向 + 20 格/秒近身」，不给命中
    //   ——所以第 2 步照常执行

    // 步 2 NPC 闪避 / 对抗（仅 NPC）
    if (target.isNPC and TryEvade(target, hit)):
        return MISS

    // 步 3 减伤层（顺序固定，见第 2 节）
    normal = ApplyMitigation(attacker, target, hit.normalDamage)
    trueDmg = ApplyMitigation(attacker, target, hit.trueDamage)

    // 步 4 护盾吸收（只有普通伤害进这一层）
    if (normal > 0):
        ApplyShieldChain(target, normal)

    // 步 5 真伤（比盾伤稍后一点点；跳过两层护盾）
    if (trueDmg > 0):
        ApplyTrueDamage(target, trueDmg)

    // 步 6 治疗 —— 不在本帧处理，登记到下一帧队列
    ScheduleNextFrame(target.healQueue)

    // 步 7 死亡判定：先濒死，再死亡
    if (target.Health <= 0):
        if (CanTriggerNearDeath(hit)):
            EnterNearDeath(target, hit)
            return HIT
        Kill(target)
    return HIT
```

---

## 2. 步 3 · 减伤层（顺序写死）

```
function ApplyMitigation(attacker, target, dmg):
    if (dmg <= 0) return 0

    // ① 魔虚罗适应（「这次伤害类型被不被接受」，必须在任何加成之前）
    dmg = dmg * (1 - target.AdaptationReduction)

    // ② 咒力外放（自身被压制，是环境状态）—— 真伤也吃，见 1.6
    if (IsSuppressed(attacker, target)):
        dmg = dmg * 0.5

    // ③ 束缚（双方约定，作用于最终数值）
    dmg = dmg * GetVowMultiplier(attacker, target)

    return dmg
```

> **顺序颠倒会改结论**：先算束缚再算外放，`+50%` 与 `−50%` 的结果不同（1.66）。

---

## 3. 步 4 · 护盾链（1.5 + 1.30）

**层级：能量护盾 → 法轮护盾 → 本体血量。**

```
const SHIELD_OVERFLOW_RATE = 0.10    // 1.5：溢出伤害 = 原伤害 × 10%
const SHIELD_OVERFLOW_CAP  = 500     // 1.5：单次封顶 500
const SHIELD_BREAK_STUN    = 3.0     // 1.5：破碎僵直 3 秒
const SHIELD_BREAK_BLOCK   = 3.0     // 1.5：破碎禁回 3 秒

function ApplyShieldChain(target, dmg):
    remaining = dmg

    // ── 第 1 层：能量护盾 ──
    if (target.EnergyShield > 0):
        absorbed = min(target.EnergyShield, remaining)
        target.EnergyShield -= absorbed
        remaining -= absorbed

        if (target.EnergyShield <= 0):
            target.EnergyShield = 0
            Stun(target, SHIELD_BREAK_STUN)          // 3 秒硬直
            BlockRegen(target, SHIELD_BREAK_BLOCK)   // 3 秒禁回

            // 破盾减伤：只吃「击碎护盾那一段」的溢出
            if (remaining > 0 and IsProtectionReady(target)):
                remaining = min(remaining * SHIELD_OVERFLOW_RATE,
                                SHIELD_OVERFLOW_CAP)     // 先 ×10%，再封顶 500
                StartProtectionCooldown(target)
            // 刚好打空（remaining == 0）→ 不消耗保护 CD（1.5）

    // ── 第 2 层：特殊法器护盾（法轮，1.29 / 1.30）──
    if (remaining > 0 and target.ArtifactShieldActive and target.ArtifactShield > 0):
        absorbed = min(target.ArtifactShield, remaining)
        target.ArtifactShield -= absorbed
        remaining -= absorbed

        if (target.ArtifactShield <= 0):
            target.ArtifactShield = 0
            BreakArtifactShield(target)
            // 法器独立：破法器盾不触发、也不消耗能量盾的保护 CD（1.5）

    // ── 第 3 层：本体血量 ──
    if (remaining > 0):
        ApplyTrueDamage(target, remaining)
```

**算例（1.66 原文例子）**

| 步 | 计算 | 结果 |
| :--- | :--- | :--- |
| 200% 茈打 50,000 盾 | 65,000 − 50,000 | 溢出 15,000 |
| ×10% | 15,000 × 0.10 | 1,500 |
| 封顶 | min(1,500, 500) | **500 进血** |
| 其余 | 1,000 蒸发 | — |

> **「一击 6.5 万」打到满盾目标，血只掉 500。**

---

## 4. 步 5 · 真伤（1.30 / 1.25）

```
function ApplyTrueDamage(target, dmg):
    if (dmg <= 0) return

    // 跳过能量护盾与法轮护盾
    // 不触发破盾硬直、不消耗破盾保护 CD
    safe = min(dmg, target.Health)
    target.Health -= safe

    // 真伤是「濒死」的合法死因（1.7）；物理致死不触发濒死
```

| 项 | 规则 |
| :--- | :--- |
| 触发条件 | 单次术式消耗 > 200 咒力（1.25） |
| 数值 | 术式伤害 × 10%（**御厨子斩击例外，20%**，1.13） |
| 减伤影响 | 不受护盾/破盾保护影响；**受咒力外放影响**（1.6） |
| 魔虚罗 | 无法适应（1.25） |

---

## 5. 黑闪 PRD（1.8）

```
const CRIT_BASE      = 0.001   // 1.8：初始 0.1%（未训练）
const CRIT_STEP      = 0.005   // 1.8：每未命中 +0.5%
const CRIT_PITY      = 50      // 1.8：50 拳必出
const CRIT_COOLDOWN  = 1.0     // 1.8：每秒最多 1 次

struct PRDState { int misses; }

function RollCrit(player, hit):
    if (!hit.isMelee) return false
    if (player.critCooldown > 0) return false   // 冷却锁死，不吃概率

    // ① 保底优先级最高
    if (player.misses >= CRIT_PITY):
        Reset(player); return true

    // ② 心流：由心流模块独立接管，倍率见 1.9
    if (IsInZone(player)):
        if (ServerRandom() < GetZoneCritChance(player)):
            Reset(player); return true
        return false

    // ③ 常规：按未命中次数递增
    chance = min(1.0, CRIT_BASE + player.misses * CRIT_STEP)
    if (ServerRandom() < chance):
        Reset(player); return true

    player.misses += 1
    return false

function Reset(player):
    player.misses = 0
    player.critCooldown = CRIT_COOLDOWN
```

**伤害公式（1.8）**

```
暴击伤害 = pow(基础伤害, 2.5)
基础 50 → 17,677        // 1.8
```

> **注意**：黑闪**不吃**六眼的「基础 +30」（否则 `pow(80, 2.5) = 57,243`，3.24 倍，1.27 已定）。

---

## 6. 边界用例表（自测）

| # | 用例 | 输入 | 预期 |
| :---: | :--- | :--- | :--- |
| 1 | 刚好打空护盾 | 伤害 = 剩余护盾 | 触发硬直 3s + 禁回 3s；**不消耗保护 CD** |
| 2 | 护盾溢出 | 伤害 > 护盾 | 触发硬直；溢出 **×10%，封顶 500**；消耗 CD |
| 3 | 溢出被法轮全吃 | 减伤后伤害 ≤ 法轮护盾 | **CD 已消耗**；本体不掉血 |
| 4 | 真实伤害 | `TRUE_DAMAGE` | **不碰两层护盾**；不触发硬直；不消耗 CD |
| 5 | 多段攻击 | 第 1 段破盾，第 2 段 | **仅第 1 段溢出生效减伤**；第 2 段在 CD 内吃满 |
| 6 | 法轮破盾 | 法轮护盾归零 | 触发 `BreakArtifactShield`；**不触发能量盾 CD** |
| 7 | 保底前一刻 | `misses = 49`，本次未暴击 | 正常判定；未暴击后 `misses = 50`，下一拳必暴 |
| 8 | 保底触发 | `misses = 50` | 本次必暴，`misses` 置 0 |
| 9 | 冷却内连点 | 1 秒内第 2 次命中 | **不 Roll**，直接按未暴击处理（1 秒冷却） |
| 10 | 真伤致死 | 真伤 ≥ 当前血 | 先判濒死（30%，真伤为合法死因）→ 未触发才走死亡 |
| 11 | 物理致死不濒死 | 平A 打死 | **不进入濒死判定**（1.7） |

---

## 7. 与总表的对应关系

| 本文节 | 引用表号 |
| :--- | :--- |
| 0 通用约定 | 1.8 / 1.11 / 1.66 |
| 1 七步管线 | **1.66** |
| 2 减伤层 | 1.66 步 3 |
| 3 护盾链 | **1.5** / 1.29 / 1.30 |
| 4 真伤 | 1.25 / 1.13 / 1.6 |
| 5 黑闪 PRD | **1.8** / 1.27 |
| 6 边界用例 | 1.5 / 1.66 / 1.7 |

---

**文件结束 · 伪代码 v2**
