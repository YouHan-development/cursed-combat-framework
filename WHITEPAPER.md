# Cursed Combat · Core Combat System Design White Paper

> **Document type:** Public design white paper, not a complete implementation specification.  
> **Project status:** Core framework established; engine integration, in-game testing and ongoing iteration are underway.  
> **Engine / Platform:** Minecraft Forge 1.20.1 / Java 17  
> **Document version:** v3.0.0-Public (2026-12-29, revision draft)  
> **Document license:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)  
> **Code license:** Pending formal release and determination.

This document uses generic terminology such as domains, techniques, binding vows and amplification. It does not disclose character names, proprietary technique names or plot details from specific works. The project seeks to capture the combat logic of the genre through independently designed numerical systems, rules and implementations in Minecraft. Third-party assets must be used in accordance with applicable permissions.

This document describes the structure of mechanics without disclosing complete numerical parameters, formulas or unpublished implementation details. The internal Master Balance Specification is the sole authoritative source for numerical decisions. An approved design is not necessarily implemented, and an implementation is not necessarily fully validated.

---

## 1. Vision and Design Pillars

Transform Minecraft combat from sword swings, health deductions and skill animations into spatial engagements shaped by distance, hit validation, costs and counterplay. Powerful opponents should feel genuinely intimidating, while evenly matched opponents must find openings through judgment, resource management and risk-taking.

| Pillar | Design intent |
| --- | --- |
| Risk for damage | High output requires costs such as chanting, resources, exposure or binding vows |
| Energy defines tempo | Energy reserves shape choices between offense, defense and recovery |
| Space defines rules | Distance, trajectories, collisions and domain boundaries directly affect combat outcomes |
| Mechanics before effects | Techniques are distinguished first by their mechanics, then by their visuals |
| States must be perceptible | Sound, visuals and movement communicate combat states beyond numerical displays |
| Rich presentation, restrained computation | Visual scale need not be proportional to computational cost |
| The world does not revolve around the player | The planned world has independent timelines and autonomous actors |

### 1.1 Designs We Explicitly Reject

- Replacing meaningful balance design with global damage caps; local limits and protection rules may still exist.
- Reducing evenly matched combat to unavoidable first-strike kills, without erasing legitimate differences in power between tiers.
- Reducing techniques to stationary animations, unconditional hits or particle spam.
- Disconnecting rank titles from actual attributes and combat capabilities.

## 2. Revision History

| Version | Summary |
| --- | --- |
| v3.0.0-Public | Reworked public design philosophy, combat states, spatial technique mechanics, feedback and performance architecture; updated progress and roadmap |
| v2.0.0-Public | Six-tier ranking, cross-tier durability, Infinite Approach Field, destructible domain shells and damage pipeline |
| v1.1.0-Public | Binding vows, factions, melee attack-speed progression and overload gameplay |
| v0.6.3-Fix | Documentation consistency, protection mechanics and boundary conditions |
| v0.1.0 | Fundamental damage and energy-efficiency framework |

White paper versions are independent of playable mod versions. Internal rules continue to evolve; the term “design freeze” no longer implies that every mechanic is permanently fixed.

## 3. Core Combat Systems

### 3.1 Ranking and Cross-Tier Combat

Rank is determined by actual attributes and capabilities rather than titles alone. The six-tier framework establishes combat expectations. Cross-tier domain durability receives a fixed multiplier that does not compound indefinitely with the rank gap; multiplayer evaluation follows the highest opposing rank. Domain durability, technique suppression and melee compensation are handled separately rather than treating rank as a universal damage multiplier.

### 3.2 Damage Layers and Resource Cycles

Conventional damage passes through the shield chain, while true damage follows an independent path to the target's health. Damage mitigation, shields, true damage, healing and death checks follow a unified resolution order. Shield-break overflow protection prevents unreasonable damage spikes when a shield shatters.

Damage calculation is separated from state mutation. Techniques share a core resolution framework while retaining their own hit conditions, damage patterns and defensive interactions.

Cursed energy reserves, output efficiency, shield recovery, exhaustion and healing form a resource cycle. Recovery does not guarantee unlimited endurance; players must balance offense, healing, defense and their ability to continue fighting.

### 3.3 Infinite Approach Field and Repulsion Mode

Absolute defense is not fundamentally about reducing damage, but preventing attacks that fail the required conditions from registering. Distance-based layered deceleration represents the approach process and cannot replace actual defensive validation.

The defensive field has resource costs, switching windows and counterplay. Repulsion mode changes the defensive configuration in exchange for spatial control; pushing a target against solid blocks may cause Phase Crush. Amplification and domain-related rules provide counterplay. Specific conditions follow the internal specification.

