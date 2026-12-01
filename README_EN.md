# [Project: Cursed Combat] Core Combat System Design Whitepaper (Public Edition)

> **Document Nature**: This is a design whitepaper, not a full implementation spec. Final values, formulas, and unreleased mechanics are being iterated internally.
> **Project Status**: Design Locked — awaiting code implementation (targeted start: 2027).
> **Engine / Platform**: Minecraft Forge 1.20.1
> **Current Version**: v1.1.0-Public
> **Document License**: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
> **Code License**: Not yet released. Planned open-source license (e.g., MIT / GPL-3.0).
> **💬 Feedback**: [Submit an Issue or open a Discussion](../../issues)

> **Terminology Note**: "Cursed Technique" is a generic term for supernatural skills in this framework, chosen for internal consistency. It does not refer to any specific copyrighted work.

---

## 📌 1. Vision & Pillars

### 1.1 Project Vision
This project aims to break through the numerical bottlenecks and action limitations of Minecraft's native combat, delivering a hardcore action-RPG framework featuring **"high mobility, deep player-vs-player psychology, and zero hard damage caps."** We reject the brute-force balancing style of "damage cap" or "mutual one-shot" mechanics.

### 1.2 Core Design Pillars
*   **Extreme Risk vs. Reward**: Through state machines of "Critical Hit," "Zone," "Overload," and "Binding Vows," the player is pushed to the edge between despair and burst power.
*   **Closed-Loop Energy Economy**: Shield and energy pools are not just defense — they are the throttle for combat pacing (e.g., the "Exhaustion" and "Shield Break Protection" systems).
*   **Spatial and Conceptual Rendering**: Using low-level vector math and collision detection, we recreate the pressure of "Absolute Defense" and "Domain Clash," compatible with the "Voxel Illusion" art style.

---

## 📜 2. Revision History

| Version | Change Summary | Design Status | Code Status |
| :--- | :--- | :--- | :--- |
| **v1.1.0-Public** | Introduced Binding Vows, Party/Alliance system, and Body Cultivation attack-speed growth; reworked Overload judgment; fully desensitized. | Locked | Not Started |
| **v0.6.3-Fix** | Fixed document consistency; completed protection rules and boundary conditions. | Designed | Not Started |
| **v0.1.0** | Established base damage and energy efficiency framework. | To Be Validated | Not Started |

*Note: "Design Complete" ≠ "Implemented." The project is currently in a design-frozen state; actual coding begins once hardware is ready.*

---

## ⚙️ 3. System Overview

### 3.1 Combat Motion, Lock-on, and Physical Feedback `[Public]`
*   **Design Principle**: Compensate for vanilla combat's motion weakness by introducing fighting-game-grade tactical movement and physical impact feel.
*   **Motion Framework**: Target lock-on, side dodge, backstep, and forward dash — all bound to high-responsiveness input commands (internally stress-tested).
*   **Physical Feedback**: Includes physical knockback on heavy-kill blows, collision volume feedback, and unique VFX.
*   **Body Cultivation**: Players start with low attack speed. Through dedicated training to strengthen the body, higher base attack-speed tiers can be unlocked.
*   *(Note: Displacement distance, collision volume, and chunk-loading risk of physical knockback are pending internal technical research.)*

### 3.2 Energy System and Damage Resolution Priority `[Public]`
*   **Design Principle**: A multi-tier "Energy Efficiency" system that dynamically alters shield recovery speed.
*   **Guard-Break and Anti-Unexpected-Death**: Shield break causes a brief stagger window that also blocks recovery. To prevent "cliff-edge sudden death," a **Shield Break Overflow Protection** mechanic is included.
    *   *Disclosable Boundary*: Overflow protection has independent calculation priority (unaffected by any other mechanic or multiplier) and a single-event overflow cap, preventing "high-frequency multi-hit instant-kill." True Damage ignores this reduction.
