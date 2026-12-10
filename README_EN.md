# [Project: Cursed Combat] Core Combat System Design Whitepaper

> **Document Nature**: This is a design whitepaper, not a full implementation spec. Complete values, formulas, and unreleased mechanics are iterated internally.
> **Project Status**: **Design Locked + Code Started** (logic layer, from 2026-12)
> **Engine / Platform**: Minecraft Forge 1.20.1 / Java 17
> **Current Version**: v2.0.0-Public (2026-12-10)
> **Dev Environment**: Workstation in place; logic-layer development does not require a discrete GPU
> **Document License**: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
> **Code License**: Not yet released. Planned open-source license (MIT / GPL-3.0, TBD)
> **💬 Feedback**: [Submit an Issue or open a Discussion](../../issues)

> **Terminology Note**
> This document describes mechanics using **generic, type-level terms** such as "Domain", "Cursed Technique", "Binding Vow", and "Amplification". It **does not use the character names, signature-technique names, or plot content of any specific work.**
> All values, naming, and implementations are original to this project; no unauthorized third-party art assets are included.
> Readers familiar with the genre will recognize the design lineage from the mechanics alone — **this is intentional, not an oversight.**

> **A Note on Numbers**
> This document describes **mechanic shapes only**, not specific values. Full values live in the project's internal *Numeric Master Table*, which is the single source of truth, so that no two documents ever disagree on a number.

---

## 📌 1. Vision & Pillars

### 1.1 One-Sentence Vision

Make Minecraft melee combat stop being "swing at air, subtract a fixed number" — and become a contest of **distance, validity of hit, and price paid**.

### 1.2 Three Design Pillars

| Pillar | In One Line | Where It Lives |
| :--- | :--- | :--- |
| **Risk Buys Damage** | The stronger the output, the harsher the price | Binding Vows, Overload, Burnout, Chanting |
| **Energy Is Tempo** | The energy pool is not a health bar, it is a throttle | Energy Pool, Shield, Exhaustion |
| **Space Is Rule** | Validity precedes presentation; spectacle comes from rules | Infinite Approach Field, Domain Shell |

### 1.3 Four Things We Explicitly Reject

| # | Rejected | Why |
| :---: | :--- | :--- |
| 1 | **Damage Caps** | A blanket numeric ceiling erases all design space |
| 2 | **Mutual One-Shots** | Combat degenerates into who finishes their combo first |
| 3 | **Standing Still to Cast** | Combat without movement or hit validity is just an animation |
| 4 | **Grade Inconsistency** | If values differ within the same tier, players cannot form expectations |

---

## 📜 2. Revision History

| Version | Change Summary | Design Status | Code Status |
| :--- | :--- | :--- | :--- |
| **v2.0.0-Public** | Added: six-tier grade system with cross-tier durability; Infinite Approach Field (layered deceleration / repulsion mode / phase crush); destructible domain shell; damage kinds and the resolution pipeline. Project status changed to "Code Started". | Locked | **Logic layer in progress** |
| **v1.1.0-Public** | Introduced Binding Vows, party/alliance system, body-cultivation attack-speed growth; reworked Overload judgment; fully desensitized. | Locked | Not started |
| **v0.6.3-Fix** | Fixed document consistency; completed protection rules and boundary conditions. | Designed | Not started |
| **v0.1.0** | Established base damage and energy-efficiency framework. | To be validated | Not started |

> **Note**: "Design complete" ≠ "implemented." Since v2.0.0, the logic layer (pure Java, engine-agnostic) has entered development; engine integration follows as the environment comes online.

---

## ⚙️ 3. System Overview

### 3.1 Six-Tier Grades and Cross-Tier Durability `[New in v2.0]`

**Order (weakest to strongest)**: Tier 3 → Tier 2 → Tier 1 → Semi-Special → Special → **Apex**

| # | Rule |
| :---: | :--- |
| 1 | **Cross-tier: only the higher-grade side's domain durability gains a fixed multiplier** — per-block shell HP and the total pool scale together |
| 2 | The multiplier is **fixed** and does not stack by tier gap (one tier apart = three tiers apart) |
| 3 | Judgment considers only the opponent's **highest grade**, not party composition |
| 4 | **This is not a damage bonus** — the gap reads as "you cannot break my domain," not "I hit you harder" |

> Damage-side handling is a separate mechanic (see 3.7): the suppressed side's technique damage is cut, while its melee crit chance rises sharply.

### 3.2 Damage Kinds and the Resolution Pipeline `[New in v2.0]`

**One hit can produce two numbers at once, and they take completely different paths:**