### 3.4 Domain Expansion, Burnout and Shells

Domains alter combat conditions through independent spatial rules. Innate techniques and domain-derived techniques must be distinguished rather than applying a blanket rule that disables every technique. Burnout after a domain ends, and the risks associated with repairing it, create important combat windows.

Domain shells have independent per-block durability, breaches and restoration mechanics; occupying a breach can affect restoration. Shell-block durability and the domain's overall durability pool are separate paths, not a single health value. External attacks, internal combat and the caster's condition provide different ways to break a domain.

### 3.5 Domain Clashes and Counterplay

Overlapping domains involve spatial ownership, consumption, decay and priority, not merely overlapping visual effects. A clash should convey the struggle for control over the governing rules. Simple Domain and Domain Amplification offer distinct defensive and neutralization options, with specific exemptions defined by each mechanic.

Full domain clashes still require phased implementation and multiplayer validation. A functioning individual domain does not establish that the clash system is complete.

### 3.6 Melee Combat, Critical Hits, Zone State and Progression

Melee critical hits are significant combat events, not resources that can be reliably farmed from weak targets. Probability guarantees remain available against opponents of equal or greater rank; attacking substantially weaker targets restricts the trigger probability and removes the guarantee. Zone State and consecutive hits shape short-term combat tempo, while permanent progression is subject to a character-wide cap.

Training, critical hits and other progression sources should share a common growth budget, preventing independent stacking across techniques from destabilizing balance. Attack speed, movement, target locking and action windows collectively define the scope of melee play.

### 3.7 Spatial Behavior of Techniques

Techniques are not interchangeable ranged damage buttons. Each has its own trajectory, tracking conditions, area of effect, duration and control options.

| Type | Design characteristics |
| --- | --- |
| Cutting | Actual trajectories and local tracking; high speed does not imply a guaranteed hit; some attacks may remain difficult to see |
| Marking | Melee combat establishes a target mark, which a subsequent technique consumes to track under specified conditions |
| Attraction | Can travel, stop on command and remain active; attraction and periodic damage are handled independently |
| Repulsive burst | Can be detonated manually during flight and retains distinct attack forms |
| Composite ultimate | Emphasizes preparation, chanting, movement and fusion, with trade-offs between output and opportunities to land a hit |

These are design frameworks, not a claim that every mechanic is implemented. Ordinary techniques do not automatically acquire guaranteed-hit properties through tracking.

### 3.8 Binding Vows and Risk-Taking

Binding vows exchange explicit costs for specific benefits. Revealing technique information, restricting attack targets, giving up team membership or extending chanting can all create risks. Vows should not become permanent, cost-free damage bonuses; cancellation and stacking must follow established rules.

### 3.9 Factions and Multiplayer

Factions and character types have independent relationships. Friendly fire, domain overlap and team restrictions follow their respective rules. Authoritative validation, network synchronization and fairness in multiplayer require dedicated testing; single-player performance cannot establish server capacity.

## 4. Combat States and Immersive Feedback

| State | Design purpose |
| --- | --- |
| Zone State | A short-term combat state associated with critical hits, supported by audiovisual feedback |
| Exhaustion | Recovery or defensive pressure following substantial resource consumption |
| Burnout | A window restricting innate techniques and subsequent domain expansion |
| Brain injury / Overload | Risks of forced repair and excessive strain, affecting subsequent combat capability |
| Shield-break protection | Controls damage overflow when a shield shatters |
| Binding vows | Contractual states exchanging restrictions for benefits |
| Domain / Amplification | Persistent states governing spatial rules and defensive interactions |
| Stagger | Brief action restrictions caused by specific resource or combat events |

State stacking, priorities and recovery modifiers follow the internal Master Balance Specification.

### 4.1 Dynamic Combat Interface

Normal and combat interfaces use different information densities. The cursed energy bar has an individual color and flame effects that respond to recent combat consumption. Shield and health information is displayed according to combat context. Status icons follow a consistent layout to avoid obstructing essential controls.

Zone State is communicated through changes in ambient audio, emphasized combat sounds, a glowing cursed energy bar and brief screen-edge patterns, rather than text notifications alone.

### 4.2 Intimidation Feedback (Planned)

When powerful opponents approach, distance and differences in strength trigger staged feedback. Ambient audio suppression, heartbeat, breathing and screen-edge changes convey threats. Multiple threats do not simply stack; feedback prioritizes the strongest opponent and uses cooldowns to prevent continuous disruption. This system still requires implementation and experiential validation.

## 5. Performance and Visual Architecture

### 5.1 Separating Terrain Destruction from Visual Effects