*   **Damage Priority Tree**: A strict defense-stripping pipeline (Energy Shield → Special Artifact Shield → Body HP). High-tier Cursed Techniques with True Damage have the highest penetration priority, directly hitting the body.
*   **Desperate Resonance (Weakling's Wail)**: When the energy pool gap is extreme (level suppression), the weaker side's Cursed Technique damage is severely reduced. As mechanical compensation, the weaker side's melee critical chance skyrockets under despair, accompanied by a unique wailing SFX — encouraging them to abandon ranged spell-slinging and risk melee for a comeback.

### 3.3 Critical Hit Mechanism (Melee-Exclusive) `[Public]`
*   **Design Principle**: Triggered only by melee strikes, consuming specific energy. We abandon pure RNG and introduce **Pseudo-Random Distribution (PRD)** — guaranteeing a trigger within a fixed number of punches, optimizing the player's flow experience (the mental state the "Zone" mechanic is named after).
*   **Zone State**: On a crit, there is a chance to enter "Zone." During Zone, crit chance spikes dramatically and dynamically shifts with combo count (the higher the combo, the harder the next trigger — preventing infinite chains).
*   **Permanent Growth**: Crits not only restore status but also permanently and slightly raise the player's base damage ceiling on the stat panel (hard-capped).

### 3.4 High-Pressure Gambit: Overload and Brain Damage `[Public]`
*   **Design Principle**: Releasing an ultimate skill (Domain Expansion) always comes with a penalty (technique lockdown). Players may spend resources to force-repair and shorten the penalty, but face an extremely high "Overload (Brain Damage)" risk.
*   **Overload Penalty**: When overloaded, regular output drops drastically, techniques are sealed, and an intermittent "body loss-of-control" state is triggered (e.g., action interruption, forced camera shift).
*   **Desperate Counterattack**: As compensation, the melee critical threshold during Overload is greatly loosened. If the player successfully enters "Zone" during Overload, a half-effective "Incomplete Healing" is unlocked, and Overload duration is greatly shortened.
*   *Disclosable Boundary*: A brief "weakness backlash" window exists after Overload is lifted — currently undergoing internal balance validation.

### 3.5 Domain Clash and Counter-Mechanics `[Public]`
*   **Design Principle**: Domain Expansion has an extremely high energy threshold. When multiple domains overlap, judgment follows the "spatial priority" rule (same tier: broader range wins; cross-tier: composite stats are compared).
*   **Counters**: High-level mechanisms such as "Domain Amplification" and "Simple Domain" allow the player to spend resources continuously to briefly gain exemption within an enemy domain and cancel its sure-hit effects.
*   **Adaptation Mechanic**: Special artifacts with "Analytical Adaptation" can dynamically acquire resistance by enduring specific attack types or control, until full immunity is achieved (must guard against high-frequency damage that forcibly shatters the adaptation core).

### 3.6 Cursed Technique Framework: Technique Disclosure and Binding Vows `[Public]`
*   **Tiering**: Categorized into single-target sure-hit bursts, area slashes, composite ultimates, and absolute defense.
*   **True Damage**: Skills with extremely high energy cost come with unstoppable True Damage (shield-piercing, ignores defense mechanics).
*   **Chant Wind-up**: High-tier techniques require long chanting. During chanting, movement speed drops drastically and non-True Damage taken is reduced. Excessive True Damage taken will interrupt the chant and lose part of the energy cost.
*   **🔥 Core Gambit: The Binding Vow System**
    *   **Design Principle**: Exploit your own weaknesses for extreme numerical burst.
    *   **Technique Disclosure**: Deliberately reveal your chant progress to the enemy for increased damage on that technique.
    *   **Blood Feud**: Death-lock a single target for extra damage to them — but drastically reduced damage to all other enemies.
    *   **World's Despised**: Permanently forfeit party play and trigger all-faction NPC hostility, in exchange for a high all-damage bonus when alone.
    *   **Desperate Gambit**: Sacrifice chanting speed (double wind-up) for a doubled damage multiplier on the next specific technique.
    *   *Cost and Stacking*: Multiple vows can be taken simultaneously with stacking returns. Forcibly canceling a vow permanently deducts max HP and energy ceiling.

### 3.7 High-Tier Artifacts and Special Counters `[Experimental / TBD]`
*   **Multi-state Summoning System**: Currently in early proof-of-concept; will be publicly detailed after AI pathfinding and performance validation.
*   **Deep Possession System**:
    *   **Parasitism and Price**: Special artifacts gradually parasitize the player. The parasite fights for control at specific moments, forcing HP loss.
    *   **Ultimate Crisis**: At the threshold, the body is forcibly seized — the player is pulled into an isolated space, all techniques sealed.
    *   **Life-and-Death Rescue**: In multiplayer, teammates must defeat the AI host; in single-player, a high price must be paid to reclaim the body.
*   *(Note: Involves deep network sync and low-level state locking — pending network/single-player performance validation.)*

### 3.8 Dynamic Difficulty, Party Factions, and Voice System `[Core System]`
*   **Difficulty Lock**: Permanently set at character creation in single-player; on servers, requires a unanimous vote (ties broken by server owner); except via server console, unauthorized difficulty-tampering commands are intercepted and logged.
*   **Party System**: Party panel supported. Teammates gain immunity to the party leader's own-domain environmental damage and take largely halved damage from the leader's techniques (preventing friendly fire). However, when two domains collide, the clash judgment still triggers.
*   **Emotional Burst System (Decibel Sync)**: During combat, through an external device or microphone, detect the player's environmental volume peak. High roars during hard fights or frenzied states slightly raise melee critical probability (core tech only does decibel threshold detection, no complex speech recognition).

---

## 📊 4. Core State Machine Overview

| State | Trigger | Duration / Clear | Mutual Exclusion / Interaction | Visibility |
| :--- | :--- | :--- | :--- | :--- |
| **Zone** | Probability after crit | Brief; maintained by combo | Overrides regular crit rate while active | Public |
| **Exhaustion** | Energy consumption threshold reached | Several seconds | Shield takes extra damage; True Damage up | Public |
| **Burnout** | Forced on Domain Expansion release | Several minutes | Seals techniques and domain | Public |
| **Overload** | Probability on force-repair of Burnout | Extended | Interacts with Zone; seals high-damage skills; triggers loss of control | Public |
| **Shield Break Protection** | Instant of shield shatter | Very short window (with internal CD) | Independent calculation priority; anti-sudden-death | Public |
| **Binding Vow State** | Pre-combat active covenant | Permanent / removal on death | Alters global damage multipliers; restricts partying or interaction | Public |

*Note: Specific values, state-machine thresholds, and exclusion priorities are internal core confidentiality; omitted in public edition.*

---

## 📖 5. Terminology

| Term | English | Definition |
| :--- | :--- | :--- |
| **心流 (Xinliu)** | Zone State | Overloaded combat state triggered by high-frequency crits; drastically boosts short-time output. |
| **伪随机保底 (Weisuiji baodi)** | PRD (Pseudo-Random Distribution) | A probability-increasing algorithm avoiding extreme "unlucky" experiences common with pure RNG. |
| **绝境共鸣 (Juejing gongming)** | Desperate Resonance | A passive triggered when energy-suppressed; sacrifices technique power for a spike in melee crit chance. |
| **过载 (Guozai)** | Overload | Brain over-capacity state caused by forced repair of Burnout. |
| **领域展延 (Lingyu zhanyan)** | Domain Amplification | High-tier counter; consumes resources to briefly gain exemption within an enemy domain and cancel its sure-hit effects. |
| **破盾溢出保护 (Podun yichu baohu)** | Shield Break Overflow Protection | Anti-sudden-death mechanic that reduces and caps overflow damage on shield break. |
| **束缚 (Shufu)** | Binding Vows | A covenant system trading self-imposed weaknesses for high output. |
| **拼死一搏 (Pinsi yibo)** | Desperate Gambit | A vow: sacrifice chant speed for a single devastating burst. |

---

## 🗺️ 6. Roadmap

*Aligned with revision history. The project is currently in design-frozen state, not yet in actual code development.*

*   **Phase 1: Concept Design & Environment Setup (Current)**
    *   [x] Concept, internal numeric/Lore freeze (v1.1.0)
    *   [x] Publish design whitepaper
    *   [ ] Set up Forge dev environment (pending hardware)
*   **Phase 2: Low-level Framework & White-box Prototype (Not Started)**
    *   [ ] Set up Capability, implement base stat binding and UI rendering
    *   [ ] Implement melee crit calculation and PRD
*   **Phase 3: Core Motion & Network Sync (Not Started)**
    *   [ ] Tactical motion system + basic techniques (slash, gravity/repulsion)
*   **Phase 4: High-Tier Gambit & Domain Implementation (Not Started)**
    *   [ ] Domain clash collision detection + Amplification system
    *   [ ] Binding Vow system implementation

---

## ⚠️ 7. Known Issues & TBD

*   **[TBD]** Collision box handling for motion actions on complex terrain (pending collision validation).
*   **[TBD]** Server TPS stress test on large-scale Domain expansion and terrain destruction.
*   **[TBD]** State consistency of "Forced Possession" (the Deep Possession mechanic above) between single-player and multiplayer.
*   **[TBD]** Microphone decibel detection permission compatibility across mobile OSes (iOS / Android / PC).
*   *(Note: All [TBD] items have preliminary internal plans; details withheld due to tech-stack limitations.)*

---

## 📢 8. Disclaimer & Feedback

1.  **Performance Principle**: Server performance is prioritized. If TPS constraints are hit, degraded rendering or async scheduling will be used — server stability is never sacrificed.
2.  **Numeric Disclaimer**: All mechanics mentioned are initial design frameworks. Actual performance requires dynamic balancing on a test server once the codebase is implemented.
3.  **Copyright**: This is a personal-learning and open-source technical exchange project. Contains no unauthorized third-party copyright art assets. Document licensed under CC BY-NC-SA 4.0.
4.  **Feedback Channel**: Technical suggestions welcome via Issues. Unreasonable requests disconnected from the low-level framework are not accepted.