| Kind | Path | Overflow |
| :--- | :--- | :--- |
| **Regular damage** | Energy Shield → Special Artifact Shield → Body | On shield break **×10%, capped at 500 per hit**; the rest evaporates |
| **True damage** | **Bypasses both shields**, straight to Body | Applied in full |

**Pipeline (public order):**

```
Hit Validity → Mitigation → Shield Chain → True Damage → Heal (next tick) → Near-Death → Death
```

**Mitigation order is fixed:** Adaptation → Suppression → Binding Vows

**Two rules that cannot be reversed:**

| # | Rule | Why |
| :---: | :--- | :--- |
| 1 | **Mitigation before shields** | Mitigating then deducting is not the same as deducting then mitigating |
| 2 | **Shield damage first, true damage after** | With two numbers on one hit, order decides whether true damage still eats mitigation |

> **Grade does not enter the damage pipeline** — it only affects domain durability (see 3.1).

**Three non-negotiable principles:**

| # | Principle | Meaning |
| :---: | :--- | :--- |
| 1 | **Order is rule** | Same numbers, different order, different result. Changing order changes the game |
| 2 | **Compute is not apply** | "Calculate damage" and "modify health" are separate actions |
| 3 | **Single entry point** | Every technique, melee hit, and domain effect passes through one resolver. Adding a technique never touches the pipeline |

### 3.3 Infinite Approach Field (Absolute Defense) `[New in v2.0]`

**Principle: it is not "reduced damage" — it is "never arrives."**

| Item | Rule |
| :--- | :--- |
| **Range** | **Fixed sphere, no tiers, not player-adjustable** |
| **Non-sure-hit damage** | **Invalid entirely** — validity fails, this is not a numeric reduction |
| **Sure-hit source** | **Domain only** (techniques themselves carry no sure-hit property) |
| **Projectiles** | Same rule as entities; the caster's own techniques are exempt |
| **Deceleration** | Layered: speed multiplier drops in tiers as distance closes, reaching zero at contact |
| **Upkeep** | Extremely high; a typical sorcerer sustains it for only a dozen-odd seconds |
| **Innate gift** | A very few sorcerers can compress upkeep to a fraction of normal, making it near-permanent |
| **Exhaustion** | Auto-deactivates + brief stagger |
| **Visuals** | Near-transparent; **no space-distortion shaders** (performance and compatibility) |
| **Anti-clipping** | Entities in contact are slowly pushed outward on a fixed cycle |

**Why deceleration alone cannot stop melee:**

> Monster hitboxes are generally larger than one block. Deceleration only makes them *look* slow; it does not stop contact.
> **The actual rule is "the hit is invalid." Deceleration is presentation-layer support.**

**Three counters (all required):**

| Counter | Principle |
| :--- | :--- |
| **Domain** | Once expanded, **techniques fail inside the domain** — the technique sustaining the field loses power and the field collapses; domain damage is also sure-hit and cannot be evaded |
| **Amplification** | Continuous cost **neutralizes** the field for the user |
| **Close-range melee** | The field briefly fails during mode switches and attacks |

### 3.4 Repulsion Mode and Phase Crush `[New in v2.0]`

**A mode mutually exclusive with the default — trading defense for space.**

| Item | Rule |
| :--- | :--- |
| **Switch** | Exclusive with default mode; has wind-up and recovery, during which **the field also fails** — this is the opponent's window |
| **Push force** | Decays with distance: the closer, the harder the push |
| **Crush trigger** | Triggered when the pushed entity has **solid blocks directly behind it** |
| **Crush damage** | **True damage**, ignores armor, resolved on a fixed cycle |
| **Cost** | Same as default mode; crushing costs no extra |
| **Counter** | Standing in the open only gets you pushed away; Amplification or a Domain breaks it |

> **Emergent balance**: push force decays with distance while cost accumulates over time. The two curves intersect and produce a natural "stalemate distance" — discovered by players, not tuned by hand.

### 3.5 Domain Expansion and the Destructible Shell `[New in v2.0]`

**The domain is this mod's signature, and the core of its inside/outside asymmetry.**

| Item | Rule |
| :--- | :--- |
| **Price** | Expansion **forces Burnout**: no techniques during Burnout, and **the domain cannot be expanded again** |
| **Inside the domain** | **Techniques fail there as well** — for anyone inside, including the caster. Those **outside** may still use techniques against the shell |
| **Shell nature** | **Always solid; there is no pre-built door** — you must break through |
| **Fracture** | Resolved per block; one attack can break at most one cross-section |
| **Recovery** | Broken blocks **begin regrowing** after a few seconds; **recovery pauses while someone stands in the gap** |
| **Path isolation** | Breaking blocks does not drain the domain pool; attacking the pool does not repair blocks |
| **Breach** | Two routes: ① sustained output against the pool **from outside**; ② **attack the caster directly** — the domain collapses when the caster falls |