Attraction techniques process terrain directly according to range and attraction checks, without calculating individual block hardness, health or transformation chains. Repulsive burst techniques reuse direct removal while retaining explosion smoke and sound. Terrain processing rules for composite ultimates remain independent.

Attracted debris consists of client-side visual objects sampled from the actual number of destroyed blocks. Quality settings limit concurrent active objects; debris is removed upon reaching the core, and excess objects are not queued. Visual debris does not participate in collision or damage calculations. These changes have been approved but await implementation and performance validation.

### 5.2 Rendering and Compatibility

Core technique visuals use voxel or pixel-like aesthetics, supported by particles consistent with vanilla Minecraft. Priorities include controlling active object counts, batched rendering and reducing repeated scanning costs. Client-side quality settings should not alter server-side combat outcomes.

### 5.3 Performance Validation

Distinguish client FPS, frame times and server TPS. Test airborne, surface, underground, high-entity-density and multiplayer scenarios separately. Peak FPS cannot substitute for minimum FPS or stutter duration, and single-player tests cannot substitute for multiplayer synchronization validation.

## 6. World, NPCs and Story (Long-Term Plans)

City construction will proceed in stages, prioritizing the density and quality of explorable areas rather than map size alone. Ordinary NPCs are scheduled according to their active range, while interactive NPCs use reusable behavior templates.

Combat AI should account for distance, resources, counterplay windows and technique selection rather than randomly casting abilities whenever cooldowns expire. Main story events follow independent timelines and can progress in the player's absence; side quests allow players to participate and alter local outcomes.

These are plans, not delivered city, story or AI features. Specific map sizes and server capacity will be determined through testing.

## 7. Development Status and Roadmap

| Module | Current public status |
| --- | --- |
| Core logic and engine integration | In-game development and testing underway |
| Selected techniques and domain visuals | Playable content exists; fixes and optimization continue |
| Cursed energy, shields and combat UI | Implementations and interim validation exist; iteration continues |
| Zone State, recovery and other foundational states | Phased implementation and validation |
| Latest terrain and debris rework | Approved; implementation and validation pending |
| Full domain clashes, action systems and advanced AI | Not yet complete as a whole |
| Cities and story | Planning and preliminary validation |

| Milestone | Objective |
| --- | --- |
| 0.5 | Prioritize core mechanics and performance to establish a more stable playable foundation |
| 0.7 | Complete the core combat framework, representative techniques and domain mechanics for a playable milestone |
| 1.0 | Advance story and world content once core combat is stable, fulfilling the objectives of the formal release |

No unverified release dates are promised. Milestones are evaluated through actual validation rather than documentation completion or commit counts.

## 8. Glossary

| Term | Definition |
| --- | --- |
| Cross-tier Durability | Independent effect of rank differences on domain durability |
| Infinite Approach Field | Defense that prevents attacks from registering through spatial validation |
| Phase Crush | Crushing damage produced by repulsion against solid terrain |
| Domain Shell | Spatial boundary with independent durability and restoration mechanics |
| Zone State | Short-term combat state associated with critical hits |
| PRD (Pseudo-Random Distribution) | Mechanism limiting extreme random outcomes under applicable conditions |
| Burnout | State restricting technique usage |
| Overload | Risk of excessive strain caused by forced repair and similar actions |
| Binding Vows | Contracts exchanging explicit restrictions for benefits |
| Domain Amplification | Sustained resource expenditure for specific neutralization or defensive effects |
| Visual Debris | Client-side visual objects that do not participate in actual damage or collision |

## 9. Known Issues and Items Requiring Validation

- Frame times, queue throughput and server load for large-area techniques underground and in dense terrain.
- Multiplayer synchronization of individual shell-block states, breach restoration and clash priorities.
- Movement collisions, crushing and projectile validation in complex terrain.
- Consistency of resolution and recovery rules when multiple states are active simultaneously.
- Compatibility of custom particles and transparent rendering with shader environments.
- Advanced AI combat decisions, city NPC scheduling and long-term world-state maintenance.

## 10. Statements and Feedback

This document describes public design goals and interim progress. It is neither a complete implementation specification nor a delivery commitment. The internal Master Balance Specification and actual validation records serve as the authorities for rule decisions and implementation verification, respectively.

This document is licensed under CC BY-NC-SA 4.0; the code license will be determined upon formal release. The project claims no ownership of third-party works or their characters, names or assets. Asset permissions and distribution compliance must be reviewed before public release.

Reproducible technical issues and suggestions concerning mechanics are welcome through [Issues](../../issues). Performance feedback should include device specifications, the running version, test scenario and logs whenever possible.
