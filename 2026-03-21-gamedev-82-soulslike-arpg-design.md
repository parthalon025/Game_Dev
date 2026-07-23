# Souls-Like and Action RPG Design: Comprehensive Design Analysis

**Date:** 2026-03-21
**Type:** Deep Research
**Domain:** Game Design — Combat Systems, World Design, Progression
**Confidence:** High (primary sources, developer commentary, community analysis)

---

## Table of Contents

1. [Souls-Like Combat Design](#1-souls-like-combat-design)
2. [Boss Design Patterns](#2-boss-design-patterns)
3. [Interconnected World Design](#3-interconnected-world-design)
4. [Difficulty as Identity](#4-difficulty-as-identity)
5. [Death and Corpse-Run Mechanics](#5-death-and-corpse-run-mechanics)
6. [Character Build Variety](#6-character-build-variety)
7. [Enemy Placement and Encounter Design](#7-enemy-placement-and-encounter-design)
8. [Diablo-Like ARPG Design](#8-diablo-like-arpg-design)
9. [Hack-and-Slash Style Ranking and Combo Systems](#9-hack-and-slash-style-ranking-and-combo-systems)
10. [Stamina-Less Action Combat](#10-stamina-less-action-combat)
11. [Indie Souls-Likes](#11-indie-souls-likes)
12. [Cross-Genre Design Principles](#12-cross-genre-design-principles)

---

## 1. Souls-Like Combat Design

### 1.1 The Stamina System

Stamina is the foundational resource that separates souls-like combat from every other action RPG subgenre. Every offensive and defensive action — swinging a weapon, raising a shield, rolling to dodge — costs stamina. When depleted, the character is left completely vulnerable: unable to attack, block, or evade. This creates a constant tension between aggression and conservation that defines the moment-to-moment gameplay loop.

**Core design principles of the stamina system:**

- **Action budgeting.** Players cannot spam attacks or dodge infinitely. Each swing or roll is a decision with opportunity cost. A player who overcommits to a three-hit combo may lack the stamina to dodge the boss's follow-up.
- **Recovery pacing.** Stamina regenerates passively but pauses briefly during blocking or immediately after an action. This recovery window is itself a risk — standing still to regenerate means you're not dealing damage and may be caught mid-recovery.
- **Equip load interaction.** Heavier armor and weapons increase equip load, which reduces stamina regeneration speed and changes dodge roll behavior. This creates a meaningful trade-off between defense (heavy armor, big shields) and mobility (light armor, fast rolls).
- **Stat investment.** Endurance (or equivalent) governs maximum stamina, making it a critical stat that competes with damage-dealing stats for limited level-up resources.

**Sources:**
- [Souls-Like Stamina and Tactical Play — EN World](https://www.enworld.org/threads/souls-like-stamina-and-tactical-play.685075/)
- [Soulmates — How the Souls-Like Genre Has Changed Combat — TechRaptor](https://techraptor.net/gaming/guides/soulmates-how-souls-like-genre-has-changed-combat-in-gaming)
- [Difficulty, Deception and Death: The Design of a Souls-Like — Gameopedia](https://gameopedia.com/blogs/difficulty-deception-and-death-the-design-of-a-souls-like)

### 1.2 Dodge I-Frames

Invincibility frames (i-frames) are the brief window during a dodge roll where the player character cannot be hit by any attack. This mechanic converts dodging from a spatial problem (moving out of the way) into a timing problem (rolling at the precise moment an attack connects). I-frames are what make it possible to dodge through a massive boss swing rather than away from it.

**Technical breakdown across FromSoftware titles:**

| Game | Fast Roll I-Frames | Medium Roll I-Frames | Fat Roll I-Frames | Notes |
|------|-------------------|---------------------|-------------------|-------|
| Dark Souls 1 | 13 frames (0.43s) | 11 frames (0.37s) | 9 frames (0.30s) | Dark Wood Grain Ring grants 13 frames with a flip animation |
| Dark Souls 2 | Variable (Agility-based) | Variable | Variable | Unique: Agility stat directly controls i-frame count (86 AGL = 5 frames, 105 AGL = 13 frames) |
| Dark Souls 3 | 13 frames | 13 frames | 12 frames | Fast and medium rolls share i-frames; difference is distance/recovery |
| Elden Ring | 13 frames | 13 frames | 9 frames | Light and medium rolls nearly identical in i-frames; light roll has faster recovery |

**Key design insight:** The relationship between equip load and roll type creates a visible, intuitive feedback loop. Players can see their character's roll animation change as they equip heavier gear, immediately understanding the trade-off without reading a stats screen. Below 30% equip load yields a fast roll (more distance, faster recovery). Between 30-70% yields a medium roll. Above 70% produces the infamous "fat roll" — slow, short distance, fewer i-frames.

**Instability frames** are the inverse of i-frames: points in the roll animation where the player takes 40% additional damage if hit. These exist during the recovery portion of the roll, punishing mistimed dodges even more severely than simply taking the original hit.

**Sources:**
- [Rolling — Dark Souls Wiki (Fandom)](https://darksouls.fandom.com/wiki/Rolling)
- [Elden Ring Invincibility Frame Guide — Screen Rant](https://screenrant.com/elden-ring-invincibility-iframe-guide/)
- [Equipment Load — Dark Souls 3 Wiki (Fextralife)](https://darksouls3.wiki.fextralife.com/Equipment+Load)
- [Rolling I-Frames Differences — GameFAQs](https://gamefaqs.gamespot.com/boards/608635-dark-souls/65835248)
- [Agility — Dark Souls 2 Wiki (Fextralife)](https://darksouls2.wiki.fextralife.com/Agility)

### 1.3 Weapon Weight and Attack Commitment

Attack commitment — the inability to cancel an attack animation once initiated — is the single mechanic that most distinguishes souls-like combat from character-action games (Devil May Cry, Bayonetta). When a player presses the attack button, they are locked into the full animation. They cannot dodge, block, or cancel into another action until the recovery frames complete.

**Design consequences of attack commitment:**

- **Every attack is a bet.** The player stakes their safety on the prediction that they have enough time to complete their swing before the enemy's next attack arrives.
- **Weapon weight amplifies the stakes.** A dagger's full attack cycle might be 0.5 seconds; an ultra greatsword's might be 2.5 seconds. Heavier weapons deal more damage per hit but demand larger, riskier windows of opportunity.
- **Movesets create depth.** Each weapon has light attacks (R1), heavy attacks (R2), running attacks, rolling attacks, jumping attacks, and charged attacks. Each has different speed, range, damage, and recovery timing. Learning when to use each is a skill layer beyond simply "press attack."
- **Poise and hyper-armor.** Some heavy weapon attacks grant temporary poise (resistance to stagger), allowing the player to trade hits — absorbing a lighter enemy attack while their own heavy swing completes. This creates a sub-game of attack-trading that rewards knowledge of both your weapon and the enemy's.

**Weapon scaling and stat requirements** add an RPG layer on top. Weapons scale with Strength, Dexterity, Intelligence, or Faith (or combinations), meaning the same weapon performs differently on different character builds. A Strength-scaling greatsword rewards a tanky, slow-but-devastating playstyle; a Dexterity-scaling katana rewards precise, rapid aggression.

**Sources:**
- [What Do You Consider "Soulslike" Combat? — NeoGAF](https://www.neogaf.com/threads/what-do-you-consider-to-be-soulslike-combat.1512646/)
- [Combat Mechanics — Elden Ring Reforged Wiki](https://err.fandom.com/wiki/Combat_Mechanics)
- [Soulslike Video Games — Codex Gamicus](https://gamicus.fandom.com/wiki/Soulslike_video_games)

### 1.4 Evolution: Rally, Posture, and Guard Regain

FromSoftware has iterated on stamina-based combat across titles, each time shifting the aggression dial:

**Bloodborne — Rally System.** Removes shields (mostly) and adds a "rally" mechanic: after taking damage, a portion of lost HP appears as an orange bar that can be recovered by attacking within a short window. Bigger weapons grant more rally HP. This mechanically rewards aggression — retreating to heal wastes the rally window, while counter-attacking recovers health for free. The result is faster, more frantic combat than Dark Souls.

**Sekiro — Posture System.** Eliminates stamina entirely in favor of posture. Both the player and enemies have a posture bar that fills when attacks are blocked or deflected. When posture breaks, the target is open to a devastating deathblow. Posture recovers slowly on its own but faster when actively guarding. This creates a rhythm of constant clashing — deflecting enemy attacks builds their posture while maintaining your own. Dodging is de-emphasized; precision timing of deflects (essentially a generous parry window) is the core skill.

**Lies of P — Guard Regain.** A hybrid of Dark Souls blocking and Bloodborne rally. Blocking an attack costs no stamina but converts the damage into a "Guard Regain" bar — orange HP that can be recovered by attacking. Taking an unblocked hit erases all Guard Regain. This encourages a rhythm of block-then-counter-attack, rewarding aggression after a defensive action.

**Sources:**
- [Sekiro Combat Differences from Dark Souls — DualShockers](https://www.dualshockers.com/sekiro-shadows-die-twice-dark-souls-combat-comparison/)
- [Mastering Sekiro's Hidden Tactics — Console Chronicle](https://consolechronicle.com/2023/11/10/mastering-the-art-of-combat-understanding-the-hidden-tactics-of-sekiro-shadows-die-twice/)
- [Lies of P Combat — Fextralife Wiki](https://liesofp.wiki.fextralife.com/Combat)
- [Bloodborne vs. Sekiro — Twinfinite](https://twinfinite.net/features/bloodborne-vs-sekiro-shadows-die-twice-which-fromsoftware-game-is-better/)

---

## 2. Boss Design Patterns

### 2.1 Attack Anatomy: The Five Phases

Dark Souls 3 formalized boss and enemy attacks into a five-phase animation structure, evolved from the classical three-phase model (Anticipation → Attack → Recovery) with roots in Japanese Kabuki theater poses:

1. **Anticipation (Wind-Up / Tell).** The boss telegraphs the incoming attack. This is the player's cue to decide: dodge, block, retreat, or attempt a punish before the attack lands. Longer wind-ups signal more dangerous attacks. Some bosses deliberately use delayed wind-ups to bait early dodges — a design pattern that became increasingly common from Dark Souls 3 through Elden Ring.

2. **Contact (Active Frames).** The hitbox is active. If the player is within the hitbox and not in i-frames, they take damage. The duration and spatial coverage of active frames define the attack's difficulty — a wide horizontal sweep is harder to dodge through than a vertical slam.

3. **End Pose (Kabuki Freeze).** A brief held pose after the attack completes. This is where the "weight" of an attack lives — it communicates impact and gives the player a moment to register what just happened.

4. **Recovery (Window of Opportunity).** The boss returns from the end pose to idle. This is the primary window for player punishment. Heavier attacks tend to have longer recovery windows, creating a proportional risk-reward dynamic: the most dangerous boss attacks offer the most generous counter-attack windows.

5. **Return to Idle.** The boss fully resets, ready to begin a new action. Some bosses chain attacks before returning to idle, creating combo strings that deny punishment windows until the full combo completes.

**Sources:**
- [Anatomy of an Enemy Attack in Dark Souls 3 — Game Developer](https://www.gamedeveloper.com/game-platforms/anatomy-of-an-enemy-attack-in-dark-souls-3)
- [The Impact of Dark Souls on Boss Design — Game Developer](https://www.gamedeveloper.com/design/the-impact-of-dark-souls-on-boss-design)
- [Dark Souls and Expert Boss Design — Epilogue Gaming](https://epiloguegaming.com/dark-souls-and-expert-boss-design/)

### 2.2 Phase Transitions

Multi-phase boss fights are a hallmark of the genre. Phase transitions serve multiple design purposes: they reset the player's learned patterns (forcing adaptation), they create narrative beats within the fight, and they reward persistence by signaling "you're making progress."

**Common phase transition patterns:**

| Pattern | Example | Design Effect |
|---------|---------|---------------|
| **HP threshold (same bar)** | Margit at 60% HP gains conjured weapons | Gradual escalation; player sees health bar depleting |
| **HP threshold (new bar)** | Malenia Phase 2: full new health bar | Psychological devastation; tests composure |
| **Transformation cutscene** | Maliketh transforms from Clergyman | Narrative payoff; new moveset replaces old entirely |
| **Environmental change** | Radahn crashes from orbit for Phase 2 | Spatial reset; changes arena dynamics |
| **Additive moveset** | Nameless King adds lightning to existing moves | Increases complexity without resetting learning |
| **Subtractive/replacement** | Sekiro's Genichiro: Phase 3 strips armor, changes entirely | Rewards pattern mastery by introducing entirely new challenge |

**Key design principle:** The best phase transitions add new attacks while preserving some familiar patterns. This means the player's hard-won knowledge of Phase 1 remains partially useful, preventing the feeling of starting from scratch while still demanding adaptation.

**The delayed attack problem.** Starting with Dark Souls 3 and intensifying through Elden Ring, bosses began using variable-timing wind-ups designed to bait panic rolls. An attack might hold its wind-up for 0.5 seconds or 2.0 seconds before releasing, making pure reaction-based dodging unreliable. Players must instead learn the specific timing of each attack variant. This is controversial — purists consider it excellent pattern-recognition design, while critics argue it crosses into input-reading and unfairness.

**Sources:**
- [The Best Boss Second Phases in Elden Ring — The Gamer](https://www.thegamer.com/elden-ring-best-boss-second-phases/)
- [Phase Mechanics — GameFAQs (Elden Ring)](https://gamefaqs.gamespot.com/boards/323053-elden-ring/80008026)
- [Analysing Dark Souls Trilogy Bosses — Medium](https://soryupill.medium.com/analysing-dark-souls-trilogy-bosses-dark-souls-part-1-tutorial-and-undead-burg-perish-bosses-45c10add19ce)
- [Taking Lessons in Boss Design from FromSoftware — Giant Bomb](https://www.giantbomb.com/souls/3025-2169/forums/taking-lessons-in-boss-design-from-from-software-1480943/)

### 2.3 Boss Attack Pool Design

Modern souls-like bosses maintain a pool of attacks selected based on proximity, player positioning, and randomized weighting:

- **Close-range pool:** Fast swipes, grabs, AOE stomps. Designed to punish players who stand too close.
- **Mid-range pool:** Lunges, weapon sweeps, delayed slams. The primary engagement range for melee characters.
- **Long-range pool:** Projectiles, charge attacks, gap-closers. Designed to prevent players from sitting at range safely.
- **Conditional attacks:** Triggered by specific player behavior — healing (boss punishes estus with a gap-closer), staying behind (tail swipe), maintaining distance too long (charging rush attack).

A well-designed boss has at minimum five attacks available at any time, with additional attacks added per phase. The randomized selection within proximity-based pools prevents fights from becoming purely scripted while maintaining fairness through consistent tells.

**Sources:**
- [The Impact of Dark Souls on Boss Design — Game Wisdom](https://game-wisdom.com/critical/impact-dark-souls-boss-design)
- [The Design Lessons Designers Fail to Learn from Dark Souls — Game Wisdom](https://game-wisdom.com/critical/designers-learn-dark-souls)

---

## 3. Interconnected World Design

### 3.1 The Lordran Principle

Dark Souls 1's world of Lordran is considered one of the greatest interconnected level designs in gaming history. The core principle: areas are folded and stacked in 3D space so that distant-seeming locations sit physically near each other. Corridors, stairwells, and vertical shafts connect areas, producing the sensation that the entire world folds back on itself.

**Design rules derived from Lordran:**

- **No area is an island.** Every zone connects to at least two other zones, creating a web rather than a linear sequence.
- **Vertical stacking.** Areas sit above and below each other. The Undead Burg sits above the Lower Undead Burg, which sits above the Depths, which connects to Blighttown. A player standing in one area can often see another area they've been to (or will go to) in the distance.
- **Hub-and-spoke with loops.** Firelink Shrine serves as a central hub, but the spokes loop back on each other. You can reach the same location via multiple paths, and discovering a shortcut between two seemingly distant areas creates an "aha!" moment that reinforces the world's coherence.
- **No fast travel (initially).** For the first half of Dark Souls 1, there is no fast travel between bonfires. The player must navigate the world on foot, which forces spatial learning and makes every shortcut discovery a genuine reward. The Lordvessel grants fast travel in the second half, after the player has internalized the world's layout. Notably, later titles (Dark Souls 2/3, Elden Ring) provide fast travel from the start, which many argue weakens the interconnected feel.

**Sources:**
- [Dark Souls 1: FromSoftware's Magnum Opus of Interconnected Level Design — The Gamer](https://www.thegamer.com/dark-souls-1-fromsoftwares-magnum-opus-of-interconnected-level-design/)
- [World Design Lessons from FromSoftware — Medium (James Roha)](https://medium.com/@Jamesroha/world-design-lessons-from-fromsoftware-78cadc8982df)
- [Why Bloodborne Doesn't Allow Fast Travel — Medium (Josh Li)](https://joshli1997.medium.com/why-bloodborne-doesnt-allow-fast-travel-between-lampposts-bonfires-109d373cc830)
- [Quora — Are Dark Souls Shortcuts Visual Tricks?](https://www.quora.com/Are-the-shortcuts-in-Dark-Souls-a-visual-trick-or-does-the-level-actually-loop-back-around-on-itself)

### 3.2 Shortcut Design

Shortcuts are the primary reward for exploration in souls-likes. They permanently reduce travel time and serve as tangible, mechanical proof that the player's progress matters.

**Shortcut design patterns:**

- **One-way doors.** The classic. A door that can only be opened from one side. The player approaches from the far side after a dangerous traversal and opens the door, creating a direct route back to a bonfire or previous area. The player sees the locked door first (seeding curiosity), then discovers the other side later (delivering satisfaction).
- **Elevator shortcuts.** A locked elevator or lift that connects a high and low area. Once activated, it runs permanently, collapsing a long vertical journey into seconds.
- **Ladder kicks.** A ladder that must be kicked down from above to become usable from below.
- **Breakable walls/illusory walls.** Hidden passages that reward thorough exploration with secret shortcuts or entire optional areas.

**Pacing function:** Shortcuts are strategically placed to appear just when backtracking would break flow. After a long, dangerous push through new territory, finding a shortcut back to the last bonfire releases tension and provides a safe reset point without undoing the player's sense of progress.

**Sources:**
- [Flow State Through Difficult Combat — KokuTech](https://www.kokutech.com/blog/gamedev/design-patterns/flow-state/dark-souls)
- [Why was the Interconnected World Scrapped from DS2 and DS3? — Quora](https://www.quora.com/Why-was-the-heavily-interconnected-world-scrapped-from-Dark-Souls-2-and-3-even-though-it-was-a-massive-success-in-Dark-Souls-1)

### 3.3 Bonfire/Checkpoint Placement

Bonfires create a fundamental tension: pushing forward into the unknown vs. retreating to safety. Their placement is the primary pacing tool in level design.

**Placement principles:**

- **After bosses.** Always. Defeating a boss must feel like earned progress, and a bonfire immediately after confirms it.
- **Before challenging sections.** A bonfire before a difficult area sets the "respawn point" close enough that death doesn't feel punishing, while still requiring the player to re-engage with the challenge.
- **At junction points.** Where the world branches, a bonfire serves as a decision point and a mental landmark.
- **Strategically sparse.** Too many bonfires trivialize the exploration loop. Too few make death too punishing. The best placements create stretches of genuine tension between safe points without crossing into tedium.

**The respawn trade-off:** Resting at a bonfire restores the player's healing items but respawns all non-boss enemies. This creates a cost to resting — the player must re-fight enemies on their path forward, which serves as both a learning tool (repeated encounters build mastery) and a resource consideration (is it worth resting and re-clearing, or pushing forward with limited healing?).

**Sources:**
- [Flowchart of the Bonfire Checkpoint System — ResearchGate](https://www.researchgate.net/figure/Flowchart-of-the-bonfire-checkpoint-system_fig3_359339844)
- [Dark Souls: A Look at Game Design and Time Management — Fextralife](https://fextralife.com/dark-souls-a-look-at-game-design-and-time-management/)

### 3.4 FromSoftware's Design DNA: King's Field to Elden Ring

The interconnected world philosophy predates Dark Souls. FromSoftware's King's Field series (1994-2001) established the studio's approach to environmental storytelling, interconnected level layouts, and deliberate pacing. Miyazaki has described Dark Souls' world as "a 3D Metroidvania" — areas are gated by ability, key items, or boss kills, and the world opens up nonlinearly as the player progresses.

The internal design philosophy at FromSoftware is reportedly "if we can connect it, we will." Miyazaki's collaborative approach to level design — communicating core concepts and letting designers fill in details — produces worlds that feel organic rather than designed, because different hands contributed different areas while adhering to shared connectivity principles.

**Sources:**
- [Move Over, Dark Souls: King's Field is Inspiring a New Wave — GameSpot](https://www.gamespot.com/articles/move-over-dark-souls-the-from-software-title-inspiring-a-new-wave-of-games-is-kings-field/1100-6507649/)
- [King's Field: How FromSoftware's First Game Started a Cycle — GamesRadar](https://www.gamesradar.com/kings-field-how-fromsoftwares-first-game-started-a-cycle-edge-magazine/)
- [Hidetaka Miyazaki and Collaborative Game Design — Kevin Sun](http://www.kevinsun.com/2021/12/hidetaka-miyazaki-and-collaborative.html)

---

## 4. Difficulty as Identity

### 4.1 The Philosophical Position

FromSoftware president Hidetaka Miyazaki has stated that the company does not include difficulty selection because they "want to bring everyone to the same level of discussion and enjoyment." The intent is that players face the challenge and overcome it "in ways that suit them as individuals" — through build variety, summoning help, grinding levels, or developing skill — so that "everyone feels that sense of accomplishment." Different difficulties would segment the playerbase and undermine the shared experience.

This is not merely a design preference; it is an identity statement. The difficulty is inseparable from the game's artistic expression. To play Dark Souls on an easier setting would be, in a meaningful sense, to play a different game.

### 4.2 The Argument Structure

The debate over souls-like difficulty typically involves five competing values:

| Value | Position |
|-------|----------|
| **Artistic intent** | The creator's vision includes a specific difficulty curve. Altering it alters the art. |
| **Consumer rights** | Players paid for the product and should be able to access its content. |
| **Social identity** | Overcoming shared challenges creates community bonds. Easy mode dilutes achievement. |
| **Accessibility** | Players with disabilities may be physically unable to meet the game's demands, which is exclusion, not challenge. |
| **Development resources** | Balancing multiple difficulty modes requires significant additional design and testing work. |

### 4.3 The "Hidden Difficulty Options"

Defenders of the fixed-difficulty model argue that souls-likes already have built-in difficulty modifiers:

- **Summoning.** Calling NPC or player phantoms to assist in boss fights dramatically reduces difficulty.
- **Overleveling.** Grinding souls/runes to outlevel content is always an option.
- **Build choice.** Magic builds, particularly in Elden Ring, trivialize content that is brutal for melee characters.
- **Equipment upgrades.** A fully upgraded weapon can double or triple damage output compared to an unupgraded weapon of the same level.
- **Spirit Ashes (Elden Ring).** Summoned allies that effectively split boss aggression, radically reducing difficulty.
- **Guides and community knowledge.** The communal nature of discovering strategies, shortcuts, and cheese tactics is part of the design.

### 4.4 Genre Evolution (2024-2025)

The genre has matured. 2025 titles show clearer boss tells, more consistent stamina costs, better checkpoint placement, and reduced long runbacks. The challenge remains in the boss fights themselves rather than in the logistics of reaching them. Several recent indie souls-likes have included optional accessibility features (assist modes, practice arenas) without traditional difficulty selection, threading the needle between artistic vision and inclusive design.

**Sources:**
- [From Software Explains Why Dark Souls Doesn't Have Difficulty Settings — Gamepur](https://www.gamepur.com/news/why-darks-souls-dont-have-difficulty-settings)
- [Designed Difficulty: Analyzing Challenge in Dark Souls — Medium](https://medium.com/@jackworiain/designed-difficulty-analyzing-challenge-in-dark-souls-b699e8ce273f)
- [The Dark Souls Difficulty Debate — Backlog Adventures](https://backlogadventures.com/2016/04/28/darksoulshard28/)
- [The Forgotten Difficulty Options of Dark Souls — Queer Queenly Writing](https://queerqueenlywriting.wordpress.com/2021/07/22/the-forgotten-difficulty-options-of-dark-souls/)
- [Dark Souls, Difficulty, and Accessibility — Game Bias](https://gamebias.wordpress.com/2016/04/29/dark-souls-difficulty-and-accessibility/)
- [Difficulty Options and the Polemic — Medium (Critical Inputs)](https://medium.com/@criticalinputs3/difficulty-options-notes-about-the-polemic-regarding-dark-souls-and-hard-games-5b649780b1ec)
- [The Evolving Landscape of Soulslike Games in 2025 — Oreate AI](https://www.oreateai.com/blog/the-evolving-landscape-of-soulslike-games-in-2025/7f217380cf084feb8c8fa32a3cd2d1b5)

---

## 5. Death and Corpse-Run Mechanics

### 5.1 The Souls/Bloodstain System

When a player dies in Dark Souls, they lose all accumulated souls (the universal currency for leveling up, buying items, and upgrading equipment). A bloodstain appears at their death location. If the player reaches the bloodstain without dying again, they recover all lost souls. If they die before reaching it, those souls are permanently lost.

**Design effects:**

- **Death has weight.** Unlike most games where death is a minor inconvenience (reload checkpoint, try again), losing potentially hours of accumulated currency creates genuine stakes.
- **Mini-goal generation.** After dying, the player has an immediate objective — reach their bloodstain — which cuts through any paralysis or frustration. There is always something to do, even after failure.
- **Risk escalation.** The more souls a player carries, the higher the stakes. This naturally creates tension that escalates as the player pushes deeper without spending their souls.
- **Spending pressure.** The mechanic incentivizes spending souls promptly rather than hoarding, which keeps the player engaging with the leveling and upgrade systems regularly.

### 5.2 Variations Across the Genre

| Game | Currency | Death Mechanic | Unique Twist |
|------|----------|---------------|--------------|
| Dark Souls | Souls | Bloodstain at death location; one chance to recover | Humanity also lost (limits summons, kindling) |
| Bloodborne | Blood Echoes | Same as DS, but echoes can be absorbed by nearby enemies | Must kill the enemy holding your echoes to recover them |
| Sekiro | Sen + XP | Lose half of both on death, no recovery | Unseen Aid: random chance to keep everything (decreases with deaths) |
| Elden Ring | Runes | Bloodstain system, same as Dark Souls | Stakes of Marika provide secondary respawn points near bosses, reducing runback |
| Hollow Knight | Geo | Shade appears at death location; must defeat it to recover Geo | Shade is a hostile enemy that fights back |
| Salt and Sanctuary | Salt | Dropped at death location; absorbed by the enemy that killed you | Must kill that specific enemy to recover salt |
| Lies of P | Ergo | Dropped at death location; one chance to recover | Star Fragments allow safe Ergo storage |

### 5.3 The Psychological Loop

The corpse-run mechanic creates a specific emotional arc:

1. **Confidence → Overextension.** Player pushes forward, accumulating currency.
2. **Death → Panic.** Large currency loss creates urgency.
3. **Cautious retrieval → Tension.** The run back to the bloodstain is nerve-wracking because a second death means permanent loss.
4. **Recovery → Relief.** Successfully retrieving the bloodstain creates a dopamine spike.
5. **Or: Second death → Acceptance/Anger.** Permanent loss forces the player to let go and start fresh, which (paradoxically) can be freeing.

The mechanic works because the currency is always renewable. Losing 50,000 souls stings, but souls can always be earned again. The loss is never truly permanent in a progression sense — it's a setback, not a wall. This is critically different from permadeath games where progress itself is lost.

**Sources:**
- [Philipp Stenger — Death Mechanic of Dark Souls (2016 PDF)](https://philippstenger.com/wp-content/uploads/2019/03/PhilippStenger_DeathMechanicDarkSouls_2016.pdf)
- [Dark Souls: An Engine of Punishment — Medium (Power Level)](https://medium.com/power-level/dark-souls-an-engine-of-punishment-13f1d4597806)
- [Another Crab's Treasure Devs Detail Corpse Run — Game Rant](https://gamerant.com/another-crabs-treasure-corpse-run-soulslike-difficulty-accessibility/)
- [Difficulty, Deception and Death — Gameopedia](https://gameopedia.com/blogs/difficulty-deception-and-death-the-design-of-a-souls-like)

---

## 6. Character Build Variety

### 6.1 The Stat Architecture

Souls-likes typically feature 8-10 stats governing character capabilities:

| Stat | Governs | Build Archetype |
|------|---------|-----------------|
| **Vigor/Vitality** | HP | Universal (everyone needs some) |
| **Endurance** | Stamina | Universal (action budget) |
| **Strength** | Heavy weapon scaling, equip load | Tank/Bruiser: heavy armor, greatswords, greatshields |
| **Dexterity** | Fast weapon scaling, cast speed | Finesse: katanas, curved swords, bows |
| **Intelligence** | Sorcery scaling | Mage: ranged spells, magic weapons |
| **Faith** | Miracle/Incantation scaling | Cleric/Paladin: heals, buffs, holy damage |
| **Arcane/Luck** | Status effect scaling, item discovery | Bleed/Poison specialist |
| **Attunement/Mind** | FP (spell resource), spell slots | Caster resource pool |

### 6.2 Build Archetypes and Playstyle Impact

Build variety in souls-likes is not cosmetic — it fundamentally changes how the game is played:

- **Strength builds** favor trading hits (hyper-armor on heavy weapons), shield-tanking, and exploiting large punishment windows. They struggle against fast bosses with small windows.
- **Dexterity builds** favor rapid attacks, dodge-heavy play, and sustained DPS. They struggle against enemies that don't stagger easily.
- **Magic builds** play at range, with entirely different encounter dynamics — managing FP (mana), maintaining distance, and exploiting elemental weaknesses. In Elden Ring especially, powerful sorceries can trivialize content that is brutal for melee.
- **Quality builds (STR/DEX)** sacrifice specialization for versatility, able to use most weapons effectively.
- **Hybrid builds (STR/FTH, DEX/INT)** unlock unique weapon categories and playstyles not available to pure builds — e.g., Dark Souls 3's pyromancies scale with both INT and FTH.
- **Challenge builds** (SL1/no-hit runs) represent the far end of player-driven difficulty scaling, possible because the game's systems are deep enough to support radically constrained play.

### 6.3 Soft Caps and Build Investment

Stats exhibit diminishing returns past certain thresholds (soft caps). This creates meaningful choice constraints — you cannot max every stat, so builds must specialize. The soft cap system also creates natural "stopping points" for each stat that guide informed players toward efficient builds while allowing less experienced players to explore freely.

In Elden Ring, most stats soft-cap at 40-60, with some having secondary soft caps at 80. This means a pure Strength build with 60 STR and 40 VIG/END has fundamentally different capabilities than a spellsword with 40 INT, 30 DEX, and 40 VIG — both are viable, but against different content and with different playstyles.

**Sources:**
- [PvE Builds — Dark Souls Wiki (Fextralife)](https://darksouls.wiki.fextralife.com/PvE+Builds)
- [Best RPGs with Build Diversity — Game Rant](https://gamerant.com/rpgs-best-build-diversity-multiclass-skill-tree/)
- [9 Non-Souls RPGs with Insane Build Variety — DualShockers](https://www.dualshockers.com/non-souls-rpgs-with-insane-build-variety/)

---

## 7. Enemy Placement and Encounter Design

### 7.1 The Undead Burg Masterclass

Dark Souls 1's Undead Burg is the most analyzed example of enemy placement in the genre. The Level Design Book provides a detailed breakdown of how it teaches combat mechanics through encounter design rather than tutorials:

**Teach / Test / Twist pacing:**

1. **Teach.** Introduce a mechanic in a safe or low-risk context. The first hollow in Undead Burg stands alone, facing away from the player, providing an easy first kill.
2. **Test.** Present the mechanic in a standard challenge. Two hollows together require the player to manage aggro and positioning.
3. **Twist.** Add a complication that subverts expectations. An archer on a ledge above forces the player to juggle melee threats while under ranged fire.

### 7.2 Enemy Placement Principles

- **Enemies as wayfinding.** Enemies are breadcrumbs. Their placement guides the player's path through the level. In the Undead Burg, the third enemy in the first encounter starts at the back of the bridge, pulling the player across to the next area.
- **Sight lines and ambush training.** Early encounters train the player to check corners and look up. Enemies are placed around blind corners, on ledges above, and in alcoves to teach spatial awareness. Later areas exploit these learned behaviors with more sophisticated ambushes.
- **Archer elevation.** Ranged enemies are placed on elevated positions to create multi-threat encounters (melee + ranged). Height gives the archer a firing line, locks it to a position, and forces the player to prioritize — deal with melee first (risk getting shot) or rush the archer (risk getting flanked).
- **Proximity-triggered reinforcements.** Some encounters use timed reinforcements — if the player takes too long with the initial enemies, more join from nearby positions. This punishes excessive caution and rewards efficient combat.
- **Enemy density scaling.** Early areas have sparse enemy placement with generous spacing. Later areas increase density, combine enemy types, and use tighter spaces to create compound threats.

### 7.3 Enemy Behavior Design

Enemies in souls-likes use proximity-based attack selection with randomized weighting:

- **Proximity zones.** Each enemy has detection, aggro, and attack ranges. Different attacks trigger at different distances — a hollow might use a quick slash at close range and a lunging thrust at medium range.
- **Patrol patterns.** Some enemies patrol predetermined routes, creating timing-based challenges. The player can observe a patrol, find the gap, and slip through — or engage when the enemy's back is turned.
- **Group dynamics.** Enemies in groups are staggered in placement and aggro range so they engage sequentially rather than simultaneously (at least in well-designed encounters). This prevents unavoidable group attacks while maintaining pressure.
- **Environmental hazards.** Enemies are placed near cliffs, fire traps, narrow bridges, and other hazards to create compound threats. The player must manage combat mechanics AND spatial awareness simultaneously.

**Sources:**
- [Undead Burg (Dark Souls 1) — The Level Design Book](https://book.leveldesignbook.com/studies/sp/undead-burg)
- [Dark Souls 2 Enemy Placement and Game Design — Facebook Group Discussion](https://www.facebook.com/groups/darksoulsseathposting/posts/1130408524840381/)
- [The Design Lessons Designers Fail to Learn from Dark Souls — Game Wisdom](https://game-wisdom.com/critical/designers-learn-dark-souls)
- [Dark Souls: A Look at Game Design and Time Management — Fextralife](https://fextralife.com/dark-souls-a-look-at-game-design-and-time-management/)

---

## 8. Diablo-Like ARPG Design

### 8.1 Loot Explosion Psychology

The "loot explosion" — a shower of items erupting from a slain boss or opened chest — is the defining moment of the ARPG genre. Its effectiveness rests on several psychological principles:

- **Variable ratio reinforcement.** The most addictive reward schedule in behavioral psychology. Players don't know when a legendary will drop, only that it might drop at any time. This uncertainty drives continuous play.
- **Anticipation over acquisition.** A good loot table is about "controlled randomization" — the player shouldn't know what they're going to find, only that they know when it's going to happen. The anticipation is as important as the actual reveal.
- **Visual spectacle.** Items physically flying out of enemies with color-coded beams (orange for legendary, green for set) create an instant visual hit before the player even reads the stats. The spectacle itself is rewarding.
- **Near-miss psychology.** Finding a legendary with almost-perfect stats (one bad affix, slightly low roll) creates the "almost!" feeling that drives continued farming.

### 8.2 Item Rarity Tiers

The Diablo-originated color-coded rarity system has become a universal standard:

| Tier | Color (Diablo) | Drop Rate Example | Design Purpose |
|------|----------------|-------------------|----------------|
| Normal (White) | White | ~40-50% | Vendor fodder; crafting materials |
| Magic (Blue) | Blue | ~25-30% | 1-2 random affixes; early upgrades |
| Rare (Yellow) | Yellow | ~15-20% | 3-6 random affixes; core progression items |
| Legendary (Orange) | Orange | ~3-8% | Fixed unique power + random affixes; build-defining |
| Set (Green) | Green | ~2-5% | Bonuses when wearing 2/4/6 pieces; build frameworks |
| Ancient/Mythic | Orange (special) | <1% | Higher stat rolls on legendary; chase items |

**Loot table structure:** Each enemy has a loot table defining what items it can drop. More sophisticated systems use two tables: a base table (what items can drop) and an affix table (what modifiers those items receive). Affix tables are often grouped by rarity — certain powerful affixes only appear on Rare or higher items.

**Sources:**
- [Defining Loot Tables in ARPG Game Design — Game Developer](https://www.gamedeveloper.com/design/defining-loot-tables-in-arpg-game-design)
- [Defining Loot Tables — Game Wisdom](https://game-wisdom.com/critical/loot-tables-game-design)
- [Five Tips for Making Better Loot Experiences — Game Developer](https://www.gamedeveloper.com/design/five-tips-for-making-better-loot-experiences-in-games)
- [Diablo 4 Loot System Explained — PCGamesN](https://www.pcgamesn.com/diablo-4/loot-system)
- [Color-Coded Item Tiers — TV Tropes](https://tvtropes.org/pmwiki/pmwiki.php/Main/ColorCodedItemTiers)

### 8.3 Rift/Endgame Systems

The endgame loop — the gameplay system that keeps players engaged after the campaign — is what separates a 40-hour ARPG from a 400-hour one.

**Diablo 3 Greater Rifts:**

- Procedurally generated dungeon levels with escalating difficulty.
- Timed: 15-minute target to clear and defeat the Rift Guardian.
- Greater Rift level (GR1 through GR150+) provides infinite scaling difficulty.
- All loot drops from the final Guardian, not during the rift itself — this concentrates the reward moment and prevents loot-distraction during timed play.
- GR level determines gem upgrade chances, creating a direct power → progression feedback loop.
- Leaderboards provide competitive motivation for pushing higher GR levels.

**Diablo 4 Endgame Systems:**

- **Torment Tiers.** Difficulty scaling that gates access to higher-quality loot (Ancestral items, Greater Affixes).
- **Pit of the Artificer.** GR-equivalent with timed dungeon runs and scaling difficulty.
- **Helltides.** Open-world events with ambient environmental threats and exclusive loot.
- **Loot Filtering (Lord of Hatred expansion).** Players can hide, highlight, and recolor item drops based on custom rules — essential quality-of-life for high-volume endgame farming.

**Path of Exile Atlas of Worlds:**

- 115+ procedurally modified maps connected in an Atlas web.
- Maps are items themselves — craftable with currency to increase difficulty and rewards (quality, modifiers, corruption).
- Atlas passive skill tree lets players specialize their endgame (more boss encounters, specific league mechanics, higher drop rates).
- Generic map items (post-3.28 Mirage) let players choose their preferred layout, replacing the old system of specific map types.
- League mechanics (Breach, Delirium, Ritual, etc.) layer additional challenges and rewards on top of base maps.
- The atlas system creates effectively infinite endgame content from a finite set of layouts through combinatorial modification.

**Sources:**
- [Greater Rift Mechanics — Maxroll.gg](https://maxroll.gg/d3/resources/greater-rift-explained)
- [A Total Guide to Greater Rifts — PureDiablo](https://www.purediablo.com/a-total-guide-to-greater-rifts)
- [Atlas of Worlds Explained — Maxroll.gg](https://maxroll.gg/poe/getting-started/atlas-explained)
- [Diablo 4 Loot and Endgame Explained — GamesRadar](https://www.gamesradar.com/diablo-4-loot-and-endgame-explained-as-the-action-rpg-nears-a-significant-milestone/)
- [Gear Systems and Itemization Overview — Icy Veins](https://www.icy-veins.com/d4/guides/gear-systems-and-itemization-overview/)
- [Is Diablo IV's Itemization Killing Progression? — Icy Veins](https://www.icy-veins.com/d4/news/is-diablo-ivs-itemization-killing-progression/)

### 8.4 Seasonal Design

The seasonal model (3-4 month resets) serves multiple design purposes:

- **Fresh start equity.** All players start at level 1 simultaneously, creating a shared community moment.
- **Meta rotation.** Set bonuses, item changes, and balance patches shift the viable build landscape each season.
- **FOMO engagement.** Season-exclusive cosmetics and achievements create urgency to play during the window.
- **Design iteration.** Seasons allow developers to test new mechanics in a time-boxed context, keeping only what works.

---

## 9. Hack-and-Slash Style Ranking and Combo Systems

### 9.1 Devil May Cry's Style Meter

The DMC style ranking system is the gold standard for rewarding combat variety over efficiency. It judges not just whether you won, but how stylishly you fought.

**Ranking tiers:** D → C → B → A → S → SS → SSS

**How the meter works:**

- The meter fills as you land hits and chain attacks.
- **Variety is rewarded.** Using the same attack repeatedly provides diminishing returns. Mixing different moves, weapons, and techniques fills the meter faster.
- **Timing matters.** The meter drains between attacks. Sustained aggression with no gaps maintains or builds rank.
- **Getting hit devastates rank.** Taking damage drops the meter back to D, creating an additional incentive for perfect play.
- **End-of-battle scoring.** The rank at the moment of an enemy's death determines bonus currency drops. Mission-end grades factor in time, style, damage taken, and items used.

**Evolution across DMC titles:**

- **DMC1-2:** Style meter increases based on sustained aggression — keep attacking without pausing.
- **DMC3:** Introduced the requirement to mix moves. Repeating the same combo stops filling the meter. This was the inflection point that turned the style meter from a damage tracker into a creativity reward system.
- **DMC4:** Refined the system with Nero's unique mechanics (Red Queen exceed system, Devil Bringer).
- **DMC5:** Triple-protagonist system (Nero, Dante, V) each with fundamentally different style scoring dynamics. Dante's weapon/style switching (four melee weapons, four ranged weapons, four styles, switchable in real-time) provides the deepest combo expression in the genre.
- **DmC: Devil May Cry (reboot):** Added a gameplay effect to style rank — Dante's movement speed increases at higher ranks, creating a positive feedback loop where stylish play literally makes the character faster.

**Sources:**
- [Stylish Rank — Devil May Cry Wiki (Fandom)](https://devilmaycry.fandom.com/wiki/Stylish_Rank)
- [DmC/3/4 Style Meter Behavior — Devil May Cry Forums](https://devilmaycry.org/threads/dmc-3-4-style-meter-behavior.23616/)
- [Devil May Cry 5 Review — WhyNow Gaming](https://whynowgaming.com/devil-may-cry-5-review-hack-slash-and-enjoy/)
- [DMC5 Weapons and Combo Guide — GamesRadar](https://www.gamesradar.com/devil-may-cry-5-weapons-combo-sss-rank-how-to/)
- [Combat Mechanics: Defining the Hack and Slash Genre — GameFAQs](https://gamefaqs.gamespot.com/boards/241018-devil-may-cry-5/76772239)

### 9.2 The Style Meter's Influence

DMC's real-time grading inspired a wave of derivatives:

- **Bayonetta:** Pure Platinum scoring per-verse (individual combat encounter), judging time, combo points, and damage taken. Witch Time adds a defensive skill expression layer.
- **Metal Gear Rising: Revengeance:** Blade Mode precision cutting + combo scoring.
- **Ninja Gaiden:** Chapter-end grades based on time, kills, and karma (style points).
- **Batman Arkham series:** Freeflow combat variation bonus (XP multiplier for using different moves) echoes DMC's variety reward.
- **Dust: An Elysian Tail / Indie titles:** Combo multipliers that reward sustained chains.

### 9.3 Design Tension: Style vs. Efficiency

The style meter creates a deliberate tension between optimal play and safe play. The fastest way to kill enemies (spam your strongest attack) is the least stylish. The most stylish approach (varied combos, weapon switching, taunts) is slower and riskier. This tension is the core engagement loop — it turns every encounter into both a combat challenge and an expressive performance.

**Wicked Weave reset (Bayonetta-specific):** In Bayonetta, the diminishing returns on repeated attacks can be fully reset by landing a Wicked Weave (combo-ender summon attack), which restores full point value to the next five punches and kicks. This creates a natural combo rhythm: build → Weave → reset → build.

**Sources:**
- [Bayonetta 2 Combat Scoring System — Nintendo Life](https://www.nintendolife.com/news/2018/02/guide_bayonetta_2_-_how_the_combat_scoring_system_works_and_how_to_get_a_platinum_trophy_in_every_battle)
- [Combo System (Bayonetta) — Bayonetta Wiki (Fandom)](https://bayonetta.fandom.com/wiki/Combo_System_(Bayonetta))

---

## 10. Stamina-Less Action Combat

### 10.1 God of War (2018) — The Over-the-Shoulder Hybrid

God of War (2018) represents a deliberate pivot from the original series' fixed-camera hack-and-slash toward a more deliberate, souls-influenced (but stamina-less) action system:

**Key design decisions:**

- **No stamina bar.** Blocking, dodging, and attacking cost no resource. The player can act continuously without managing an action budget. This removes the souls-like's resource-management layer in favor of pure real-time decision-making.
- **Last-second dodge reward.** Performing a dodge at the last moment triggers a brief slow-motion window and a damage bonus. This is a direct parallel to Bayonetta's Witch Time, rewarding precision timing without a stamina cost.
- **Red/Yellow attack indicators.** Unblockable attacks flash red (must dodge), blockable-but-staggering attacks flash yellow (can parry for advantage). This visual language provides instant readability without requiring the player to memorize every enemy animation.
- **Runic attacks on cooldown.** Special attacks use a cooldown timer rather than a mana or stamina cost, preventing spam while avoiding resource-depletion anxiety.
- **Axe throw/recall.** The Leviathan Axe can be thrown and recalled, creating a unique ranged/melee hybrid that no stamina system could accommodate (constant throwing + recalling would drain any stamina bar).

### 10.2 Bayonetta — The Performative Combat System

Bayonetta's combat system is designed around continuous, uninterrupted aggression:

**Core mechanics:**

- **Dodge Offset.** The system that defines PlatinumGames combat. By holding an attack button during a dodge, the player preserves their position in a combo string. They can start a combo, dodge mid-combo, and continue the same combo after dodging — without restarting from the first hit. This mechanic appeared across PlatinumGames titles (Nier: Automata, Astral Chain, Metal Gear Rising) and was adopted by God of War (2018), where step-dodging preserves Kratos's combo strings.
- **Witch Time.** Dodging at the last possible moment triggers Witch Time — a slow-motion window where the player can attack freely while enemies are frozen. This is the primary defensive mechanic and the primary reward for precise timing. Unlike souls-like i-frames (which merely prevent damage), Witch Time actively rewards defense with offensive opportunity.
- **Weapon pairing.** Bayonetta equips weapons to both hands and feet, creating four-weapon loadouts with unique combo interactions. Different weapon combinations produce different Wicked Weave finishers and combo properties.
- **No stamina cost on anything.** The player can attack, dodge, jump, and combo indefinitely. The only "cost" is positioning and timing — being in the wrong place at the wrong time results in damage, which affects the end-of-verse score.

### 10.3 Design Philosophy Contrast: Stamina vs. Stamina-Less

| Dimension | Stamina-Based (Souls) | Stamina-Less (DMC/Bayonetta/GoW) |
|-----------|----------------------|--------------------------------|
| **Core tension** | Resource management | Timing and positioning |
| **Pace** | Methodical, deliberate | Fast, continuous |
| **Defensive cost** | Dodge costs stamina (can exhaust) | Dodge is free (but mistiming costs HP/score) |
| **Offensive cost** | Each swing depletes action budget | No direct cost; opportunity cost only |
| **Skill expression** | Efficiency (maximize output per stamina spent) | Creativity (maximize variety and spectacle) |
| **Punishment for mistakes** | Resource depletion → vulnerability window | HP loss → score penalty |
| **Power fantasy** | Earned mastery over hostile systems | Expressive dominance over enemies |

**Sources:**
- [Dodge Offset — Bayonetta Wiki (Fandom)](https://bayonetta.fandom.com/wiki/Dodge_Offset)
- [PlatinumGames' Hidden Fight Mechanic Explained — Screen Rant](https://screenrant.com/dodge-offset-bayonetta-nier-metal-gear-rising-platniumgames/)
- [Bayonetta's Witch Time vs. Its Derivatives — Parry Everything](https://parryeverything.com/2022/10/31/bayonettas-witch-time-is-better-than-most-of-its-derivatives/)
- [God of War Combat Tips — Push Square](https://pushsquare.com/news/2018/04/guide_god_of_war_combat_tips_and_tricks_for_beginners)
- [Combat Fundamentals — Bayonetta 2 — AntMag.NET](https://www.antmag.net/guide/bayonetta-2/getting-started/combat-fundamentals)

---

## 11. Indie Souls-Likes

### 11.1 Hollow Knight — The 2D Souls-Metroidvania Benchmark

Hollow Knight (Team Cherry, 2017) fused souls-like mechanics with metroidvania structure to create what many consider the gold standard for 2D souls-likes.

**Souls-like elements:**

- **Geo (currency) loss on death.** When the player dies, they lose all carried Geo and a Shade appears at the death location. Unlike a passive bloodstain, the Shade is a hostile enemy that must be defeated to recover the Geo. This adds a small combat challenge to the retrieval, escalating the corpse-run mechanic.
- **Bench system.** Benches are the bonfire equivalent — resting restores health (Masks) and serves as the respawn point, but also respawns all enemies. Bench placement follows the same pacing principles as Dark Souls bonfires.
- **Soul resource.** Attacking enemies generates Soul, which can be spent on healing (Focus) or offensive spells (Vengeful Spirit, Shade Soul, etc.). This creates a constant tension between using Soul for safety (healing) or offense (damage), especially in boss fights.
- **Deliberate, weighty combat.** The Knight's nail attacks have commitment — you can't cancel mid-swing. Healing requires holding Focus for approximately one second while standing still, creating large vulnerability windows.

**Metroidvania elements:**

- **Ability-gated progression.** Movement abilities (Mantis Claw for wall jumping, Monarch Wings for double jump, Crystal Heart for horizontal dash, Shade Cloak for phasing through enemies/objects) unlock access to previously inaccessible areas.
- **Interconnected map.** The kingdom of Hallownest consists of 15+ interconnected areas with unique themes, enemies, and environmental hazards. The map is nonlinear, offering multiple viable progression paths.
- **Charm system.** Charms are passive abilities equipped at benches, consuming limited Notch slots. With 45 charms and various Notch combinations, the charm system provides build variety comparable to souls-like stat allocation. Certain charms fundamentally change playstyle (e.g., Quick Focus for faster healing, Steady Body for removing attack recoil, Grubberfly's Elegy for ranged nail beams at full HP).

**Sources:**
- [Hollow Knight — Wikipedia](https://en.wikipedia.org/wiki/Hollow_Knight)
- [10 Hollow Knight Design Choices That Made It a Modern Classic — DualShockers](https://www.dualshockers.com/hollow-knight-design-choices-that-made-it-a-modern-metroidvania-classic/)
- [Do Hollow Knight's Soulslike Mechanics Enhance or Hinder? — ResetEra](https://www.resetera.com/threads/do-you-think-that-hollow-knights-soulslike-mechanics-enhance-or-hinder-the-overall-experience.916977/)
- [How to Design a Great Metroidvania Map — PC Gamer](https://www.pcgamer.com/how-to-design-a-great-metroidvania-map/)

### 11.2 Salt and Sanctuary — The 2D Dark Souls

Salt and Sanctuary (Ska Studios, 2016) is one of the earliest and most direct 2D translations of the Dark Souls formula.

**Core systems:**

- **Class system.** Eight starting classes (Knight, Mage, Thief, Cleric, Chef, Pauper, Paladin, Hunter) with distinct starting gear and stats. Like Dark Souls, class determines starting point but not build destiny.
- **Tree of Skill.** A massive interconnected skill web divided into branches (Strength, Dexterity, Magic, Wisdom, Endurance) with hundreds of nodes. This replaces Dark Souls' simple stat-leveling with a more visual, path-based progression system.
- **Equipment load.** Directly from Dark Souls — heavier equipment slows dodge rolls and increases stamina consumption.
- **Creed system (Devotion).** Seven factions (Creeds) that function like covenants. Each Sanctuary is tied to a Creed, offering unique items, NPC services, and upgrade paths. Devotion increases by defeating bosses and offering certain items, unlocking better rewards.
- **Stamina-based combat.** No animation cancelling. Dodge-rolling affected by equip load. 600+ items across multiple weapon categories with unique movesets (one-handed, two-handed, shields, ranged, magic).
- **Sanctuary system.** Player-controlled bonfires. Sanctuaries can be claimed and populated with NPCs (guide, merchant, blacksmith, cleric) using idols, creating personalized rest stops.

**Design contribution:** Salt and Sanctuary proved that the souls-like formula translates to 2D without losing its essential character. The vertical level design (platforming + combat) and the creed/sanctuary customization system were genuine innovations that influenced subsequent 2D souls-likes.

**Sources:**
- [Salt and Sanctuary — Wikipedia](https://en.wikipedia.org/wiki/Salt_and_Sanctuary)
- [Salt and Sanctuary Review: Finding the Soul of 2D Action — Game Informer](https://gameinformer.com/games/salt_and_sanctuary/b/playstation4/archive/2016/03/30/finding-the-soul-of-2d-action.aspx)
- [Salt and Sanctuary Beginner's Guide — DazePuzzle](https://game.dazepuzzle.com/salt-and-sanctuary-beginners-guide/)
- [Salt and Sanctuary Wiki — Fextralife](https://saltandsanctuary.wiki.fextralife.com/Salt+and+Sanctuary+Wiki)

### 11.3 Lies of P — The Refinement Generation

Lies of P (Neowiz Games / Round8 Studio, 2023) represents the maturation of the indie souls-like — a game that doesn't just imitate Dark Souls but innovates on the formula with two standout systems.

**Weapon Assembly System:**

Every weapon consists of two parts — a Blade and a Handle — that can be separated and recombined:

- **Blade** determines damage type, base damage, and the weapon's unique Fable Art (special attack).
- **Handle** determines moveset (light/heavy attack animations), stat scaling, and stamina cost.
- Players can combine any blade with any handle, creating hybrid weapons that mix damage types and movesets. A slow, heavy greatsword blade on a fast rapier handle creates a fast weapon with greatsword damage. This system provides hundreds of weapon combinations from a relatively small set of components.
- The system mirrors the game's Pinocchio theme — the protagonist is a puppet whose mechanical parts can be swapped and customized.

**Guard Regain System:**

Lies of P's defensive mechanic is a fusion of Dark Souls blocking and Bloodborne rally:

1. Successfully guarding (blocking) an attack reduces HP but converts the damage into a visible "Guard Regain" bar (orange HP overlay).
2. Attacking enemies after guarding recovers the Guard Regain as actual HP.
3. Taking an unblocked hit erases all accumulated Guard Regain instantly.
4. This creates a risk-reward rhythm: block → counterattack to recover HP → risk the next block. Players who commit to aggressive play after blocking are rewarded; players who retreat after blocking lose the HP permanently.

**Perfect Guard** is a separate mechanic — a precisely timed block that negates all damage and builds the enemy's stagger gauge. Mastering perfect guard transforms Lies of P from a defensive experience into an aggressive, rhythm-based combat system resembling Sekiro's deflect loop.

**World design:** While more linear than Dark Souls, Lies of P's city of Krat is densely packed with shortcuts, alternate paths, and hidden areas within each zone. The linearity is offset by environmental density — every room and corridor has purpose.

**Sources:**
- [Lies of P Weapon Assembly Feature — Game Rant](https://gamerant.com/lies-of-p-weapon-assemble-feature-future-soulslike-games/)
- [Lies of P Weapon Customization — Kotaku](https://kotaku.com/lies-of-p-weapon-customization-blade-handle-crank-1850854588)
- [Combat — Lies of P Wiki (Fextralife)](https://liesofp.wiki.fextralife.com/Combat)
- [Lies of P Review — Seasoned Gaming](https://seasonedgaming.com/2023/09/29/review-lies-of-p-just-like-a-real-boy/)
- [Lies of P: Soulslike Tips — Game Informer](https://gameinformer.com/tips/2023/09/19/lies-of-p-20-soulslike-tips-tricks-secrets-and-more-to-help-pinocchio-survive-krat)

### 11.4 Other Notable Indie Souls-Likes

| Game | Year | Platform | Key Innovation |
|------|------|----------|----------------|
| **Nioh / Nioh 2** | 2017/2020 | 3D | Ki Pulse (active stamina recovery), three stances per weapon, loot-ARPG hybrid |
| **Mortal Shell** | 2020 | 3D | "Harden" mechanic (turn to stone mid-animation for one free hit absorption) |
| **Blasphemous** | 2019 | 2D | Catholic horror aesthetic, combo-based combat, prayers as spells |
| **Death's Gambit** | 2018 | 2D | Class-specific abilities, souls invested in death locations as stat boosts |
| **Tunic** | 2022 | Isometric | Zelda-like exploration with souls-like combat, instruction-manual meta-puzzle |
| **Another Crab's Treasure** | 2024 | 3D | Shell-swapping (each shell = different moveset), explicit accessibility options |
| **Thymesia** | 2022 | 3D | Plague weapons (steal enemy attacks), aggressive rally-like system |
| **Stellar Blade** | 2024 | 3D | Blend of Sekiro parry, Bayonetta dodge, and Nier: Automata aesthetics |

**Sources:**
- [Defining the Souls Series: Feature Analysis from Demon's Souls to Hollow Knight — Oreate AI](https://www.oreateai.com/blog/defining-the-souls-series-an-analysis-of-soullike-game-features-from-demons-souls-to-hollow-knight/dbe18f1b2d98c2fd2c13a8be42f26f91)
- [Lies of P and 14 Other Best Soulslikes Not Made by FromSoftware — CBR](https://www.cbr.com/lies-of-p-best-soulslikes-not-fromsoftware/)
- [Best Soulslike Game Maps — DualShockers](https://www.dualshockers.com/best-soulslike-game-maps/)
- [What Is a Souls-Like? Game Devs Explain — GamesRadar](https://www.gamesradar.com/what-is-a-souls-like-developers-explain/)

---

## 12. Cross-Genre Design Principles

### 12.1 The Spectrum of Action RPG Combat

These genres exist on a spectrum defined by two axes:

```
                    High Resource Management
                           |
            Dark Souls     |     Diablo
            (stamina,      |     (cooldowns,
             deliberate)   |      resources,
                           |      builds)
                           |
Low Combo Depth -----------+----------- High Combo Depth
                           |
            Elden Ring     |     Devil May Cry
            (open world,   |     (style meter,
             build variety)|      weapon switching)
                           |
                    Low Resource Management
                         (Bayonetta, GoW)
```

### 12.2 Shared Design Lessons

Despite their differences, all action RPG subgenres converge on several universal principles:

1. **Readable enemy attacks.** Whether a Dark Souls boss telegraph, a DMC enemy wind-up, or a Diablo elite affix visual, the player must be able to identify threats before they land. Fairness requires readability.

2. **Risk-reward proportionality.** Higher risk must yield proportionally higher reward. A souls-like boss's biggest attack has the longest recovery (biggest punishment window). A DMC's most difficult combo yields the most style points. A Diablo GR's highest tier drops the best loot.

3. **Mastery layering.** Floor (minimum competence to progress) should be accessible. Ceiling (maximum performance expression) should be distant. The gap between floor and ceiling is where long-term engagement lives.

4. **Build identity.** Players should feel that their character is distinctly theirs. Stats, equipment, and ability choices should create meaningfully different gameplay experiences, not just numerical differences.

5. **Death as teacher, not punisher.** Even in the most punishing games, death teaches. The corpse-run mechanic, the score reset, the loot loss — all serve to encode learning. The best death penalties create urgency without creating despair.

6. **Pacing oscillation.** Tension and release must alternate. A souls-like alternates dangerous sections with safe bonfires. A DMCDMC alternates intense combat verses with exploration and cutscenes. An ARPG alternates dense rifts with town management.

7. **Environmental storytelling.** The best action RPGs tell stories through their spaces, not just their dialogue. Dark Souls' world design, Diablo's corrupted landscapes, Hollow Knight's ruined kingdom — each environment communicates narrative through architecture, enemy placement, and atmospheric design.

### 12.3 Genre Hybridization Trends (2024-2026)

The boundaries between these subgenres are dissolving:

- **Nioh** combined souls-like combat with Diablo-style loot drops and rarity tiers.
- **God of War Ragnarok** layered souls-influenced weight onto character-action combo depth.
- **Stellar Blade** fused Sekiro's parry system with Bayonetta's dodge offset and Nier's aesthetic.
- **Another Crab's Treasure** introduced explicit accessibility options (assist mode, shell-based difficulty modulation) into the souls-like formula.
- **Elden Ring** absorbed open-world exploration mechanics that dilute the interconnected world design but dramatically expand build variety and player agency.
- **Path of Exile 2** is adding more action-focused combat (dodge rolls, active skills) to the traditionally stat-heavy ARPG formula.

The strongest emerging pattern: **mechanical literacy transfer.** Players trained on one subgenre bring expectations and skills to hybrid titles. A Sekiro player approaching Lies of P immediately understands perfect guard. A DMC player approaching God of War (2018) instinctively exploits dodge offset. Designers can leverage this cross-genre literacy to create deeper experiences without extensive tutorials.

**Sources:**
- [The Best Soulslike Games in 2026 — PCGamesN](https://www.pcgamesn.com/best-soulslike-games)
- [New Souls-Like Games 2025-2026 — AlikeStories](https://alikestories.com/new-souls-like-games-2025-2026/)
- [Soulslike — Wikipedia](https://en.wikipedia.org/wiki/Soulslike)
- [Guns vs. Swords: Borderlands vs. Diablo 3 Loot Design — Game Wisdom](https://game-wisdom.com/critical/borderlands-vs-diablo-3)
- [The Differences Between Random and Randomized Progression — Game Developer](https://www.gamedeveloper.com/design/the-differences-between-random-and-randomized-progression)

---

## Consolidated Source Index

### Game Developer / Industry Analysis
- [Anatomy of an Enemy Attack in Dark Souls 3 — Game Developer](https://www.gamedeveloper.com/game-platforms/anatomy-of-an-enemy-attack-in-dark-souls-3)
- [The Impact of Dark Souls on Boss Design — Game Developer](https://www.gamedeveloper.com/design/the-impact-of-dark-souls-on-boss-design)
- [Defining Loot Tables in ARPG Game Design — Game Developer](https://www.gamedeveloper.com/design/defining-loot-tables-in-arpg-game-design)
- [Five Tips for Making Better Loot Experiences — Game Developer](https://www.gamedeveloper.com/design/five-tips-for-making-better-loot-experiences-in-games)
- [The Differences Between Random and Randomized Progression — Game Developer](https://www.gamedeveloper.com/design/the-differences-between-random-and-randomized-progression)

### Design Analysis Blogs
- [Difficulty, Deception and Death — Gameopedia](https://gameopedia.com/blogs/difficulty-deception-and-death-the-design-of-a-souls-like)
- [The Impact of Dark Souls on Boss Design — Game Wisdom](https://game-wisdom.com/critical/impact-dark-souls-boss-design)
- [The Design Lessons Designers Fail to Learn from Dark Souls — Game Wisdom](https://game-wisdom.com/critical/designers-learn-dark-souls)
- [Loot Tables — Game Wisdom](https://game-wisdom.com/critical/loot-tables-game-design)
- [Dark Souls and Expert Boss Design — Epilogue Gaming](https://epiloguegaming.com/dark-souls-and-expert-boss-design/)
- [Flow State Through Difficult Combat — KokuTech](https://www.kokutech.com/blog/gamedev/design-patterns/flow-state/dark-souls)
- [Bayonetta's Witch Time vs. Derivatives — Parry Everything](https://parryeverything.com/2022/10/31/bayonettas-witch-time-is-better-than-most-of-its-derivatives/)

### Level Design
- [Undead Burg (Dark Souls 1) — The Level Design Book](https://book.leveldesignbook.com/studies/sp/undead-burg)

### Academic / Research
- [Death Mechanic of Dark Souls (2016 PDF) — Philipp Stenger](https://philippstenger.com/wp-content/uploads/2019/03/PhilippStenger_DeathMechanicDarkSouls_2016.pdf)
- [Defining the Souls Series: Feature Analysis — Oreate AI](https://www.oreateai.com/blog/defining-the-souls-series-an-analysis-of-soullike-game-features-from-demons-souls-to-hollow-knight/dbe18f1b2d98c2fd2c13a8be42f26f91)
- [Bonfire Checkpoint System Flowchart — ResearchGate](https://www.researchgate.net/figure/Flowchart-of-the-bonfire-checkpoint-system_fig3_359339844)

### Wiki / Community Reference
- [Rolling — Dark Souls Wiki (Fandom)](https://darksouls.fandom.com/wiki/Rolling)
- [Equipment Load — Dark Souls 3 Wiki (Fextralife)](https://darksouls3.wiki.fextralife.com/Equipment+Load)
- [Agility — Dark Souls 2 Wiki (Fextralife)](https://darksouls2.wiki.fextralife.com/Agility)
- [Combat Mechanics — Elden Ring Reforged Wiki](https://err.fandom.com/wiki/Combat_Mechanics)
- [Stylish Rank — Devil May Cry Wiki (Fandom)](https://devilmaycry.fandom.com/wiki/Stylish_Rank)
- [Dodge Offset — Bayonetta Wiki (Fandom)](https://bayonetta.fandom.com/wiki/Dodge_Offset)
- [Combo System (Bayonetta) — Bayonetta Wiki (Fandom)](https://bayonetta.fandom.com/wiki/Combo_System_(Bayonetta))
- [Combat — Lies of P Wiki (Fextralife)](https://liesofp.wiki.fextralife.com/Combat)
- [Weapons — Lies of P Wiki (Fextralife)](https://liesofp.wiki.fextralife.com/Weapons)
- [Salt and Sanctuary Wiki (Fextralife)](https://saltandsanctuary.wiki.fextralife.com/Salt+and+Sanctuary+Wiki)
- [PvE Builds — Dark Souls Wiki (Fextralife)](https://darksouls.wiki.fextralife.com/PvE+Builds)
- [Bosses — Elden Ring Wiki (Fextralife)](https://eldenring.wiki.fextralife.com/Bosses)
- [Atlas of Worlds — PoE Wiki](https://www.poewiki.net/wiki/Atlas_of_Worlds)
- [Greater Rifts — Diablo Wiki](https://www.diablowiki.net/Greater_Rifts)

### Developer Commentary / Interviews
- [From Software Explains Why No Difficulty Settings — Gamepur](https://www.gamepur.com/news/why-darks-souls-dont-have-difficulty-settings)
- [Hidetaka Miyazaki and Collaborative Game Design — Kevin Sun](http://www.kevinsun.com/2021/12/hidetaka-miyazaki-and-collaborative.html)
- [King's Field: How FromSoftware's First Game Started a Cycle — GamesRadar](https://www.gamesradar.com/kings-field-how-fromsoftwares-first-game-started-a-cycle-edge-magazine/)
- [Move Over, Dark Souls: King's Field — GameSpot](https://www.gamespot.com/articles/move-over-dark-souls-the-from-software-title-inspiring-a-new-wave-of-games-is-kings-field/1100-6507649/)
- [What Is a Souls-Like? Game Devs Explain — GamesRadar](https://www.gamesradar.com/what-is-a-souls-like-developers-explain/)

### Game-Specific Guides and Reviews
- [Greater Rift Mechanics — Maxroll.gg](https://maxroll.gg/d3/resources/greater-rift-explained)
- [Atlas of Worlds Explained — Maxroll.gg](https://maxroll.gg/poe/getting-started/atlas-explained)
- [Diablo 4 Loot System — PCGamesN](https://www.pcgamesn.com/diablo-4/loot-system)
- [Diablo 4 Endgame — GamesRadar](https://www.gamesradar.com/diablo-4-loot-and-endgame-explained-as-the-action-rpg-nears-a-significant-milestone/)
- [Elden Ring I-Frame Guide — Screen Rant](https://screenrant.com/elden-ring-invincibility-iframe-guide/)
- [Elden Ring Dodge Rolls Explained — Twinfinite](https://twinfinite.net/guides/elden-ring-dodge-rolls-equip-load-explained/)
- [Hollow Knight — Wikipedia](https://en.wikipedia.org/wiki/Hollow_Knight)
- [Salt and Sanctuary — Wikipedia](https://en.wikipedia.org/wiki/Salt_and_Sanctuary)
- [Lies of P Weapon Assembly — Game Rant](https://gamerant.com/lies-of-p-weapon-assemble-feature-future-soulslike-games/)
- [Salt and Sanctuary Review — Game Informer](https://gameinformer.com/games/salt_and_sanctuary/b/playstation4/archive/2016/03/30/finding-the-soul-of-2d-action.aspx)

### Medium / Long-Form Analysis
- [World Design Lessons from FromSoftware — Medium (James Roha)](https://medium.com/@Jamesroha/world-design-lessons-from-fromsoftware-78cadc8982df)
- [Designed Difficulty: Analyzing Challenge in Dark Souls — Medium](https://medium.com/@jackworiain/designed-difficulty-analyzing-challenge-in-dark-souls-b699e8ce273f)
- [Dark Souls: An Engine of Punishment — Medium (Power Level)](https://medium.com/power-level/dark-souls-an-engine-of-punishment-13f1d4597806)
- [Difficulty Options and the Polemic — Medium (Critical Inputs)](https://medium.com/@criticalinputs3/difficulty-options-notes-about-the-polemic-regarding-dark-souls-and-hard-games-5b649780b1ec)
- [The First Sin: King's Field — Medium](https://theomeny.medium.com/the-first-sin-c8be873b0432)

### Genre Overview
- [Soulslike — Wikipedia](https://en.wikipedia.org/wiki/Soulslike)
- [Soulslike Video Games — Codex Gamicus](https://gamicus.fandom.com/wiki/Soulslike_video_games)
- [The Best Soulslike Games in 2026 — PCGamesN](https://www.pcgamesn.com/best-soulslike-games)
- [Color-Coded Item Tiers — TV Tropes](https://tvtropes.org/pmwiki/pmwiki.php/Main/ColorCodedItemTiers)