**Why this rule matters:**

> **Someone entering from outside can cut through with techniques. Someone sealed inside can only use their body.**
> The same domain runs two different rule sets for the two sides. This is the most asymmetric design in the entire mod.

### 3.6 Domain Clash and Counters `[Public]`

| Item | Rule |
| :--- | :--- |
| **Overlap** | Multiple overlapping domains resolve by spatial priority |
| **Clash form** | Both sides **drain and decay simultaneously** — a two-way countdown |
| **Source of spectacle** | Not VFX, but "two shells crushing each other while two clocks run" |
| **Counters** | Domain Amplification (continuous cost for exemption + sure-hit negation), Simple Domain |

### 3.7 Melee, Criticals, and Underdog Compensation `[Public]`

| Item | Rule |
| :--- | :--- |
| **Criticals** | Melee only; pseudo-random distribution (PRD) guarantees a trigger within a fixed number of punches |
| **Zone** | Chance to enter after a crit; the higher the combo, the harder the next trigger (anti-infinite-chain) |
| **Permanent growth** | Criticals permanently raise base damage slightly, hard-capped |
| **Attack speed** | Starts slow; higher tiers unlocked through dedicated training |
| **Underdog** | When suppressed by grade, technique damage is cut — but **melee crit chance rises sharply**, with a signature SFX |

> **Intent**: Translate "I cannot win" into "there is another way," not "my numbers are too low, give up."

### 3.8 Technique Framework: Tiers, True Damage, Binding Vows `[Public]`

**Four forms**: single-target sure-hit burst / area slash / composite ultimate / absolute defense

| Item | Rule |
| :--- | :--- |
| **True damage** | High-cost techniques carry shield-piercing true damage (skips both shields) |
| **Chant wind-up** | High-tier techniques require long chanting; movement drops sharply, non-true damage reduced |
| **Interrupt** | Excessive true damage interrupts the chant and forfeits part of the cost |
| **Binding Vows** | Deliberately expose weaknesses for numeric burst; stackable; forced cancellation permanently deducts ceilings |

**Four public vow forms:**

| Form | Cost | Gain |
| :--- | :--- | :--- |
| **Technique Disclosure** | Reveal chant progress | Higher damage on that technique |
| **Blood Feud** | Death-lock one target; sharply reduced damage to all others | Bonus damage to that target |
| **World's Despised** | Permanently forfeit partying; all factions hostile | All-damage bonus when alone |
| **Desperate Gambit** | Chant speed sharply reduced | Next designated technique's multiplier doubled |

### 3.9 Motion, Displacement, Physical Feedback `[Public]`

| Item | Content |
| :--- | :--- |
| **Lock-on** | Target lock with side dodge / backstep / forward dash |
| **Responsiveness** | High-response input; actions do not queue (no mashing for miracles) |
| **Feedback** | Heavy-hit knockback, collision-volume feedback, dedicated VFX |
| **Melee window** | The field briefly fails while attacking — the opponent's only melee entry |

### 3.10 Parties and Multiplayer `[Core System]`

| Item | Rule |
| :--- | :--- |
| **Friendly fire** | Allies immune to the leader's domain environmental damage; leader's techniques deal half damage |
| **Clash exception** | Two overlapping domains **still trigger clash judgment, including between allies** |
| **Difficulty lock** | Permanently set at character creation in single-player; servers require unanimous vote; unauthorized tampering is intercepted and logged |

---

## 📊 4. State Machine Overview

| State | Trigger | Duration / Clear | Mutual Exclusion | Visibility |
| :--- | :--- | :--- | :--- | :--- |
| **Zone** | Chance after a crit | Brief; sustained by combo | Overrides regular crit rate | Public |
| **Exhaustion** | Energy consumption threshold | Several seconds | Shield takes extra damage | Public |
| **Burnout** | Forced by domain expansion | Minutes | **Seals techniques and domains** | Public |
| **Overload** | Chance on forced Burnout repair | Extended | Interacts with Zone; causes loss of control | Public |
| **Shield Break Protection** | Instant of shield shatter | Very short (internal CD) | Independent priority; anti-sudden-death | Public |
| **Binding Vow** | Pre-combat covenant | Permanent / cleared on death | Alters global multipliers; restricts partying | Public |
| **Domain Active** | Successful expansion | Fixed duration | **Techniques disabled; melee only** | Public |
| **Amplifying** | Manually activated | Drains until exhausted | Immune to sure-hit; techniques restricted | Public |
| **Stagger** | Energy depleted / domain collapse | Very short | Cannot act | Public |

