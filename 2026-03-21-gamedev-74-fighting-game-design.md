# Fighting Game Design — Deep Research

**Date:** 2026-03-21
**Scope:** Comprehensive survey of fighting game design systems, mechanics, netcode, archetypes, balance, accessibility, and indie development
**Confidence:** High (synthesis of primary sources, developer documentation, community wikis, and technical analyses)

---

## Table of Contents

1. [Frame Data Fundamentals](#1-frame-data-fundamentals)
2. [Hitbox and Hurtbox Systems](#2-hitbox-and-hurtbox-systems)
3. [Combo Systems](#3-combo-systems)
4. [Input Systems](#4-input-systems)
5. [Netcode for Fighting Games](#5-netcode-for-fighting-games)
6. [Character Archetypes](#6-character-archetypes)
7. [Meter and Gauge Systems](#7-meter-and-gauge-systems)
8. [Training Mode Design](#8-training-mode-design)
9. [Matchmaking and Ranked Systems](#9-matchmaking-and-ranked-systems)
10. [Platform Fighters vs Traditional Fighters](#10-platform-fighters-vs-traditional-fighters)
11. [Character Balance Philosophy](#11-character-balance-philosophy)
12. [Accessibility in Fighting Games](#12-accessibility-in-fighting-games)
13. [Indie Fighting Game Success Stories](#13-indie-fighting-game-success-stories)
14. [Sources](#14-sources)

---

## 1. Frame Data Fundamentals

### What Are Frames?

Fighting games run at a fixed tick rate — almost universally **60 frames per second (FPS)**. One frame = 1/60th of a second (~16.67ms). Frames are the atomic unit of time in fighting games. Every action, every state transition, every interaction is measured in frames. This fixed tick rate is not just a rendering concern — it is a gameplay requirement. Deterministic simulation at a locked framerate is what makes precise, reproducible interactions possible.

### The Three Phases of an Attack

Every attack in a fighting game passes through three sequential phases:

**Startup Frames**
The frames between the player pressing a button and the attack becoming capable of hitting. During startup, the character is committed to the attack but has not yet produced a threat. Fewer startup frames = faster attack. A 3-frame jab is among the fastest attacks in most games. A heavy attack might have 20+ frames of startup.

- Startup defines who wins in close-range scrambles
- Attacks with invincible startup (dragon punches, supers) bypass the vulnerability window
- Startup is the primary factor in whether an attack can be used as a "punish" (retaliating against a blocked or whiffed move)

**Active Frames**
The frames during which the attack's hitbox is present and can connect with the opponent's hurtbox. More active frames = easier to land, better for anti-airs and meaty attacks (timing an attack to hit on the opponent's first vulnerable wakeup frame).

- Moves with many active frames are forgiving on timing
- Anti-air normals often have extended active frames to catch jumping opponents
- "Meaty" attacks exploit active frames by overlapping them with the opponent's wakeup timing

**Recovery Frames**
The frames after active frames end, during which the character returns to a neutral state and cannot act. Recovery is the punishment window. If an attack misses (whiffs) or is blocked, the attacker is stuck in recovery and vulnerable.

- "Whiff punishing" = hitting an opponent during their recovery after a missed attack
- Recovery frames on block determine frame advantage/disadvantage
- Recovery frames on whiff are typically longer than recovery on block

### Frame Advantage

Frame advantage is the core concept that determines "whose turn it is." It measures the difference in recovery between the attacker and defender after a move connects (on hit or on block).

**Formula:** `Frame Advantage = (Opponent's blockstun/hitstun) - (Attacker's recovery after active frames)`

- **Positive on block (+):** The attacker recovers first. They can press another button before the defender can act. This creates "pressure" and allows for frame traps.
- **Negative on block (-):** The defender recovers first. The defender can punish if the gap is large enough (attacker used an "unsafe" move).
- **0 on block (even):** Both recover simultaneously. Neutral reset.
- **On hit:** Almost always more advantageous than on block. Hitstun > blockstun for the same move. This is what makes combos possible — the opponent is stuck in hitstun long enough for the next attack to connect.

**Practical applications:**

- A move that is **+2 on block** means the attacker can press a 4-frame jab and beat the defender's 5-frame jab (the attacker's jab effectively becomes a 2-frame move from the defender's perspective)
- A move that is **-7 on block** is punishable by any attack with 7 or fewer startup frames
- **Frame traps:** Using a plus-on-block move followed by a slightly slower move that will counter-hit if the opponent tries to press a button in the gap

### Hitstun and Blockstun

**Hitstun** is the number of frames a character is locked in a "hit reaction" animation after being struck. The defender cannot act during hitstun. Hitstun is what makes combos possible — if the attacker's next move connects before hitstun expires, it is a true combo (guaranteed, inescapable sequence).

**Blockstun** is the equivalent state when an attack is blocked. The defender is locked in a blocking animation. Blockstun is always shorter than hitstun for the same move, which is why moves are more advantageous on hit than on block.

### Additional Frame Properties

- **Invincibility frames:** Periods where a character has no hurtbox (or a specific type of invincibility, like throw invincibility or projectile invincibility). Dragon punch moves (Shoryuken) classically have invincible startup frames.
- **Armor/Super Armor:** Frames where a character can absorb hits without entering hitstun, though they still take damage.
- **Counter-hit:** If a character is struck during the startup of their own attack, they take a counter-hit, which typically results in increased hitstun, increased damage, or both.
- **Punish counter:** In SF6, hitting an opponent during recovery frames grants a "punish counter" with even greater rewards than a standard counter-hit.

Sources:
- [SuperCombo Wiki — Frame Data](https://wiki.supercombo.gg/w/Frame_Data)
- [Dustloop Wiki — Using Frame Data](https://www.dustloop.com/w/Using_Frame_Data)
- [Capcom SFV Seminar — Basics of Attacking](https://game.capcom.com/cfn/sfv/column/131432?lang=en)
- [2XKO Frame Data Guide](https://2xkocombos.com/mechanics/frame-data/)
- [The Gamer — How To Read Frame Data](https://www.thegamer.com/fighting-games-frame-data-explained/)

---

## 2. Hitbox and Hurtbox Systems

### Core Box Types

Fighting game collision is built on three fundamental box types that interact in real time:

**Hurtbox (Vulnerable Area)**
The region of a character that can receive hits. Hurtboxes follow the character's animation — when a character punches, their hurtbox extends with the arm. When they crouch, hurtboxes shrink. Key properties:

- Always present on a character (except during invincibility states)
- Shape changes every frame to match animation
- Separate hurtbox types exist for regular attacks vs throws — a throw hurtbox is typically centered on the character and does not extend with limbs
- "Low profile" moves work by shrinking the hurtbox below the opponent's hitbox (e.g., crouching under a high attack)

**Hitbox (Attack Area)**
The region that represents an attack's threat zone. Unlike hurtboxes, hitboxes only exist during the active frames of an attack. When a hitbox overlaps an opponent's hurtbox, the attack connects.

- Hitboxes do NOT need to match the visual animation exactly — this is a deliberate design choice for gameplay balance
- A move can visually look like it should hit but miss (hitbox smaller than animation), or vice versa
- Hitboxes have properties: damage, hitstun, blockstun, knockback direction, launch angle, etc.

**Collision Box (Pushbox)**
Prevents characters from overlapping. The collision box is centered on the character's body and does not extend with limbs. When two collision boxes touch, characters push each other. Some game states disable collision (crossup attacks, certain dashes), allowing characters to pass through each other.

### Collision Detection Implementation

Most fighting games use **AABB (Axis-Aligned Bounding Boxes)** — simple rectangles aligned to the screen axes. This is computationally cheap and sufficient for 2D fighting games.

**Why rectangles over circles:**
- Faster overlap checks (compare min/max on two axes)
- Better fit for character silhouettes (characters are roughly rectangular when standing)
- Easier to author and debug in animation tools

**Why not per-polygon collision:**
- 3D character models have thousands of polygons
- Per-polygon checks at 60fps would require millions of collision tests per frame
- AABB compositions (multiple rectangles per character) provide sufficient accuracy with orders-of-magnitude less computation

**Collision check count per frame:** `(number of hitboxes) x (number of hurtboxes)` — with compositions of 5-10 boxes per character, this stays manageable.

### Hitbox Data Per Frame

Each animation frame stores:
- List of hurtbox rectangles (position, size)
- List of hitbox rectangles (position, size) — only during active frames
- Collision box (position, size)
- Hitbox properties (damage, hitstun, blockstun, knockback vector, hit type)
- Special flags (invincibility type, armor, airborne state)

### Advanced Hitbox Concepts

**Clash Boxes:** Some games define special boxes that, when two hitboxes overlap simultaneously without touching hurtboxes, cause a "clash" (both attacks cancel out). This is distinct from a trade (both attacks hit each other's hurtboxes).

**Proximity Guard / Proximity Block:** Some games use invisible "proximity boxes" around attacks. When the opponent is within proximity range, they enter a blocking animation automatically if holding back, even before the hitbox reaches them. This affects spacing and movement options.

**Projectile Hitboxes:** Projectiles have their own hitbox/hurtbox combinations. A fireball has a hitbox (to hit the opponent) and a hurtbox (so it can be destroyed by other projectiles or certain attacks). Projectile interactions (clashing, passing through, absorbing) are defined by box interactions.

**Cross-up Detection:** When an attack hits from behind (the attacker jumps over the defender), the defender must block in the opposite direction. This is determined by the relative positions of hitbox and hurtbox at the moment of contact.

Sources:
- [Capcom SFV Seminar — The Basics of Boxes](https://game.capcom.com/cfn/sfv/column/131422?lang=en)
- [Gamedeveloper — Hitboxes and Hurtboxes in Unity](https://www.gamedeveloper.com/design/hitboxes-and-hurtboxes-in-unity)
- [Ask a Game Dev — Why are hitboxes a thing?](https://askagamedev.tumblr.com/post/166361339146/a-question-on-hitboxes-why-are-hitboxes-a)
- [GameMaker — Hitboxes and Hurtboxes](https://developer.amazon.com/docs/gamemaker/hitboxes-hurtboxes.html)
- [Andrea Jens — I Wanna Make a Fighting Game Part 4](https://andrea-jens.medium.com/i-wanna-make-a-fighting-game-a-practical-guide-for-beginners-part-4-2021-update-4c26f6964179)

---

## 3. Combo Systems

### What Is a Combo?

A combo is a sequence of attacks where, once the first hit connects, the remaining hits are guaranteed (the opponent cannot block or escape until the sequence ends). The opponent is trapped in hitstun for the duration. Combos were originally an accidental discovery — in Street Fighter II, players found they could cancel the animation of a normal attack into a special move faster than the opponent could recover from hitstun.

### Core Combo Mechanics

**Links**
A link is a combo where the attacker waits for the first attack's full animation (startup + active + recovery) to complete, then inputs the next attack during the remaining hitstun. The timing window is determined by:

`Link window = Hitstun remaining - Next move's startup frames`

Links are the hardest combo type to execute because the input window is often 1-3 frames (16-50ms). Street Fighter IV was notorious for 1-frame links. Street Fighter V introduced a 3-frame input buffer to make links more accessible.

**Cancels**
A cancel interrupts the recovery of one move by starting another move immediately. The attacker does not wait for the first move to fully recover — they "cancel" the remaining animation. Types of cancels:

- *Normal cancel:* Cancel a normal attack into a special move (Ryu's crouching MK into Hadouken)
- *Special cancel:* Cancel a special move into a super move
- *Jump cancel:* Cancel a normal into a jump (common in anime fighters)
- *Dash cancel:* Cancel recovery into a dash (Roman Cancel in Guilty Gear, FADC in SFIV)
- *Kara cancel:* Cancel the very early startup frames of one move into another, inheriting the first move's forward momentum

**Chain Combos (Magic Series)**
A system where normal attacks can be chained from weaker to stronger by pressing buttons in sequence: Light → Medium → Heavy → Special. The recovery of each move is automatically cancelled into the next. Marvel vs. Capcom popularized this system. Chains are more lenient than links because the game automatically handles the cancel timing.

**Target Combos (Dial-A-Combo)**
Pre-defined sequences of specific buttons that combo when pressed in order. The game recognizes the sequence and automatically chains the moves. Mortal Kombat's combo system is built primarily around dial-a-combos. These have fixed sequences — players cannot improvise within them.

**Juggles**
Attacking an airborne opponent who has been launched. Juggle combos require the attacker to track the opponent's falling trajectory and time attacks to connect before they land. Key juggle mechanics:

- *Launch attack:* An attack that sends the opponent airborne (Tekken's hopkick, Marvel's launcher)
- *Juggle points:* Some games assign a limited number of hits allowed during a juggle state
- *Gravity scaling:* The opponent falls faster with each subsequent hit, eventually making follow-ups impossible
- *Off-the-ground (OTG):* Hitting an opponent who has landed but not yet recovered — some games allow this, others do not

**Resets**
Intentionally ending a combo early and starting a new mixup situation. Rather than completing the full combo for guaranteed but scaled damage, the attacker drops the combo and forces the opponent to guess (block high/low, left/right). If the guess is wrong, the attacker starts a fresh combo with no damage scaling. Resets are a high-risk, high-reward strategy.

### Combo Limiters and Infinite Prevention

Without limiters, optimal play would devolve into touch-of-death combos. Games use multiple overlapping systems:

**Damage Scaling (Proration)**
Each subsequent hit in a combo deals reduced damage. Implementation varies:

- *Incremental:* SFIV starts at 100% and reduces by 10% per hit (3rd hit = 80%, 4th = 70%, etc.)
- *KOF:* 5% reduction per hit (gentler curve, longer combos viable)
- *Multiplicative:* Anime fighters (BlazBlue, Under Night) use per-move multipliers that compound. A move with 80% proration followed by one with 90% = 72% total scaling.
- *Starter proration:* The first move in the combo sets the initial scaling value. Starting with a light attack (low proration starter) reduces damage for the entire combo. Starting with a heavy attack or counter-hit preserves more damage.

**Hitstun Decay**
The amount of hitstun each attack inflicts decreases as the combo progresses. Eventually, hitstun becomes too short for any follow-up to connect, naturally ending the combo. Implementations:

- *Timer-based:* BlazBlue CF and DBFZ use combo timers that reduce hitstun as time passes. Timers pause during hitstop (the freeze frame on impact).
- *Tally-based:* Persona 4 Arena tracks accumulated combo values. As the tally rises, hitstun decreases.
- *Starter-dependent:* BlazBlue varies the hitstun decay rate based on what move started the combo.

**Gravity Scaling**
Airborne opponents fall faster with each subsequent hit, making juggle follow-ups progressively harder. Guilty Gear +R ties gravity to hitcount. Strive applies progressive gravity throughout combos.

**Pushback Scaling**
Each hit pushes the opponent further away, eventually putting them out of range for further attacks. This is a subtle limiter — it makes combos "feel" like they naturally end rather than being artificially cut off.

**Same-Move Proration**
Reusing the same move in a combo incurs additional scaling penalties. Under Night applies this to every move. BlazBlue restricts it to special moves only.

**Hard Limits**
- *Combo breaker:* Killer Instinct and MK allow the defender to input a specific command to break free mid-combo, resetting to neutral
- *Burst:* Guilty Gear and BlazBlue give the defender a limited-use "burst" that interrupts combos with an invincible attack
- *Infinite Prevention System (IPS):* Skullgirls prevents the same button from being used twice in a combo chain. If the rule is violated, the opponent receives a free burst. Skullgirls also limits combos to one OTG and one wallbounce per combo.
- *Hit/time limit:* Some games simply cap the maximum number of hits or combo duration

Sources:
- [In Third Person — Understanding Combo Systems Part 1](https://inthirdperson.com/2011/08/18/universal-fighting-game-guide-understanding-combo-systems-part-1-the-elements/)
- [In Third Person — Understanding Combo Systems Part 2](https://inthirdperson.com/2011/09/18/universal-fighting-game-guide-understanding-combos-systems-part-2-putting-it-all-together/)
- [Gamedeveloper — The Design of Combos and Chains](https://www.gamedeveloper.com/design/the-design-of-combos-and-chains)
- [SuperCombo Wiki — Combo Theory](https://srk.shib.live/w/Combo_Theory)
- [Dustloop Wiki — Infinite Prevention and Combo Mechanics](https://www.dustloop.com/w/User:Slimegirl-scientist/Infinite_Prevention_and_Combo_Mechanics)
- [Street Fighter Wiki — Damage Scaling](https://streetfighter.fandom.com/wiki/Damage_Scaling)
- [FightingGameGuide — How Combos Work](https://fightinggameguide.com/combo.html)

---

## 4. Input Systems

### Numpad Notation

The universal notation system for fighting game inputs, derived from the layout of a keyboard numpad. This system is language-agnostic and unambiguous:

```
7 8 9     ↖ ↑ ↗
4 5 6  =  ← N →
1 2 3     ↙ ↓ ↘
```

- `5` = neutral (no direction)
- `6` = forward, `4` = back (always assumes character faces right)
- `2` = down, `8` = up
- Diagonals: `1` = down-back, `3` = down-forward, `7` = up-back, `9` = up-forward

**Button notation** varies by game but commonly: `P` (punch), `K` (kick), `S` (slash), `H` (heavy), `L/M/H` (light/medium/heavy).

**Community conventions:**
- Tekken community uses numbers for attack buttons (1=LP, 2=RP, 3=LK, 4=RK), not directions
- Mortal Kombat community uses directional words (back, forward, down) + numbered buttons
- Anime fighting game community (Guilty Gear, BlazBlue) primarily uses numpad notation

### Motion Inputs

Special moves require directional sequences combined with button presses. The common motion input types:

**Quarter Circle Forward (QCF / 236)**
Down → Down-Forward → Forward + Button. The "fireball motion." The most fundamental motion input. The stick traces a 90-degree arc along the bottom-right of the gate.

**Quarter Circle Back (QCB / 214)**
Down → Down-Back → Back + Button. Reverse fireball motion.

**Dragon Punch (DP / 623)**
Forward → Down → Down-Forward + Button. The "Shoryuken motion." More complex because it requires a forward input, a return to down, then a diagonal. This is intentionally harder to execute because DP moves are typically powerful invincible reversals.

**Half Circle (41236 / 63214)**
A 180-degree arc. Used for command grabs and supers. Requires more deliberate input.

**Full Circle (360)**
A complete rotation of the stick. Used exclusively for grappler command throws (Zangief's SPD). Difficult because passing through the up direction causes a jump — players must buffer the 360 during another animation or execute it fast enough to complete before the jump startup begins.

**Charge Inputs ([4]6 / [2]8)**
Hold a direction for a minimum number of frames (typically 40-60 frames, ~0.67-1 second), then press the opposite direction + button. Charge characters (Guile, Chun-Li in older games) build their gameplan around maintaining charge while moving and attacking. Charge inputs create a fundamentally different playstyle — the player must plan their positioning around charge requirements.

**Double Quarter Circle (236236 / 214214)**
Two consecutive quarter circles. Standard input for super/ultimate moves. More demanding execution signals the move's power level.

### Input Buffer System

The input buffer is the window of frames during which the game accepts and queues inputs before they are needed. Without a buffer, inputs would need to be frame-perfect.

**Direction buffer:** Each direction in a motion has a buffer window — typically 12-15 frames in Street Fighter V. This means you have ~200-250ms between each directional input in a motion before the sequence expires.

**Button buffer:** After completing a motion, there is a window to press the attack button. This is typically shorter (3-8 frames).

**Negative edge:** Some games register special moves on button release as well as button press. This effectively doubles the input window for special moves.

### Input Detection Algorithm

A typical implementation for detecting motion inputs:

1. Maintain a circular buffer of the last N frames of directional input (N = buffer window size)
2. When an attack button is pressed, scan the buffer backwards
3. For each required direction in the motion (in reverse order), search for a matching input within the allowed time window
4. If all directions are found in correct order within their respective windows, the motion is valid
5. Return the highest-priority matching motion (longer/more complex motions take priority over shorter ones)

**Input priority:** When multiple motions are valid simultaneously (e.g., a QCF input contains a DP input within it), the more complex motion takes priority. Some games (SNK titles) use "long-cut" detection — inserting extra directions to force a specific interpretation.

**Fuzzy matching:** Many games accept adjacent directions as valid substitutes. For example, a QCF (236) might accept 2, 23, 3, 36, 6 — as long as the general arc is completed. This makes execution on analog sticks more forgiving than pure digital would be.

### Simultaneous Input Handling

When multiple buttons are pressed on the same frame:
- **Throw:** Typically mapped to two buttons pressed simultaneously (LP+LK in Street Fighter)
- **Macro inputs:** Some games allow mapping two-button combinations to a single button
- **Priority system:** When two actions would conflict, a priority hierarchy resolves the ambiguity (special moves > normal moves > throw > block, typically)
- **Plinking (Priority Linking):** An advanced technique where pressing a higher-priority button one frame after a lower-priority button causes the game to register both, effectively doubling the input window for a link combo

Sources:
- [Dustloop Wiki — Notation](https://www.dustloop.com/w/Notation)
- [CritPoints — How to Code Fighting Game Motion Inputs](https://critpoints.net/2025/02/05/how-to-code-fighting-game-motion-inputs/)
- [infil.net — Numpad Notation](https://glossary.infil.net/?t=Numpad+Notation)
- [SNK Wiki — Inputs](https://snk.fandom.com/wiki/Inputs)
- [DEV Community — Fighting Game Notation Made Easy](https://dev.to/dgvall/fighting-game-notation-made-easy-472n)

---

## 5. Netcode for Fighting Games

### Why Netcode Matters More in Fighting Games

Fighting games are uniquely sensitive to network latency because:
- Interactions happen at 60fps — a single frame (16.67ms) can determine the outcome
- Players need to react to visual information in real-time (anti-airs require ~15-20 frame reactions)
- Combo execution requires frame-precise timing
- The 1v1 format means both players directly experience any degradation

### Delay-Based Netcode

The simpler and older approach. Both players' inputs are delayed by a fixed number of frames to account for network transmission time.

**How it works:**
1. When a player presses a button, the input is not applied for N frames (where N is calculated based on ping)
2. During those N frames, the input is transmitted to the opponent
3. Both players execute the same inputs on the same frame — perfect synchronization
4. If a packet is late, the game freezes (waits) until the input arrives

**Advantages:**
- Perfect consistency — what you see is exactly what happened
- Simple to implement — no state serialization required
- No visual artifacts or teleporting

**Disadvantages:**
- Input delay increases with ping. At 100ms ping, ~3 frames of added delay on top of any native input lag
- Late packets cause the game to freeze/stutter — extremely disruptive
- Combo timing changes based on connection quality
- Makes the game feel "underwater" at higher latencies
- Reactive play becomes impossible at high delay values

### Rollback Netcode (GGPO)

GGPO (Good Game, Peace Out) was created by Tony Cannon in 2009 and has become the gold standard for fighting game netcode. It was open-sourced in 2019 under the MIT license.

**Core mechanism:**

1. **Predict:** When remote player input has not arrived, the game predicts their input (using "sticky inputs" — assume they continue doing whatever they did last frame). Since inputs at 60fps rarely change frame-to-frame, this prediction is correct the vast majority of the time.

2. **Simulate:** The game advances immediately using the predicted input — no waiting. The local player experiences zero additional input delay beyond what is explicitly configured.

3. **Verify:** When the actual remote input arrives, compare it to the prediction.

4. **Rollback (if mispredicted):** If the prediction was wrong:
   - Load the last known-correct game state (save state)
   - Re-simulate all frames from that point with the correct inputs
   - Fast-forward to the current frame
   - Render the corrected state

5. **Continue:** Resume normal prediction and simulation

**Technical requirements for rollback:**

- **Deterministic simulation:** Given identical inputs, the game must produce identical results on all machines. No floating-point inconsistencies, no uncontrolled randomness, no frame-rate-dependent physics.
- **State serialization:** The entire game state must be saveable and loadable efficiently. Ideally, the game state is a single contiguous memory block that can be memcpy'd.
- **Fast simulation:** The game must be able to re-simulate multiple frames within a single render frame. At 60fps with 3 frames of input delay and 300ms latency support, the game needs to resimulate up to 15 frames in 16.67ms — only ~1.1ms CPU budget per simulation frame.
- **Fixed tick rate:** The simulation must run at a constant rate independent of rendering.

**Input delay + prediction balance:**
Rollback does not eliminate input delay entirely. Implementations use a hybrid approach:

| Latency | Strategy |
|---------|----------|
| < 50ms | Pure input delay (1-2 frames). Prediction unnecessary. |
| 50-150ms | Low input delay (2-3 frames) + prediction for remaining frames |
| > 150ms | Higher input delay required. Prediction beyond ~100-150ms becomes unplayable due to frequent mispredictions |

**Visual artifact mitigation:**

- **Startup frame exploitation:** Because attacks have startup frames (anticipatory animation before the active hitbox appears), mispredictions during startup are visually subtle. The opponent might skip a few startup frames but still sees the critical active frames.
- **Input decay:** Instead of assuming the remote player maintains their exact input, gradually reduce predicted movement intensity over frames. This makes mispredictions less dramatic (slight undershoot vs. teleportation).

**Audio handling:**
Sound effects and music present challenges because audio state is difficult to serialize. Common approach: track only flags indicating which sounds should play, then trigger/cancel sounds during rollback reconciliation rather than trying to save/restore audio buffer state.

**The spiral of death:**
If resimulation takes too long (exceeds the 16.67ms frame budget), the game falls behind, requiring even more rollback next frame, cascading into performance collapse. This is the primary engineering risk of rollback netcode.

**Prediction limitations:**
Prediction beyond 100-150ms (~6-9 frames) becomes unplayable. At that point, mispredictions are frequent enough that the game feels chaotic — characters teleport, attacks appear and disappear, blocking becomes unreliable.

### Delay-Based vs Rollback: Direct Comparison

| Property | Delay-Based | Rollback |
|----------|------------|----------|
| Input feel | Sluggish at high latency | Responsive at moderate latency |
| Visual consistency | Perfect | Occasional artifacts on misprediction |
| Implementation complexity | Low | High (determinism, serialization, resimulation) |
| Packet loss handling | Freeze/stutter | Graceful degradation (prediction fills gaps) |
| Combo execution | Timing shifts with latency | Timing feels like local play |
| CPU requirements | Normal | High (resimulation budget) |
| Community preference | Nearly universally disliked | Strongly preferred by FGC |

### Notable Implementations

- **GGPO SDK:** Open-source (MIT), C++, peer-to-peer. Used by Skullgirls, Them's Fightin' Herds (via Z-Engine), and many indie fighters
- **Guilty Gear Strive:** Arc System Works implemented their own rollback for Strive after community pressure (previous GG games used delay-based)
- **Street Fighter V → 6:** SFV launched with poor netcode (technically rollback but badly implemented). SF6 launched with significantly improved rollback
- **Tekken 8:** Uses rollback netcode, a first for the 3D Tekken series
- **Rivals of Aether 2:** Moved from peer-to-peer to server-based rollback with third-party matchmaking

Sources:
- [GGPO.net](https://www.ggpo.net)
- [SnapNet — Netcode Architectures Part 2: Rollback](https://www.snapnet.dev/blog/netcode-architectures-part-2-rollback/)
- [GitHub — pond3r/ggpo](https://github.com/pond3r/ggpo)
- [Wikipedia — GGPO](https://en.wikipedia.org/wiki/GGPO)
- [PlayStation — Why is Rollback Netcode Better](https://compete.playstation.com/en-us/all/articles/why-is-rollback-netcode-better-for-fighting-games)
- [Gamedeveloper — Online Multiplayer the Hard Way](https://www.gamedeveloper.com/game-platforms/online-multiplayer-the-hard-way)
- [Mike Z — Let's Talk About Rollbacks](http://mikezsez.blogspot.com/2019/11/lets-talk-about-rollbacks.html)

---

## 6. Character Archetypes

### The Core Four

Fighting game characters are built around archetypes that define their strategic identity. The four foundational archetypes create a rough rock-paper-scissors dynamic:

**Rushdown**
- **Goal:** Get in the opponent's face and overwhelm with relentless offense
- **Strengths:** Fast movement speed, quick attacks, strong mixups, high combo damage, frame traps
- **Weaknesses:** Low health, poor range, weak projectiles or none, vulnerable when kept at distance
- **Gameplan:** Close distance quickly, establish pressure, force the opponent to guess (high/low, left/right, throw/strike)
- **Examples:** Cammy (SF), Millia Rage (GG), Xiaoyu (Tekken), Fox (Smash)
- **Counter matchup:** Beats zoners (can get past projectiles), loses to grapplers (high-risk close range)

**Zoner**
- **Goal:** Control space and keep the opponent at a distance they cannot threaten from
- **Strengths:** Strong projectiles, long-range normals, good anti-air attacks, stage control tools (traps, setups)
- **Weaknesses:** Weak up close, slow normals at close range, poor reversal options, limited combo damage without meter
- **Gameplan:** Wall the opponent out with projectiles and pokes. Force them to take risks to approach. Punish those risks.
- **Examples:** Dhalsim (SF), Axl Low (GG), Samus (Smash), Deadshot (Injustice)
- **Counter matchup:** Beats grapplers (can keep them at range indefinitely), loses to rushdown (can bypass projectile walls)

**Grappler**
- **Goal:** Get one grab and deal devastating damage
- **Strengths:** Extremely high damage per interaction (command throws do massive damage), high health, armor on certain moves, strong close-range mixups (strike vs throw)
- **Weaknesses:** Slowest movement in the cast, poor range, limited approach options, vulnerable to being zoned out, command throws require very close range
- **Gameplan:** Slowly close distance while absorbing punishment. Once in range, force a 50/50 between strike and command throw. Each correct read deals 30-50% of the opponent's health.
- **Examples:** Zangief (SF), Potemkin (GG), King (Tekken), Incineroar (Smash)
- **Counter matchup:** Beats rushdown (one grab outdamages their pressure), loses to zoners (cannot close distance)

**All-Rounder (Shoto)**
- **Goal:** Adapt to the opponent's strategy and play a balanced, fundamental game
- **Strengths:** Decent speed, solid range, fireball for zoning, uppercut for anti-air, capable combos, no glaring weakness
- **Weaknesses:** No overwhelming strength — every tool is "good enough" but not dominant. Can be outperformed by specialists in their area of expertise.
- **Gameplan:** Play fundamentals — spacing, whiff punishing, anti-airing, fireball zoning when advantageous, pressure when close. Adapt to the opponent rather than forcing a single strategy.
- **Examples:** Ryu/Ken (SF), Sol Badguy (GG), Kazuya (Tekken), Mario (Smash)
- **Counter matchup:** Goes roughly 50/50 with all archetypes. Wins through superior fundamentals and adaptation, not matchup advantage.

### Extended Archetypes

Beyond the core four, fighting games feature specialized sub-archetypes:

**Puppet Character**
Controls two characters simultaneously — a main fighter and a secondary "puppet" that acts independently. The puppet can attack from different angles, creating sandwich pressure and unblockable setups. Extremely high skill ceiling but among the hardest characters to play.
- Examples: Carl Clover (BlazBlue), Rosalina & Luma (Smash), Zato-1 (GG), Ms. Fortune (Skullgirls)

**Stance Character**
Has multiple fighting stances, each with different movesets. Switching stances mid-combo or mid-pressure creates unique mixup opportunities. Requires learning effectively 2-3 characters worth of moves.
- Examples: Lei Wulong (Tekken), Gen (SF4), Hwoarang (Tekken)

**Trap/Setup Character**
Places traps, summons, or environmental hazards on the screen that persist and affect the opponent's movement options. Wins by controlling space through persistent threats rather than direct attacks.
- Examples: Venom (GG), Peacock (Skullgirls), Snake (Smash), Bedman (GG Strive)

**Setplay Character**
Optimized for knockdown → mixup loops. Combos lead to hard knockdowns, and the character has strong okizeme (wakeup pressure) tools that force the opponent to guess repeatedly.
- Examples: Menat (SFV), Ibuki (SF), Eddie (GG), Akuma (SF)

**Mixup Character**
Mobile, unpredictable characters with tools to make their offense ambiguous. They sacrifice raw damage for the ability to force more guessing situations.
- Examples: El Fuerte (SFIV), Faust (GG), Arakune (BlazBlue)

**Bait & Punish**
Characters who excel at creating space, whiff punishing, and counter-attacking. They prefer to let the opponent make mistakes rather than forcing offense.
- Examples: Whip (KOF), Ramlethal (GG Strive in neutral), Nagoriyuki (GG Strive)

### Archetype Balance Triangle

The classic archetype interaction is:
- **Rushdown > Zoner** (can get past projectiles and pressure)
- **Zoner > Grappler** (can keep grappler at bay indefinitely)
- **Grappler > Rushdown** (one grab outdamages entire pressure sequences)
- **All-Rounder ≈ Even** with all (wins through fundamentals, not matchup)

This is a simplification — real matchup dynamics are far more nuanced — but it is the design foundation that ensures each archetype has a role and no single strategy dominates.

Sources:
- [FrayTools Wiki — Character Archetypes](https://fraytools.fandom.com/wiki/Character_Archetypes)
- [Shoryuken Forums — List of Fighting Game Archetypes](https://archive.supercombo.gg/t/list-of-fighting-game-archetypes/143553)
- [PlayStation — What is a Puppet Character](https://compete.playstation.com/en-us/all/articles/what-is-a-puppet-character-fighting-games-archetype-fgc-concept-guide)
- [CritPoints — How to Pick a Fighting Game Character](https://critpoints.net/2023/06/03/how-to-pick-a-fighting-game-character/)
- [CBR — What Newcomers Should Know About Each Archetype](https://www.cbr.com/what-newcomers-should-know-about-each-fighting-game-archetype/)

---

## 7. Meter and Gauge Systems

### Overview

Meter systems are the resource economy of fighting games. They gate access to powerful moves, create strategic decision-making around spending vs saving, and differentiate offense from defense. The evolution from simple super meters to complex multi-resource ecosystems is one of the most significant design trends in modern fighting games.

### Historical Evolution

**Generation 1: Single Super Meter**
- Samurai Shodown (1993) introduced the first super meter — it filled as the character took damage (rage mechanic)
- Super Street Fighter II Turbo (1994) popularized the format: meter fills on dealing damage, spent on a single super combo
- Simple binary decision: save meter for super, or don't

**Generation 2: Multi-Level Meters**
- Street Fighter Alpha series introduced a 3-level meter. Players could spend 1, 2, or 3 bars for supers of increasing power
- Darkstalkers introduced EX moves (called ES moves): powered-up versions of special moves costing one bar. This was the origin of the "meter for enhanced specials" concept.
- Created the first meaningful meter economy: spend small amounts on EX moves for immediate advantage, or save for a devastating super

**Generation 3: Multiple Resource Systems**
- Guilty Gear introduced Tension (offense), Burst (combo escape), and RISC (vulnerability gauge) as separate resources
- BlazBlue added Heat, Burst, Barrier, and Overdrive as interacting systems
- Modern games typically have 2-4 distinct resources with different gain/spend mechanics

### Modern Resource Systems in Detail

**Street Fighter 6 — Drive Gauge**
The Drive Gauge is a 6-bar resource that starts full every round and regenerates slowly. It is spent on five distinct mechanics:

| Mechanic | Cost | Function |
|----------|------|----------|
| Drive Impact | 1 bar | Armored attack that absorbs one hit. Wall splats on hit near corner. |
| Drive Parry | Passive drain | Hold to auto-parry attacks. Perfect parry (frame-precise) freezes opponent. |
| Overdrive (EX) | 2 bars | Enhanced special moves with better properties. |
| Drive Rush | 1-3 bars | Cancel into a forward dash. Enables extended combos and pressure. |
| Drive Reversal | 2 bars | Defensive reversal from blockstun. |

**Burnout State:** If the Drive Gauge is fully depleted, the character enters Burnout — they cannot use any Drive mechanics, take chip damage on block, and are stunned by Drive Impact against a wall. Burnout lasts until the gauge fully regenerates.

**Design insight:** The Drive Gauge creates inherent tension between offense (Overdrive, Drive Rush) and defense (Parry, Reversal). Every defensive action costs the same resource needed for offense. This forces constant resource management decisions.

**Guilty Gear Strive — Tension + Burst + RISC**

| Resource | Gain | Spend | Notes |
|----------|------|-------|-------|
| Tension | Attacking, moving forward, being close to opponent | Overdrives (supers), Roman Cancel, Faultless Defense | "Tension Pulse" — passive gain rate increases for aggressive play, decreases for defensive play |
| Burst | Gradually over time, faster with Positive Bonus | Gold Burst (offensive — grants full Tension on hit), Blue Burst (defensive — escape combos) | Limited use. Season 3 changed Burst economy dramatically with Positive Bonus refill |
| RISC | Fills when blocking attacks | N/A — automatically consumed when hit while RISC is high | High RISC = guaranteed counter-hit on first hit. Rewards the attacker for sustained pressure |

**Under Night In-Birth — GRD + Vorpal + EXS**
One of the most complex meter systems in fighting games:

- **GRD (Grind Grid):** A tug-of-war meter that shifts toward the player who is playing better (advancing, blocking successfully, landing attacks). When a player has more GRD, they are in "Vorpal" state.
- **Vorpal:** Grants access to Chain Shift (a powerful cancel tool) and increases damage. The GRD advantage cycles every few seconds.
- **EXS:** Traditional super meter used for EX moves and supers. Can be gained from GRD through Chain Shift conversion.
- **Design insight:** GRD rewards moment-to-moment play quality, not just landing hits. Even blocking well and maintaining good positioning shifts the resource in your favor.

### Meter Design Principles

**Gain mechanics should reinforce desired playstyle:**
- Tension Pulse in Guilty Gear rewards aggressive forward movement, discouraging passive play
- GRD in Under Night rewards "playing well" broadly — approaching, blocking, landing hits
- Drive Gauge in SF6 starts full and depletes — the question is not "how do I gain?" but "how do I spend wisely?"

**Spend options should create meaningful tradeoffs:**
- EX move now vs super later (SF traditional)
- Offense vs defense (SF6 Drive Gauge)
- Burst to escape combo now vs save Burst for a critical moment later (GG)

**Static vs Dynamic resources:**
- Static: Predictable, limited spending options (classic SF super meter)
- Dynamic: Actively churned, broader impact on gameplay flow (GRD, Drive Gauge)
- Best systems combine both — static resources for long-term strategy, dynamic for moment-to-moment decisions

### Install Mechanics

An "install" is a temporary power-up mode activated by spending meter. During install:
- The character gains new moves, enhanced properties, or increased stats
- There is typically a time limit or a "use it or lose it" drain
- Examples: V-Trigger in SFV, Overdrive in BlazBlue, Devil Jin transformation in Tekken

Installs create dramatic momentum swings and reward players for managing meter effectively throughout the round.

Sources:
- [Dustloop Wiki — Resources in Fighting Games](https://www.dustloop.com/w/User:Slimegirl-scientist/Resources_in_Fighting_Games)
- [Giant Bomb — Super Meter](https://www.giantbomb.com/super-meter/3015-1013/)
- [Street Fighter Wiki — Super Combo Gauge](https://streetfighter.fandom.com/wiki/Super_Combo_Gauge)
- [Street Fighter 6 — Drive Gauge Explained](https://www.theloadout.com/street-fighter-6/drive-gauge-system-explained)
- [infil.net — Fighting Game Glossary](https://glossary.infil.net/?g=MB)

---

## 8. Training Mode Design

### Purpose and Importance

Training mode is the gym of fighting games — where players develop muscle memory, test theories, learn matchups, and optimize combos. A well-designed training mode is as important to a fighting game's longevity as its roster or netcode. Modern fighting games live or die by the quality of their practice tools.

### Core Features (Minimum Viable Training Mode)

**Dummy Configuration**
- Guard: None / All / After First Hit / Random
- State: Standing / Crouching / Jumping
- Action on Recovery: Nothing / Block / Jump / Reversal (specific move)
- Wake-up Action: Nothing / Block / Reversal / Random

**Display Information**
- Input history (both players)
- Damage dealt (individual move + total combo)
- Combo counter (hit count)
- Frame advantage indicator (+/- on hit/block)
- Position on screen (distance between characters)

**Recording and Playback**
Record the dummy performing a specific action or sequence, then play it back on loop. Essential for practicing punishes, anti-airs, and defense against specific setups. Advanced implementations support multiple recording slots and random playback from a set of recordings.

**Reset Options**
- Reset position (center stage, corner, custom)
- Reset health/meter
- Infinite health/meter toggle
- Quick restart

### Advanced Features (Gold Standard)

**Visual Frame Data Display**
Street Fighter 6 pioneered an in-game visual frame data bar showing startup, active, and recovery frames in real-time as colored bars. This eliminates the need for external frame data resources and makes learning frame data intuitive.

**Combo Trials / Combo Challenges**
Pre-built combo sequences that teach execution. Good implementations:
- Progress from simple to complex
- Show inputs on screen in real-time
- Provide visual/audio feedback on correct/incorrect timing
- Explain why each combo works (frame data context)
- Tekken 8 offers 11 combo challenges per character with escalating difficulty

**Combo Maker (Community Combos)**
Guilty Gear Strive's Combo Maker allows players to create, tag, and share combo recipes online through the game itself. Players can search by character, starting move, difficulty, meter usage, and creator. This crowdsources the knowledge that previously lived only in Discord servers and YouTube videos.

**Mission/Tutorial Mode**
Structured lessons teaching game mechanics from basic to advanced:
- Guilty Gear Strive's Mission mode teaches general fighting game concepts (spacing, anti-airing, okizeme) in addition to game-specific mechanics
- Under Night In-Birth has an extensive tutorial covering universal mechanics, character-specific tech, and fighting game theory
- Skullgirls' tutorial is widely praised for teaching fundamentals that apply across all fighting games

**Punishment Training**
Tekken 8 introduced Punishment Training — the game shows which of the opponent's moves are punishable and teaches the optimal punish for each. This directly addresses one of the steepest learning curves in Tekken: knowing which of 100+ moves per character are unsafe.

**Preset Practice Scenarios**
SF6 offers preset scenarios simulating common in-match situations:
- Anti-air practice (dummy jumps at randomized timings)
- Drive Impact defense practice
- Throw tech practice
- Wake-up defense scenarios

**Replay Integration**
Tekken 8 allows saving match replays with annotations showing where the player could have improved, then loading those specific situations into training mode for targeted practice.

**Pinned Moves**
Tekken 8 lets players pin specific moves or combo strings to display at the top of the screen during training. This serves as an on-screen reference card while practicing.

### Training Mode Design Principles

1. **Progressive disclosure:** Start with simple tools, reveal complexity as the player progresses
2. **Immediate feedback:** Show frame data, damage, and combo validity in real-time — do not require the player to look things up externally
3. **Scenario-based learning:** Do not just provide a sandbox — offer structured scenarios that teach transferable skills
4. **Community integration:** Allow players to share setups, combos, and scenarios (Strive's Combo Maker)
5. **Reduce external dependency:** The best training mode eliminates the need for wikis, spreadsheets, and YouTube guides by providing the information directly

### The "Best in Class" Benchmark

As of 2025-2026, the consensus best training modes are:
- **Street Fighter 6:** Visual frame data, preset scenarios, simple training settings for beginners
- **Guilty Gear Strive:** Combo Maker (community-shared combos), deep Mission mode tutorials
- **Tekken 8:** Punishment Training, Combo Challenges, replay analysis, pinned moves
- **Under Night In-Birth II:** Exhaustive tutorial covering fighting game theory and game-specific mechanics
- **Skullgirls:** Widely praised for teaching universal fighting game fundamentals, not just game-specific mechanics

Sources:
- [EventHubs — Guilty Gear Strive Combo Maker](https://www.eventhubs.com/news/2022/feb/05/guilty-gear-combo-maker/)
- [EventHubs — SF6 Training Visual Frame Data](https://www.eventhubs.com/news/2022/sep/16/sf6-training-visual-frame-data/)
- [Dustloop Wiki — Using Training Mode](https://www.dustloop.com/w/Using_Training_Mode)
- [The Gamer — How To Use Training Mode in SF6](https://www.thegamer.com/street-fighter-6-sfvi-training-mode-tips-tricks-guide/)
- [The Gamer — How To Use Training Mode in Tekken 8](https://www.thegamer.com/tekken-8-training-mode-practice-tips-tricks-guide/)

---

## 9. Matchmaking and Ranked Systems

### Rating Systems

**Elo Rating System**
Originally designed for chess by Arpad Elo, the Elo system is the foundation for most competitive game ratings:

- Each player has a numerical rating (commonly starting at 1000-1500)
- After a match, ratings adjust based on the outcome relative to expectation
- If a higher-rated player beats a lower-rated player, small adjustment (expected outcome)
- If a lower-rated player wins, large adjustment (upset)
- Formula: `New Rating = Old Rating + K * (Actual Score - Expected Score)`
- K-factor determines sensitivity (higher K = more volatile ratings)
- Expected score is calculated from the rating difference using a logistic function

**Glicko/Glicko-2**
Created by Mark Glickman as an improvement over Elo:
- Adds a Rating Deviation (RD) measuring confidence/uncertainty in the rating
- New/inactive players have high RD — their rating changes more dramatically
- Active players with many matches have low RD — their rating is stable
- Glicko-2 adds a "volatility" parameter tracking rating consistency over time

**TrueSkill (Microsoft)**
Used in Xbox Live matchmaking:
- Models skill as a Gaussian distribution (mean + standard deviation)
- Supports team-based matchmaking (less relevant for 1v1 fighters)
- Converges faster than Elo for new players

### Fighting Game Ranked System Design

**Street Fighter 6 — League Points + Master Rate**
SF6 uses a two-tier system:

*League Points (LP) — Rookie through Diamond:*
- 8 leagues: Rookie → Iron → Bronze → Silver → Gold → Platinum → Diamond → Master
- Each league has 5 sub-ranks (Iron 1 through Iron 5, etc.)
- LP gained/lost per match based on win/loss
- 10 placement matches determine starting rank
- Character-specific ranks — switching characters resets to beginning
- One-time rank-down protection to prevent frustration
- No demotion from Master rank once achieved

*Master Rate (MR) — Master tier and above:*
- Separate point system that activates only in Master tier
- Median MR is 1500
- Resets every 3 months (seasonal) with soft placement based on previous MR
- Sub-tiers within Master: High Master, Grand Master, Ultimate Master, Legend
- Legend rank is the top of the competitive ladder

**Guilty Gear Strive — Tower System**
- 10 "floors" instead of named leagues
- Players are assigned to floors based on performance
- Can challenge players on their floor or one floor above
- "Celestial" floor is the top rank — requires winning a challenge set to enter
- Monthly Celestial reset forces players to re-qualify

**Tekken 8 — Rank System**
- Named ranks from Beginner through Tekken King
- Character-specific ranks (separate rank per character)
- Rank-based matchmaking prioritizes same-rank or adjacent-rank opponents
- Promotion/demotion matches at rank boundaries add stakes

### Matchmaking Design Principles

**Connection quality over skill matching:**
Fighting games increasingly prioritize low-latency connections over precise skill matching. A perfectly matched opponent with 200ms ping is a worse experience than a slightly mismatched opponent with 30ms ping.

**Character-specific ranking:**
Modern fighters (SF6, Tekken 8) track separate ranks per character. This allows players to learn new characters in ranked without destroying their main character's rating or facing inappropriately skilled opponents.

**Anti-smurf measures:**
- Placement matches to quickly identify skill level
- Accelerated rating changes for new accounts
- Win/loss pattern analysis to detect intentional deranking

**Seasonal resets:**
Soft resets (partial) prevent rating stagnation and give players a fresh start, while retaining enough information to quickly re-sort the population. SF6's MR resets every 3 months.

**Rematch systems:**
Most modern fighters allow immediate rematches in ranked (often best-of-3 or "infinite rematch until someone leaves"). This reduces matchmaking queue time and encourages adaptation.

Sources:
- [Wikipedia — Elo Rating System](https://en.wikipedia.org/wiki/Elo_rating_system)
- [eXputer — SF6 Ranking System](https://exputer.com/guides/sf6-ranking-system-points/)
- [The Loadout — SF6 Ranks and League Points](https://www.theloadout.com/street-fighter-6/ranks)
- [Red Bull — SF6 Ranking System Guide](https://www.redbull.com/us-en/street-fighter-6-ranked-system)
- [EventHubs — SF6 Master League](https://www.eventhubs.com/news/2023/aug/01/sf6-launches-master-league/)

---

## 10. Platform Fighters vs Traditional Fighters

### Fundamental Design Differences

| Aspect | Traditional Fighter | Platform Fighter |
|--------|-------------------|-----------------|
| Win condition | Deplete health bar | Knock off stage (ring out) |
| Damage model | Fixed health bar, damage reduces it | Percentage accumulates, increases knockback |
| Stage | Flat plane, fixed walls | Multiple platforms, open edges, varied layouts |
| Movement | Ground-based, limited air control | Extensive air mobility, platform movement |
| Player count | 1v1 (standard) | 1v1 to 8-player free-for-all |
| Input complexity | Motion inputs, charge inputs | Simple directional + button combinations |
| Kill mechanic | Combo to zero health | Launch at high percentage to blast zone |

### Platform Fighter Core Mechanics

**Knockback and Percentage**
Instead of a health bar that depletes, platform fighters use an accumulating damage percentage. At 0%, hits barely move the opponent. At 150%, the same hit launches them across the screen. This creates a dramatically different pacing — early in a stock, players fish for combos and damage; at high percentage, every interaction could be a kill.

**Knockback formula (Smash Bros):**
`Knockback = (damage * weight modifier * knockback growth) + base knockback`

The percentage accumulated modifies knockback growth, creating an exponential curve where launch distance increases non-linearly with damage.

**Stocks**
Players have a set number of lives (stocks, typically 3-4 in competitive play). Losing a stock resets damage to 0%. The game ends when one player loses all stocks. This creates a natural comeback mechanic — a player with fewer stocks but lower percentage is still in the game.

**Directional Influence (DI)**
A mechanic unique to platform fighters. When hit, the defending player can hold a direction to influence their launch trajectory. This creates a secondary layer of skill expression in defense:

- *Survival DI:* Hold perpendicular to the launch angle to increase survival distance (e.g., if launched horizontally, hold up or down to change the angle away from the blast zone)
- *Combo DI:* Hold a direction to escape follow-up attacks (e.g., DI away from the attacker to increase the distance they need to cover for the next hit)
- DI creates an interactive element during combos that traditional fighters lack — the defender is not purely passive

**Edge Guarding and Recovery**
Because the win condition is knocking opponents offstage, the interaction at the stage edges is critical:

- *Recovery:* Every character has tools to return to the stage after being launched (up-special, air dodge, wall jump). Recovery strength varies dramatically between characters and is a major balance lever.
- *Edge guarding:* Intercepting the opponent's recovery with attacks, preventing them from returning to the stage. This is a unique offensive dimension that does not exist in traditional fighters.
- *Ledge mechanics:* Grabbing the stage edge provides invincibility frames and limited options (stand, roll, jump, attack, drop). Ledge play is a deep sub-game.

**Teching**
When launched into a surface (ground, wall, ceiling), players can press a button at the moment of contact to "tech" — recovering instantly instead of bouncing or lying on the ground. Wall techs can save a stock by preventing the opponent from following up on a wall bounce.

**Platform Movement**
Platforms add a vertical dimension to fighting game neutral:
- Drop-through: Tap down on a platform to fall through it
- Platform cancel: Land on a platform during an aerial attack to cancel landing lag
- Shield drop: Drop through a platform from a shielding state (advanced technique)
- Waveland: Air dodge into a platform at an angle to slide along it with momentum

### Stage Design Philosophy

Traditional fighters use flat, symmetrical stages with walls (corner pressure is a major mechanic). Platform fighters have diverse stage layouts that fundamentally change matchup dynamics:

- **Battlefield** (3 platforms): Emphasizes platform movement, anti-air play, and vertical combat
- **Final Destination** (no platforms): Pure ground game, favors projectile characters and horizontal fighters
- **Stages with walkoff edges:** Eliminate the offstage game entirely, changing the win condition
- **Hazard stages:** Moving platforms, stage transformations, environmental hazards (casual play only)

Competitive play restricts stage selection to a "legal stage list" that avoids degenerate stage designs. Stage striking (banning stages) is part of competitive procedure, adding a pre-match strategic layer.

### Control Scheme Differences

Platform fighters prioritize accessibility through input design:
- No motion inputs (no quarter circles, DPs, charge moves)
- Universal control scheme: every character uses the same button layout
- Attacks are direction + button (forward+A, up+B, etc.)
- Specials are direction + special button
- This means any player can pick up any character and execute their full moveset immediately — the skill expression is in when and where to use moves, not in executing them

Traditional fighters use motion inputs as a deliberate barrier that:
- Gates access to powerful moves behind execution
- Creates different risk/reward based on input difficulty
- Provides a skill expression axis beyond decision-making
- Differentiates character playstyles through input requirements

Sources:
- [Wikipedia — Platform Fighter](https://en.wikipedia.org/wiki/Platform_fighter)
- [SmashWiki — Knockback](https://www.ssbwiki.com/Knockback)
- [SmashWiki — Directional Influence](https://www.ssbwiki.com/Directional_influence)
- [SmashWiki — Tech](https://www.ssbwiki.com/Tech)
- [Smashboards — Anatomy of a Platform Fighter](https://smashboards.com/threads/anatomy-of-a-platform-fighter-what-makes-a-game-like-smash.515901/)
- [Team Liquid — What Makes a Platform Fighter Good?](https://teamliquid.com/news/2022/09/02/what-makes-a-platform-fighter-good)

---

## 11. Character Balance Philosophy

### The Goal of Balance

Perfect balance (every character beats every other character exactly 50% of the time) is impossible and arguably undesirable. The real goals are:

1. **Every character is viable at competitive play** — no character is so weak that choosing them is a guaranteed disadvantage
2. **No character is dominant** — no character is so strong that not choosing them is a mistake
3. **Character diversity is maintained** — balance changes should not homogenize the cast
4. **Matchup spread is compressed** — the worst matchup in the game should not be worse than 6:4 (ideally)

### Balance Approaches

**Nerf vs Buff Philosophy**

| Approach | Pros | Cons |
|----------|------|------|
| Nerf the top | Faster (change 1-2 characters vs 30+), targets specific problems | Players feel punished, may destroy character identity |
| Buff the bottom | Players feel rewarded, maintains power fantasy | Slower (must buff many characters), risks power creep, may not address root cause |
| Targeted adjustments | Precise, preserves character identity | Requires deep matchup knowledge, harder to communicate to players |

**Practical reality:** Most developers use a combination. Overpowered outliers get nerfed. Underpowered characters get buffs. The majority of the cast receives small adjustments based on data and feedback.

**Matchup-Based Balancing (CritPoints approach)**
Rather than looking at overall win rates, identify specific matchups that are problematic:
1. Identify which matchups a character dominates and why
2. Find the specific tools/properties causing the dominance
3. Adjust those specific elements to bring the matchup closer to 5:5
4. Preserve the character's identity and strengths in other matchups

This is more surgical than blanket nerfs/buffs. A character might be fine in 90% of matchups but have one 7:3 matchup that needs attention.

**Universal Defensive Tools**
Games with strong universal mechanics (parry, burst, roll, air dodge) compress matchup spreads naturally. If every character has access to a universal escape option, no single strategy can be completely dominant. Guilty Gear's system mechanics (Roman Cancel, Burst, Faultless Defense, Yellow Roman Cancel) give every character defensive tools regardless of their archetype.

### Tier Lists: What They Are and Are Not

**What they are:**
- Community consensus on relative character strength
- Based on a combination of tournament results, matchup analysis, and theorycrafting
- Updated as new tech is discovered and patches are released

**What they are not:**
- Prescriptive — they describe competitive viability, not what players should choose
- Static — tier lists change constantly as the meta evolves
- Absolute — a "low tier" character in the hands of a dedicated player routinely beats "top tier" characters played casually

**The 90% rule:** Approximately 90% of fighting game advice for character selection boils down to "play who you like." At all levels below professional competition, player skill, matchup knowledge, and character familiarity matter far more than tier placement.

### Patch Design Philosophy

**Capcom (Street Fighter) approach:**
- Regular balance patches (roughly seasonal)
- Tends toward conservative changes
- SF6 uses data-driven adjustments based on online win rates at different ranks
- Avoids dramatic changes that invalidate player investment

**Arc System Works (Guilty Gear, BlazBlue) approach:**
- Larger, less frequent patches
- Willing to make dramatic changes to system mechanics
- Guilty Gear Strive Season 3 significantly reworked Burst economy and other universal systems
- Characters can change dramatically between seasons

**Bandai Namco (Tekken) approach:**
- Tekken 8 Season 3 adopted a "back to basics" philosophy after Season 2's meta was considered too aggressive
- Universal nerfs preferred over targeted buffs when the entire cast is too powerful
- Heat system adjustments affected every character simultaneously

**NetherRealm Studios (Mortal Kombat, Injustice) approach:**
- Frequent small patches
- Data-driven with emphasis on online statistics
- Responsive to community feedback but cautious about competitive impact
- Variation/loadout systems add a balance dimension beyond individual characters

### The Discovery Problem

Balance cannot be fully evaluated at launch because:
- Players have not fully explored each character's potential
- Optimal strategies take months or years to develop
- A character that appears weak may become dominant when new tech is discovered
- Community perception affects character usage rates, which affects data collection

This is why balance is treated as an ongoing process, not a launch-day deliverable. The best fighting game developers maintain active balance teams for years after release.

Sources:
- [CritPoints — Approaches to Fighting Game Balance](https://critpoints.net/2015/09/20/approaches-to-fighting-game-balance/)
- [Rushdown Radio — The Keits Philosophy to Fighting Game Balance](https://rushdownradio.net/the-keits-philosophy-to-fighting-game-balance/)
- [Gamedeveloper — Theory: Aiding Asymmetrical Balance with Frame Data](https://www.gamedeveloper.com/design/theory-aiding-asymmetrical-balance-with-frame-data)
- [Sirlin.net — Balancing Multiplayer Games Part 3: Fairness](https://www.sirlin.net/articles/balancing-multiplayer-games-part-3-fairness)
- [Gamedeveloper — Design 101: Balancing Games](https://www.gamedeveloper.com/design/design-101-balancing-games)
- [Destructoid — Balance is Theory, Tiers Aren't Facts](https://www.destructoid.com/on-fighting-games-balance-is-theory-tiers-arent-facts/)

---

## 12. Accessibility in Fighting Games

### The Execution Barrier

Fighting games have the highest barrier to entry of any competitive genre. Before a player can engage with the strategic depth (spacing, reads, adaptation), they must:
1. Learn motion inputs (quarter circles, dragon punches, charge)
2. Develop muscle memory for combos (frame-precise timing)
3. Memorize move properties (which moves are safe, which are punishable)
4. Understand frame data (at least intuitively)

This execution barrier has historically limited the audience for fighting games compared to other competitive genres (MOBAs, FPS, battle royales) where basic actions (move, shoot, cast spell) are immediately accessible.

### Modern Control Schemes

**Street Fighter 6 — Modern Controls**
SF6 offers three control modes:

| Feature | Classic | Modern | Dynamic |
|---------|---------|--------|---------|
| Normal attacks | 6 buttons (LP/MP/HP/LK/MK/HK) | 3 buttons (L/M/H) + auto combos | 1 button (auto-everything) |
| Special moves | Motion inputs | Direction + Special button | Automatic |
| Super moves | Double motion inputs | Direction + Special + button | Automatic |
| Move access | Full moveset | ~60% of normals | Limited |
| Damage | 100% | Reduced (~80%) | Heavily reduced |
| Target audience | Experienced players | New-to-intermediate | Complete beginners |

**Trade-off design:** Modern controls sacrifice moveset breadth and damage output for accessibility. This intentionally preserves competitive incentive to learn Classic controls while allowing newcomers to participate immediately.

**Competitive viability:** Some professional players have competed successfully with Modern controls, though Classic remains dominant at the highest level due to full moveset access and higher damage.

**Granblue Fantasy Versus Rising — Technical vs Simple**
GBVSR was designed with simplified inputs from the ground up:
- All special moves can be performed with direction + single button (no motion inputs required)
- Using motion inputs grants a shorter cooldown on specials (incentive to learn, not punishment for not knowing)
- "Super Ultimate Controls" make the entire game playable with one button (offline only, not available in competitive)
- The key insight: simplified inputs are not an afterthought but the foundation, with technical inputs as an optimization layer

**Rising Thunder (2014, discontinued)**
Seth Killian's experimental fighter used exclusively one-button specials with cooldowns:
- Every special move was a single button press
- No motion inputs at all
- Cooldowns prevented spam and added resource management
- Proved that a fighting game could be deep without execution barriers
- Project was absorbed into Riot Games' 2XKO (formerly Project L)

**2XKO (Riot Games, formerly Project L)**
Building on Rising Thunder's philosophy:
- One-button specials with no motion inputs
- 2v2 tag format adds strategic complexity that replaces execution complexity
- Designed to reach Riot's massive existing audience (League of Legends players)
- Rollback netcode from the start

### Dan Fornace's Philosophy (Rivals of Aether)

Fornace argues that accessibility is not about making games easier but about making basic actions feel satisfying:

> "You don't need to ask how to make things easier for new players. Instead focus on making the most basic actions feel good."

Key points:
- Simplifications aimed at new players often benefit pros more (making strong characters more reliable)
- New players lose because of decision-making, not execution — simplifying inputs does not fix this
- The solution is making the learning journey intrinsically rewarding through responsive controls, satisfying feedback, and the joy of discovery
- A fireball that feels powerful to throw (regardless of winning) creates motivation to return

### The Disability Access Dimension

Fighting games present specific challenges for disabled players:
- Complex motion inputs require fine motor control and coordination
- Rapid, precise inputs demand speed and timing
- Lengthy combo sequences test memory and sustained coordination

SF6's Modern and Dynamic controls were praised by disabled gamers as enabling participation in a genre previously inaccessible. The key insight: accessibility features benefit everyone, not just the target audience.

### The Ongoing Debate

**Arguments for motion inputs:**
- They add a skill expression axis beyond decision-making
- They gate powerful moves behind execution (balanced risk/reward)
- They create different character feels through input requirements
- Mastering difficult inputs is intrinsically satisfying
- They are a core part of fighting game identity

**Arguments against (or for simplification):**
- They exclude players who cannot or choose not to invest in execution practice
- The genre's audience has shrunk relative to other competitive games
- Strategic depth should be the differentiator, not execution
- Modern players have less tolerance for high entry barriers
- Motion inputs are a historical artifact, not an essential design element

**The emerging consensus (2024-2026):**
Most modern fighters now offer multiple control schemes. The debate has shifted from "should we simplify?" to "how do we balance simplified and traditional controls fairly?" SF6's approach (full access to both, with damage/moveset trade-offs) is the current template.

Sources:
- [EventHubs — Dan Fornace on Accessibility](https://www.eventhubs.com/news/2021/jun/18/developer-accessibility-fighting-games-easy/)
- [PC Gamer — SF6 Modern Controls Accessibility Breakthrough](https://www.pcgamer.com/street-fighter-6s-modern-controls-are-the-accessibility-breakthrough-that-finally-let-me-compete-in-fighting-games/)
- [Access-Ability — SF6 Disability Accessibility](https://access-ability.uk/2023/06/23/street-fighter-6-is-a-game-changer-for-my-mix-of-disabilities/)
- [Red Bull — Modern vs Classic Controls](https://www.redbull.com/int-en/street-fighter-6-modern-vs-classic-controls)
- [Cheat Code Central — Are Modern Controls Saving or Hurting Fighting Games?](https://www.cheatcc.com/articles/are-modern-controls-saving-or-hurting-fighting-games/)
- [Wayline — Simplifying Inputs for Strategic Depth](https://www.wayline.io/blog/fighting-games-simplifying-inputs-strategic-depth)
- [DashFight — Classic vs Modern Controls](https://dashfight.com/news/classic-vs-modern-controls-in-street-fighter-6-and-beyond-3123)

---

## 13. Indie Fighting Game Success Stories

### Rivals of Aether (2017) / Rivals of Aether II (2024)

**Developer:** Aether Studios (Dan Fornace)

**Origin Story:**
Dan Fornace created Super Smash Land (a free Smash Bros-style game) while in college in 2011. After working at Microsoft Studios for nearly 3 years (contributing to Mark of the Ninja, Trials Evolution, and Killer Instinct), he left in April 2014 to become a full-time indie developer.

**Rivals of Aether 1 (2017):**
- Platform fighter with elemental-themed original characters
- Built in GameMaker
- Pixel art aesthetic with fluid animation
- Removed shielding from Smash, replacing it with parrying — simplified the defensive game
- Steam Workshop support for custom characters became a massive community driver
- Each character felt unique yet balanced — no "broken" characters
- Small but dedicated competitive scene

**Rivals of Aether II (2024-2025):**
Development started in 2020 with a 3-person team. Major technical pivots:
- Engine: GameMaker → Unreal Engine
- Art: Low-res pixel art → 3D models animated at 60fps
- Netcode: Peer-to-peer → server-based rollback with third-party matchmaking
- Workshop: Full Steam Workshop support with custom character creation

In 2023, Aether Studios ran a community character creation contest — the winner, La Reina (an anthropomorphic wrestling insect), was added to the roster in January 2026. Workshop beta for custom characters launched in January 2026.

**Key Success Factors:**
- Focused vision: platform fighter with elemental mechanics, not trying to be Smash
- Community creation tools (Workshop) extended the game's lifespan dramatically
- Dan Fornace's industry experience (Killer Instinct) informed game design sensibilities
- Character design prioritized visual clarity and silhouette readability
- Commitment to competitive balance without sacrificing character uniqueness

### Them's Fightin' Herds (2020)

**Developer:** Mane6

**Origin Story:**
Mane6 was a group of game developers and My Little Pony fans who began creating "Fighting is Magic," a 2D fighting game based on MLP. When Hasbro issued a cease and desist, the project could have died. Instead:

1. Mane6 discarded all MLP-specific assets while keeping fundamental gameplay mechanics
2. Lauren Faust (creator of My Little Pony: Friendship is Magic) volunteered to design new original characters
3. In September 2015, Mane6 launched an Indiegogo crowdfunding campaign, reaching all stretch goals
4. Lab Zero Games (Skullgirls developers) provided the Z-Engine as a reward for the successful crowdfunding

**Technical Foundation:**
The Z-Engine brought:
- GGPO rollback netcode (the fighting game gold standard)
- Online multiplayer lobbies
- 2.5D environments with 3D lighting
- Dynamic music system
- Professional-grade fighting game architecture proven in Skullgirls

**Key Features:**
- Four-button fighter with unique character mechanics
- Each character has a fundamentally different playstyle (not reskins)
- Pixel Lobby system for online play (walk around, interact, challenge)
- Story mode with RPG-style overworld
- GGPO rollback netcode from day one

**Key Success Factors:**
- Turned a legal setback into an opportunity for original IP
- Community-funded development maintained creative control
- Partnership with Lab Zero provided industry-quality tools (Z-Engine)
- Lauren Faust's character designs brought professional quality and broader appeal
- Rollback netcode at launch was ahead of many AAA fighters at the time

### Skullgirls (2012)

**Developer:** Lab Zero Games (originally Reverge Labs)

**Origin Story:**
Started as a freeware game by artist Alex Ahad around 2006 with crude 2D graphics and two playable characters. After teaming up with programmer Mike Zaimont (an experienced fighting game player), the game was rebuilt. Reverge Labs formed in 2010, with publisher Autumn Games and Konami funding distribution.

**Key Innovations:**
- **Variable team sizes:** Players choose 1, 2, or 3 characters. Solo characters have more health; teams have assists and tag combos. This creates diverse competitive strategies.
- **Custom assists:** Instead of pre-set assist moves, players can choose any move as their assist — unprecedented flexibility
- **Infinite Prevention System (IPS):** If a player repeats a button sequence in a combo, the opponent gets a free Burst. This elegantly prevents infinites while rewarding combo creativity.
- **Built-in frame data and hitbox viewer:** Removed the need for external resources and rewarded learning
- **GGPO rollback netcode:** One of the first fighting games to implement GGPO, years before AAA studios caught up
- **Fully-voiced story mode** for every character

**Community Funding:**
- 2013 Indiegogo campaign aimed for $150,000 (one DLC character) — reached the goal in under 24 hours
- Final funding enabled 6 new characters (including community-voted selections)
- Demonstrated that fighting game communities will fund ongoing development

**Key Success Factors:**
- Technical excellence in a genre dominated by AAA budgets
- Unique art direction (1920s/art deco aesthetic with all-female cast)
- Community-first development (listening to competitive players for balance and features)
- GGPO rollback netcode established the community expectation that all fighters should have rollback
- Z-Engine became a platform for other indie fighters (Them's Fightin' Herds, Indivisible)

### Other Notable Indie Fighters

**Fantasy Strike (2019)** — David Sirlin's radically simplified fighter. One-button specials, no crouching, health measured in discrete pips rather than a continuous bar. Designed to be the most accessible possible fighting game while maintaining depth. Went free-to-play in 2021.

**Brawlhalla (2017)** — Free-to-play platform fighter by Blue Mammoth Games (acquired by Ubisoft). Massive player base (100M+ players reported). Crossover characters from multiple franchises. Legend-weapon system where characters have two weapons with shared movesets. Demonstrates the viability of F2P in the fighting game space.

**Lethal League / Lethal League Blaze (2014/2018)** — Unconventional fighting game where players hit a ball back and forth at increasing speeds. Anti-gravity Pong meets fighting game. Demonstrates that the "fighting game" genre can be expanded beyond direct combat.

**Pocket Rumble (2018)** — NeoGeo Pocket Color-inspired fighter designed for accessibility: 2-button controls, simplified inputs, visual frame data. Specifically targeted the Switch portable market.

### Common Patterns in Indie Fighting Game Success

1. **Focused scope:** Successful indie fighters do not try to match AAA rosters (40+ characters). They launch with 8-14 carefully designed characters and add more over time.
2. **Technical foundation:** Rollback netcode is now table stakes. GGPO (or equivalent) is non-negotiable for community acceptance.
3. **Community creation:** Workshop support, modding tools, and custom character creation extend lifespan beyond what the developer can produce alone.
4. **Competitive authenticity:** The fighting game community (FGC) is small but dedicated. Indie fighters that earn FGC respect (through good netcode, balance, and competitive design) gain disproportionate word-of-mouth.
5. **Crowdfunding viability:** The FGC will fund games they believe in. Skullgirls' Indiegogo, Them's Fightin' Herds' Indiegogo, and Rivals of Aether's Early Access all demonstrated this.
6. **Accessibility without compromise:** The successful indie fighters make the game approachable without removing depth. Rivals removed shielding but added parrying. Fantasy Strike removed motion inputs but added unique character mechanics. The complexity budget is reallocated, not reduced.

Sources:
- [Rivals of Aether Wiki — Dan Fornace](https://rivals-of-aether.fandom.com/wiki/Dan_Fornace)
- [Dan Fornace — Aether Studios 2025 Recap](https://fornace.medium.com/aether-studios-2025-recap-and-2026-preview-64bb2d17f3bb)
- [Palette Swap — Rivals of Aether 2 Interview](https://paletteswap.site/true-colors/rivals-of-aether-2-interview-offbrand-games-new-characters-ten-year-plan/)
- [Wikipedia — Them's Fightin' Herds](https://en.wikipedia.org/wiki/Them's_Fightin'_Herds)
- [Wikipedia — Skullgirls](https://en.wikipedia.org/wiki/Skullgirls)
- [Skullgirls Wiki — Lab Zero Games](https://skullgirls.fandom.com/wiki/Lab_Zero_Games)
- [Software Engineering Daily — Rivals of Aether with Dan Fornace](https://softwareengineeringdaily.com/2025/12/16/rivals-of-aether-with-dan-fornace/)
- [Indie Game Culture — Best Indie Fighting Games](https://indiegameculture.com/listicles/best-indie-fighting-games/)

---

## 14. Sources

### Primary Technical References
- [SuperCombo Wiki — Frame Data](https://wiki.supercombo.gg/w/Frame_Data)
- [Dustloop Wiki — Using Frame Data](https://www.dustloop.com/w/Using_Frame_Data)
- [Dustloop Wiki — Infinite Prevention and Combo Mechanics](https://www.dustloop.com/w/User:Slimegirl-scientist/Infinite_Prevention_and_Combo_Mechanics)
- [Dustloop Wiki — Resources in Fighting Games](https://www.dustloop.com/w/User:Slimegirl-scientist/Resources_in_Fighting_Games)
- [Dustloop Wiki — Notation](https://www.dustloop.com/w/Notation)
- [GGPO.net](https://www.ggpo.net)
- [GitHub — pond3r/ggpo](https://github.com/pond3r/ggpo)

### Developer Documentation
- [Capcom SFV Seminar — Basics of Boxes](https://game.capcom.com/cfn/sfv/column/131422?lang=en)
- [Capcom SFV Seminar — Basics of Attacking](https://game.capcom.com/cfn/sfv/column/131432?lang=en)
- [CritPoints — How to Code Fighting Game Motion Inputs](https://critpoints.net/2025/02/05/how-to-code-fighting-game-motion-inputs/)
- [CritPoints — Approaches to Fighting Game Balance](https://critpoints.net/2015/09/20/approaches-to-fighting-game-balance/)

### Netcode Deep Dives
- [SnapNet — Netcode Architectures Part 2: Rollback](https://www.snapnet.dev/blog/netcode-architectures-part-2-rollback/)
- [Wikipedia — GGPO](https://en.wikipedia.org/wiki/GGPO)
- [Mike Z — Let's Talk About Rollbacks](http://mikezsez.blogspot.com/2019/11/lets-talk-about-rollbacks.html)
- [Jimmy's Blog — Making a GGPO-style Rollback Game](https://outof.pizza/posts/rollback/)
- [PlayStation — Why is Rollback Netcode Better](https://compete.playstation.com/en-us/all/articles/why-is-rollback-netcode-better-for-fighting-games)

### Design Analysis
- [Gamedeveloper — The Design of Combos and Chains](https://www.gamedeveloper.com/design/the-design-of-combos-and-chains)
- [Gamedeveloper — Hitboxes and Hurtboxes in Unity](https://www.gamedeveloper.com/design/hitboxes-and-hurtboxes-in-unity)
- [Gamedeveloper — Theory: Aiding Asymmetrical Balance with Frame Data](https://www.gamedeveloper.com/design/theory-aiding-asymmetrical-balance-with-frame-data)
- [In Third Person — Understanding Combo Systems Part 1](https://inthirdperson.com/2011/08/18/universal-fighting-game-guide-understanding-combo-systems-part-1-the-elements/)
- [In Third Person — Understanding Combo Systems Part 2](https://inthirdperson.com/2011/09/18/universal-fighting-game-guide-understanding-combos-systems-part-2-putting-it-all-together/)
- [Sirlin.net — Balancing Multiplayer Games Part 3: Fairness](https://www.sirlin.net/articles/balancing-multiplayer-games-part-3-fairness)

### Accessibility
- [EventHubs — Dan Fornace on Accessibility](https://www.eventhubs.com/news/2021/jun/18/developer-accessibility-fighting-games-easy/)
- [PC Gamer — SF6 Modern Controls Breakthrough](https://www.pcgamer.com/street-fighter-6s-modern-controls-are-the-accessibility-breakthrough-that-finally-let-me-compete-in-fighting-games/)
- [Access-Ability — SF6 Disability Accessibility](https://access-ability.uk/2023/06/23/street-fighter-6-is-a-game-changer-for-my-mix-of-disabilities/)
- [Red Bull — Modern vs Classic Controls](https://www.redbull.com/int-en/street-fighter-6-modern-vs-classic-controls)
- [Wayline — Simplifying Inputs for Strategic Depth](https://www.wayline.io/blog/fighting-games-simplifying-inputs-strategic-depth)
- [DashFight — Classic vs Modern Controls](https://dashfight.com/news/classic-vs-modern-controls-in-street-fighter-6-and-beyond-3123)

### Platform Fighters
- [Wikipedia — Platform Fighter](https://en.wikipedia.org/wiki/Platform_fighter)
- [SmashWiki — Knockback](https://www.ssbwiki.com/Knockback)
- [SmashWiki — Directional Influence](https://www.ssbwiki.com/Directional_influence)
- [SmashWiki — Tech](https://www.ssbwiki.com/Tech)
- [Smashboards — Anatomy of a Platform Fighter](https://smashboards.com/threads/anatomy-of-a-platform-fighter-what-makes-a-game-like-smash.515901/)
- [Team Liquid — What Makes a Platform Fighter Good?](https://teamliquid.com/news/2022/09/02/what-makes-a-platform-fighter-good)

### Ranked and Matchmaking
- [eXputer — SF6 Ranking System](https://exputer.com/guides/sf6-ranking-system-points/)
- [The Loadout — SF6 Ranks and League Points](https://www.theloadout.com/street-fighter-6/ranks)
- [Red Bull — SF6 Ranking System Guide](https://www.redbull.com/us-en/street-fighter-6-ranked-system)
- [Wikipedia — Elo Rating System](https://en.wikipedia.org/wiki/Elo_rating_system)

### Indie Development
- [Rivals of Aether Wiki — Dan Fornace](https://rivals-of-aether.fandom.com/wiki/Dan_Fornace)
- [Dan Fornace — Aether Studios 2025 Recap](https://fornace.medium.com/aether-studios-2025-recap-and-2026-preview-64bb2d17f3bb)
- [Palette Swap — Rivals of Aether 2 Interview](https://paletteswap.site/true-colors/rivals-of-aether-2-interview-offbrand-games-new-characters-ten-year-plan/)
- [Wikipedia — Them's Fightin' Herds](https://en.wikipedia.org/wiki/Them's_Fightin'_Herds)
- [Wikipedia — Skullgirls](https://en.wikipedia.org/wiki/Skullgirls)
- [Skullgirls Wiki — Lab Zero Games](https://skullgirls.fandom.com/wiki/Lab_Zero_Games)
- [Software Engineering Daily — Rivals of Aether with Dan Fornace](https://softwareengineeringdaily.com/2025/12/16/rivals-of-aether-with-dan-fornace/)

### Training Mode
- [EventHubs — Guilty Gear Strive Combo Maker](https://www.eventhubs.com/news/2022/feb/05/guilty-gear-combo-maker/)
- [EventHubs — SF6 Training Visual Frame Data](https://www.eventhubs.com/news/2022/sep/16/sf6-training-visual-frame-data/)
- [Dustloop Wiki — Using Training Mode](https://www.dustloop.com/w/Using_Training_Mode)
- [The Gamer — How To Use Training Mode in SF6](https://www.thegamer.com/street-fighter-6-sfvi-training-mode-tips-tricks-guide/)
- [The Gamer — How To Use Training Mode in Tekken 8](https://www.thegamer.com/tekken-8-training-mode-practice-tips-tricks-guide/)

### Community and Glossary
- [infil.net — Fighting Game Glossary](https://glossary.infil.net/)
- [FrayTools Wiki — Character Archetypes](https://fraytools.fandom.com/wiki/Character_Archetypes)
- [Shoryuken Forums Archive — List of Archetypes](https://archive.supercombo.gg/t/list-of-fighting-game-archetypes/143553)
- [SuperCombo Wiki — Combo Theory](https://srk.shib.live/w/Combo_Theory)