> Exact seconds, thresholds, and exclusion priorities are internal values, omitted from the public edition (see the Numeric Master Table).

---

## 📖 5. Terminology

| English | 中文 | Definition |
| :--- | :--- | :--- |
| **Cross-tier Durability** | 跨级耐久 | Fixed multiplier on the higher-grade side's domain durability (shell and pool) in a cross-tier duel. |
| **Damage Kind** | 伤害类型 | The path an instance of damage takes: Regular (both shields) or True (skips shields). |
| **Infinite Approach Field** | 无限逼近场 | Close-range absolute defense: non-sure-hit damage is invalid; speed falls as distance closes. |
| **Layered Deceleration** | 分层减速 | Distance-banded rule reducing entity and projectile speed. |
| **Phase Crush** | 相位挤压 | True damage triggered when repulsion pins a target against solid blocks. |
| **Destructible Shell** | 可破坏外壳 | A domain shell is always solid; it must be broken block by block and regrows over time. |
| **Domain Breach** | 破域 | Sustained outside output against the domain pool to break through. |
| **Zone State** | 心流 | Overloaded combat state from frequent criticals; large short-term output boost. |
| **PRD** | 伪随机保底 | Pseudo-random distribution; probability ramps to avoid extreme unlucky streaks. |
| **Exhaustion** | 疲弱期 | Brief weakened window after crossing an energy-consumption threshold. |
| **Burnout** | 熔断 | Forced lockdown after domain expansion; cannot be renewed. |
| **Overload** | 过载 | Brain over-capacity state caused by forcibly repairing Burnout. |
| **Shield Break Overflow Protection** | 破盾溢出保护 | Anti-sudden-death mechanic that attenuates and caps overflow damage on shield break. |
| **Binding Vows** | 束缚 | Covenant system trading self-imposed weakness for high output. |
| **Domain Amplification** | 领域展延 | Continuous-cost counter granting domain exemption and sure-hit negation. |
| **Underdog Compensation** | 弱者机制 | When grade-suppressed, techniques weaken but melee crit chance rises sharply. |

---

## 🗺️ 6. Roadmap

| Phase | Content | Status |
| :--- | :--- | :--- |
| **Phase 1 · Design Lock** | Mechanics and values locked (v2.0.0); whitepaper published; environment ready | ✅ **Done** |
| **Phase 2 · Logic Layer (pure Java)** | Damage pipeline, grade rules, energy pool, domain state machine, deceleration function, AI state enum | 🔄 **In progress** |
| **Phase 3 · Engine Integration** | Capability, stat binding, events, network sync, UI rendering | ⏳ Pending |
| **Phase 4 · Presentation** | Particles, damage numbers, SFX, motion system | ⏳ Pending |
| **Phase 5 · High-tier Gambits** | Domain clash, Amplification, Binding Vows, AI opponents | ⏳ Pending |

**Public milestones:**

| Milestone | Criteria | Target |
| :--- | :--- | :--- |
| **M1** | Environment runs; can enter the game | 2026-12 |
| **M2** | First technique deals expected damage | 2027-Q1 |
| **M3** | 0.5 public demo (techniques + field + counters) | 2027-Q1 ~ Q2 |
| **M4** | 0.7 domain clash + fightable AI opponent | 2027 H2 |

---

## ⚠️ 7. Known Issues & TBD

| # | Item | Note |
| :---: | :--- | :--- |
| 1 | **Multi-entity same-tick crush judgment** | Performance cost of group repulsion untested |
| 2 | **Per-block shell HP sync** | Network consistency of fractured blocks in multiplayer |
| 3 | **Clash priority values** | Balance point of simultaneous decay needs live validation |
| 4 | **Displacement hitboxes** | Clipping and snagging on complex terrain |
| 5 | **Large-domain TPS** | Server load at the moment of expansion |
| 6 | **Shader compatibility** | Custom particles and translucency under shader packs |

> All TBD items have preliminary internal plans; details are withheld until the stack is fully in place.

---

## 📢 8. Disclaimer & Feedback

1. **Performance First**: Server stability is never sacrificed. When TPS limits are hit, degraded rendering or async scheduling is used.
2. **Numeric Disclaimer**: All mechanics here are a design framework. Real behavior requires dynamic balancing on a test server once implemented.
3. **Copyright**: A personal learning and open-source technical exchange project. **No unauthorized third-party copyrighted art assets are included.** Document licensed under CC BY-NC-SA 4.0. Mechanics are described with generic terms; no character names, signature-technique names, or plot content from any specific work appear here.
4. **Feedback**: Technical suggestions welcome via Issues. Requests disconnected from the underlying framework are not accepted.
