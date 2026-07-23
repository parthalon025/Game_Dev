# RPG Game Systems Design — Deep Research

**Date:** 2026-03-21
**Domain:** Game Design / RPG Systems
**Scope:** Character stats, combat, classes, skill trees, loot, crafting, quests, dialogue, party management, leveling, enemy scaling, dungeon design, inventory, status effects, boss design, New Game+
**Confidence:** High (synthesized from 30+ sources including academic papers, GDC-adjacent articles, and developer analyses)

---

## Table of Contents

1. [Character Stat Systems](#1-character-stat-systems)
2. [Combat Systems](#2-combat-systems)
3. [Class and Job Systems](#3-class-and-job-systems)
4. [Skill Trees](#4-skill-trees)
5. [Equipment and Loot Systems](#5-equipment-and-loot-systems)
6. [Crafting Systems](#6-crafting-systems)
7. [Quest Design](#7-quest-design)
8. [Dialogue and Reputation Systems](#8-dialogue-and-reputation-systems)
9. [Party Management](#9-party-management)
10. [Leveling Curves and XP Formulas](#10-leveling-curves-and-xp-formulas)
11. [Enemy Scaling Approaches](#11-enemy-scaling-approaches)
12. [Dungeon Design](#12-dungeon-design)
13. [Inventory Management](#13-inventory-management)
14. [Status Effects and Buffs](#14-status-effects-and-buffs)
15. [Boss Design Patterns](#15-boss-design-patterns)
16. [New Game+ Implementation](#16-new-game-implementation)

---

## 1. Character Stat Systems

### 1.1 Primary vs. Derived Stats

RPG stat systems separate into two tiers: **primary (base) stats** that players invest in directly, and **derived (secondary) stats** calculated from primaries through game formulas.

**Primary Stats** define a character's innate capabilities. The most common model is D&D's six ability scores — Strength, Dexterity, Constitution, Intelligence, Wisdom, Charisma — but many variations exist.

**Derived Stats** are computed from primaries. Example: `total_attack_power = character.strength + weapon.power`. Common derived stats include HP, MP, critical hit chance, evasion, and damage reduction.

### 1.2 Common Attribute Sets Across Games

| Game/System | Attributes | Count |
|---|---|---|
| D&D (1974-present) | STR, DEX, CON, INT, WIS, CHA | 6 |
| Fallout (SPECIAL) | Strength, Perception, Endurance, Charisma, Intelligence, Agility, Luck | 7 |
| Elder Scrolls (Morrowind) | STR, INT, WIL, AGI, SPD, END, PER, LCK | 8 |
| Elden Ring | Vigor, Mind, Endurance, Strength, Dexterity, Intelligence, Faith, Arcane | 8 |
| Cyberpunk 2077 | Body, Reflexes, Technical Ability, Intelligence, Cool | 5 |
| Vampire: The Masquerade | Physical/Social/Mental x Power/Finesse/Resistance (3x3 grid) | 9 |
| Dark Souls | Vitality, Attunement, Endurance, Strength, Dexterity, Resistance, Intelligence, Faith | 8 |

### 1.3 Design Principles for Stats

Three criteria for including a stat (from howtomakeanrpg.com):

1. **Simulation requirement** — necessary for game mechanics to function
2. **Thematic fit** — complements the game's narrative world
3. **Differentiation** — distinguishes between entities meaningfully

**Practical guidelines:**
- Keep base stats under 10; weapon/armor stats under 5
- Hidden stats are acceptable when player choice is not involved
- Apply additive bonuses first, then multiplicative modifiers (consistent stacking order prevents exploits)
- Gameplay balance matters more than realism

### 1.4 D&D-Derived Systems

The D&D model uses ability scores (3-18 range, rolled on 3d6) with derived modifiers ((score - 10) / 2). This pattern influences virtually all CRPGs. Key design: every stat should matter for every class to some degree, avoiding "dump stats" that players always minimize.

### 1.5 Classless / Skill-Based Systems

Skill-based systems (Elder Scrolls, GURPS, Call of Cthulhu) let players build characters "piecemeal" rather than selecting designer-created templates.

**Advantages:**
- Closer match to character concepts than class templates
- Progressive development through usage (use a sword, get better at swords)
- Mid-campaign adaptation without restart

**Disadvantages:**
- Balance complexity — skill combinations create unpredictable interactions
- Paradox of choice — new players face overwhelming options with no framework
- Jack-of-all-trades convergence — all characters trend toward the same survival-critical skill set
- Abandoned niche skills — high-risk, low-reward skills (e.g., pickpocketing) become ignored, creating a vicious cycle where designers stop developing interesting applications

**Mitigation:** Provide "profession packages" (like Cyberpunk or Morrowind) where starting skills are pre-allocated but not restricted, effectively creating soft classes without hard limits.

### 1.6 Bound vs. Orthogonal Skill Systems

- **Bound skills** (D&D, GURPS): Each skill is tied to a specific attribute. Stealth always uses DEX. Simpler math during play.
- **Orthogonal skills** (Vampire: The Masquerade): Skills are independent of attributes; the player or GM chooses which attribute applies per resolution. Stealth might use DEX for physical hiding or CHA for social blending. More flexible, more complex per roll.

---

## 2. Combat Systems

### 2.1 Turn-Based Combat

The classic model where player and enemy alternate actions in discrete rounds. Each combatant takes a full turn before the next acts.

**Strengths:** Full strategic control, accessibility, no twitch skill required, allows complex tactical decisions.
**Weaknesses:** Can feel static, pacing issues, limited tension.

**Notable implementations:**
- Dragon Quest — pure turn-based with party commands issued at round start
- Pokémon — speed stat determines who acts first within a round
- Persona 5 — "One More" system rewards exploiting weaknesses with extra turns

### 2.2 Active Time Battle (ATB)

Invented by Hiroyuki Ito for Final Fantasy IV (1991). Each character has an internal timer that fills at a rate determined by their Speed stat. When full, the character can act. Enemies act on their own timers simultaneously.

**Design inspiration:** Ito watched Formula One cars depart the starting grid and drift apart due to different accelerations — he wanted that same asynchronous feel in combat.

**Variations:**
- **Wait mode** — timers pause while player navigates menus (accessibility)
- **Active mode** — timers continue during menu navigation (tension)
- **Conditional Turn-Based (CTB)** — FFX eliminated ATB gauges entirely, showing a visible turn order that players can manipulate with speed buffs/debuffs

### 2.3 Real-Time with Pause (RTwP)

Players issue commands while the game is paused, then unpause to watch execution. Originated in Baldur's Gate (1998) using D&D rules.

**Key implementations:**
- **Baldur's Gate / Icewind Dale** — auto-pause on configurable triggers (enemy sighted, spell cast, round end)
- **Dragon Age: Origins** — tactical view + programmable AI behaviors ("Tactics" slots)
- **Final Fantasy XII Gambits** — fully programmable companion AI: "If ally HP < 50% → cast Cure; If enemy weakness = Fire → cast Fira"
- **Pillars of Eternity** — refined BG model with per-character AI scripting

### 2.4 Action RPG Combat

Real-time combat where player skill (timing, positioning, aiming) directly determines outcomes. Stats still matter but execution is paramount.

**Sub-categories:**
- **Hack-and-slash** (Diablo, Path of Exile) — click-to-attack, ability cooldowns, massive enemy counts
- **Character action** (Dark Souls, Elden Ring) — stamina management, dodge i-frames, attack commitment
- **Hybrid ATB-Action** (FF7 Remake) — real-time combat fills an ATB gauge; spending ATB lets you pause and select special abilities, spells, or items

### 2.5 Tactical / Grid-Based Combat

Combat on a grid or hex map with movement ranges, positioning, and terrain effects.

**Key examples:**
- Fire Emblem — weapon triangle, permadeath, support relationships
- Final Fantasy Tactics — height advantage, job system integration
- XCOM — cover system, action points, fog of war
- Divinity: Original Sin 2 — elemental surface interactions (oil + fire = explosion)

---

## 3. Class and Job Systems

### 3.1 Fixed Class Systems

Players choose a class at character creation that permanently defines their abilities.

**D&D model (1974):** Fighter, Cleric, Magic-User, Thief — each with exclusive abilities. This template propagated to nearly all subsequent RPGs.

**Design considerations:**
- Inter-class equilibrium — no class should be strictly superior
- Game challenge calibration — encounters must remain challenging without punishing unconventional party compositions
- "If the player has to handicap themselves to make your game challenging, that is bad design" (Gamedeveloper.com)

### 3.2 Job-Swapping Systems

Players can change classes during gameplay, often retaining abilities from previously mastered jobs.

**Final Fantasy III/V/Tactics Job System:**
- Characters can switch jobs freely at save points
- Abilities learned in one job can be equipped while in another
- Encourages mastering multiple jobs to build hybrid characters
- FF Tactics added job prerequisites (e.g., level 4 Knight + level 2 Archer unlocks Dragoon)

**Dragon Quest III Vocations:**
- 7-9 base vocations (Warrior, Martial Artist, Mage, Priest, Merchant, Gadabout, Thief, etc.)
- Prestige class "Sage" unlocked by mastering prerequisites
- Mastered vocation abilities transfer to new vocations — enables "broken builds"

### 3.3 Prestige / Advanced Classes

Unlocked after meeting requirements in base classes, offering specialized or hybrid power.

**Examples:**
- D&D 3.x Prestige Classes — require specific feat/skill/level prerequisites
- Dragon's Dogma — 3 base vocations → 3 advanced (Warrior, Sorcerer, Ranger) → 3 hybrid (Mystic Knight, Magick Archer, Assassin)
- Fire Emblem — class promotion at level 10+20 with branching paths

### 3.4 Ascendancy / Sub-class Systems

**Path of Exile:** 7 base classes → 19 Ascendancy sub-classes (unlocked through Labyrinth completion). Each Ascendancy provides a unique passive tree with build-defining nodes. Combined with the massive shared passive tree, this creates enormous build diversity within a class framework.

### 3.5 Multiclass Systems

**D&D 5e Multiclassing:** Characters can take levels in multiple classes simultaneously, gaining features from each. Creates power combinations (e.g., Fighter/Warlock) but can produce suboptimal builds if poorly planned.

**Taxonomy of class flexibility** (from Gamedeveloper.com):
1. **Rigid** — one class, no changes (classic JRPGs)
2. **Switchable** — change class but only use one at a time (FFV)
3. **Layered** — primary + secondary class (Etrian Odyssey sub-class system)
4. **Freeform** — no classes, pure skill selection (Elder Scrolls, Path of Exile)

---

## 4. Skill Trees

### 4.1 Linear Skill Trees

Sequential unlocks along a single path. Each node requires the previous one.

**Strengths:** Clear progression, easy to balance, good for narrative-heavy games where designer controls pacing.
**Weaknesses:** Limited player agency, no build diversity.
**Example:** Call of Duty prestige perks, many mobile RPGs.

### 4.2 Branching Skill Trees

A root splits into multiple paths; players choose which branches to invest in.

**Strengths:** Meaningful choices, replayability, build identity.
**Weaknesses:** Risk of "trap" branches, potential for one dominant path.
**Examples:**
- Diablo II skill trees — three branches per class (e.g., Sorceress: Fire, Cold, Lightning)
- Borderlands — three trees per character with capstone abilities
- World of Warcraft talent trees (pre-Mists of Pandaria) — point allocation across three specialization trees

### 4.3 Constellation / Web Skill Trees

A massive interconnected graph where all classes share a single tree, starting from different positions.

**Path of Exile Passive Skill Tree:**
- 1,500+ nodes in a single interconnected web
- All 7 classes start at different positions on the same tree
- Node types: small passives (minor stat boosts), Notable passives (significant bonuses at cluster endpoints), Keystones (major game-changing effects with trade-offs, e.g., "Cannot deal critical strikes, but all damage is lucky")
- Cluster shapes visually correspond to weapon/build archetypes (sword clusters, bow clusters)
- PoE2 refined with more linear early paths that branch into the wider web, improving new player accessibility

**Final Fantasy X Sphere Grid:**
- Characters move along a shared board, activating stat nodes and ability nodes
- Each character starts in a different region but can eventually access others
- Standard vs. Expert grid options control how soon cross-character pathing opens

### 4.4 Skill Tree Design Principles

- **Every node should feel meaningful** — avoid filler "+2% damage" nodes without interesting breakpoints
- **Provide visible goals** — players should see exciting distant nodes worth planning toward
- **Allow respec** — permanent choices create anxiety; respec systems (even with cost) reduce regret
- **Balance breadth vs. depth** — too many shallow options feel like noise; too few deep ones feel like rails
- **Synergy rewards** — investing in related nodes should feel more powerful than spreading evenly

---

## 5. Equipment and Loot Systems

### 5.1 Rarity Tiers

The color-coded rarity system was popularized by Diablo (1996) and refined by Diablo II (2000), inspired by the roguelike Angband. David Brevik's innovation became an industry standard.

**Standard rarity progression:**
| Tier | Color (Diablo convention) | Drop Rate | Power Level |
|---|---|---|---|
| Common/Normal | White | ~40-50% | Baseline |
| Magic | Blue | ~25-30% | 1-2 affixes |
| Rare | Yellow | ~10-15% | 3-6 affixes |
| Set | Green | ~3-5% | Bonuses when worn together |
| Unique/Legendary | Gold/Orange | ~1-3% | Fixed special properties |
| Mythic/Ancient | Red/Prism | <1% | Enhanced legendary variants |

### 5.2 Loot Table Architecture

Two fundamental approaches:

**Set Loot Design (Dark Souls model):**
- Every item is hand-designed and placed
- Each enemy has a small, fixed loot table (1-3 possible drops)
- Predictable, designer-controlled progression
- Items have narrative weight and discoverable locations

**Procedural Loot Generation (Diablo model):**
Five sequential calculations per drop:
1. **Does anything drop?** (base drop rate, modified by magic find)
2. **What rarity?** (weighted random roll)
3. **What base item type?** (weapon, armor, accessory — weighted by enemy type and level)
4. **What affixes?** (prefixes and suffixes from an affix table, filtered by item level)
5. **What numerical values?** (random roll within affix range)

### 5.3 Affix Systems

Affixes (prefixes and suffixes) are modifiers attached to items. Originating in Diablo II:

- **Prefix examples:** "Burning" (+fire damage), "Sturdy" (+defense)
- **Suffix examples:** "of the Whale" (+HP), "of Speed" (+attack speed)
- Magic items get 1-2 affixes; Rare items get 3-6
- Higher-tier affixes only appear on items above a certain item level (ilvl)
- Legendary/Unique items have fixed "legendary affixes" that define builds

### 5.4 Smart Loot

Diablo III introduced "smart loot" — the system checks the player's class and weights attribute rolls and item types accordingly. A Barbarian is more likely to find Strength-based weapons than Intelligence-based ones. This reduces frustration but can reduce trading incentive in multiplayer.

### 5.5 Loot Economy Design Principles

- **Controlled randomization** — players should not predict specific drops but should anticipate when drops occur
- **Frequency vs. quality trade-off** — frequent weak drops maintain engagement; rare powerful drops create memorable moments
- **Power curve alignment** — loot quality must track with content difficulty progression
- **Vendor/disenchant sinks** — unwanted loot needs a purpose (gold, crafting materials) to prevent inventory overload

---

## 6. Crafting Systems

### 6.1 Five Crafting Archetypes

(From Envato Tuts+ / Gamedeveloper.com taxonomy)

**Type 1: "Money by Another Name"**
Fixed material-to-item exchanges through a workbench. Functionally a shop with material currency instead of gold.
- Examples: Skyrim (Blacksmithing), XCOM, Terraria
- Strength: Immediately familiar, simple implementation
- Weakness: Limited immersion, tedious if ingredient chains grow

**Type 2: "Find the Recipe"**
Crafting requires discovering blueprints/schematics that unlock specific items. Once found, exchange is fixed.
- Examples: Dragon Age: Inquisition, Diablo III, Fallout 3/NV, The Witcher 2, World of Warcraft
- Strength: Adds exploration incentive, natural gating mechanism
- Weakness: Risk of over-reliance on recipe hunting as content padding

**Type 3: "Guess and See What Sticks"**
Players discover recipes through combinatorial trial-and-error experimentation.
- Examples: Minecraft, Skyrim (Alchemy), Kingdoms of Amalur (Alchemy)
- Strength: Genuine discovery atmosphere, approximates scientific inquiry
- Weakness: Harsh failure penalties discourage experimentation; players consult wikis

**Type 4: "Made-to-Order Customization"**
Modular choices — select materials, design elements, or add-ons with known distinct outcomes.
- Examples: Dead Space 3, Skyrim (Enchanting), Monster Hunter, Dragon Age: Inquisition (rune slots)
- Strength: Player agency, strategic depth with distinct trade-offs
- Weakness: Tends toward single "optimal" build unless trade-offs are genuine

**Type 5: "Anything is Possible"**
True dynamic crafting with multiple input variables producing wide outcome arrays. Thousands of permutations.
- Examples: Vagrant Story, Atelier series, Legend of Mana, Morrowind (Spellcrafting)
- Strength: Extremely rewarding depth, resists optimization, high replayability
- Weakness: Extremely difficult to balance, risk of game-breaking combinations

### 6.2 Crafting Category Archetypes

Most RPGs organize crafting into these disciplines:
- **Alchemy/Potion-making** — consumable buffs, healing, status cures
- **Blacksmithing/Weaponsmithing** — weapons and heavy armor
- **Leatherworking/Tailoring** — light and medium armor
- **Enchanting** — adding magical properties to existing gear
- **Cooking** — food-based temporary buffs (increasingly popular since BotW)
- **Inscription/Rune-carving** — spell scrolls, enchantment materials

### 6.3 Notable Implementation Lessons

**From Gamedeveloper.com's 7 Crafting Systems to Study:**

| Game | Lesson |
|---|---|
| Fire Emblem: Path of Radiance | Crafting reinforces core identity (character bonds + permadeath stakes) |
| Resident Evil 4 / The Last of Us | Resource distribution directly impacts emotional pacing |
| World of Warcraft | Specialization creates player interdependence in multiplayer |
| The Witcher | Crafting rituals reinforce unique setting logic and immersion |
| EVE Online | Expensive crafting goals organize entire player communities |
| Pokémon | Players don't need to recognize crafting mechanics — fiction can mask systemic depth |

### 6.4 Core Design Principle

"Crafting systems are a structural mechanic, and so they function best when used to support a game's primary design goals." Match system complexity to crafting's role — supplemental mechanics need simplicity (Type 1-2); core mechanics justify depth (Type 4-5).

---

## 7. Quest Design

### 7.1 Quest Type Taxonomy

**Main Quests (Critical Path):**
- Drive the core narrative forward
- Typically linear or lightly branching
- Gate progression through story beats
- Must balance player freedom with narrative coherence

**Side Quests:**
- Optional content that enriches the world
- Range from simple fetch quests to complex multi-part narratives
- Best side quests connect thematically to the main story
- Risk: quantity over quality creates "checklist fatigue"

**Faction Quests:**
- Self-contained quest chains tied to in-world organizations
- Often provide exclusive rewards (gear, abilities, companions)
- Can conflict with other faction lines (Fallout: New Vegas model)

**Radiant/Procedural Quests:**
- Generated dynamically from templates with variable targets, locations, and rewards
- Skyrim's Radiant quest system popularized the approach
- Strength: infinite content, fills world gaps
- Weakness: repetitive, lacks narrative depth, can feel soulless

**Emergent Quests:**
- Not scripted — arise from robust game systems interacting
- Dwarf Fortress, RimWorld, Mount & Blade
- Player-driven narrative through systemic complexity

### 7.2 Quest Structure Patterns

(From Doran & Parberry, "Towards Procedural Quest Generation")

**Atomic quest actions (building blocks):**
- Go to location
- Kill enemy/enemies
- Gather item(s)
- Deliver item to NPC
- Escort NPC
- Use item at location
- Interact with object
- Report back to quest giver

**Complex quests** chain these atoms with branching conditions. A rescue quest: Go to dungeon → Kill guards → Free prisoner → Escort to safety → Report.

### 7.3 Branching Quest Design

Procedural quest generation combining automated planning with genetic algorithms can produce coherent quests with branching storylines nearly at par with professional game designers (per academic research from ScienceDirect).

**Design patterns from Springer research:**
- Quest and level design are intricately interwoven — quests dictate level contents, levels invite certain quest types
- Modular quest structures allow reuse and recombination
- Key tension: authorial control vs. player agency

### 7.4 Quest Design Best Practices

- Every quest should teach, reward, or reveal something — never just occupy time
- Branching quests should have consequences visible later (even if cosmetic)
- Mix quest types within a region to prevent monotony
- Use quest markers judiciously — over-marking removes exploration; under-marking creates frustration
- The best side quests subvert expectations of their initial framing

---

## 8. Dialogue and Reputation Systems

### 8.1 Dialogue System Types

**Dialogue Trees (Branching):**
- Most common RPG dialogue structure
- Each node = a line of dialogue; each branch = a player choice
- Scales exponentially: n choices per node across d depth = n^d total paths
- Tools: Twine, Inkle, Articy, Yarn Spinner

**Hub-and-Spoke:**
- Player returns to a central "hub" of options after each exchange
- BioWare's primary model (KOTOR, Mass Effect, Dragon Age)
- Prevents exponential branching by collapsing paths back to hub
- Dialogue wheel variant: options arranged radially with tone indicators

**Parser-Based:**
- Player types free-text responses interpreted by the game
- Classic text adventures (Zork), modern AI-driven experiments
- Highest freedom, hardest to design robust responses

**Dynamic / Real-Time:**
- Dialogue plays out in real-time without pausing gameplay
- Oxenfree — casual, overlapping character conversations
- Requires concise options due to limited reading time

### 8.2 Reputation and Faction Systems

**Faction Standing (Fallout: New Vegas model):**
- Separate reputation tracks per faction (Liked, Accepted, Idolized vs. Shunned, Vilified)
- Actions affect standing with multiple factions simultaneously
- Standing gates dialogue options, quest availability, and vendor access
- Player choices create genuine trade-offs — helping one faction may antagonize another

**Disposition Systems (Elder Scrolls model):**
- Per-NPC attitude score modified by player actions, gifts, persuasion
- Oblivion's "persuasion wheel" mini-game
- Skyrim simplified to a binary friendly/hostile threshold

**Mood Points / Affinity (JRPG/Dating Sim model):**
- Dialogue choices award hidden relationship points with party members
- Accumulated points unlock personal quests, romantic options, or combat bonuses
- Persona's Social Link system — spending time with characters levels up bonds that strengthen Persona fusion

### 8.3 Dialogue Design Principles

- Dialogue should be "tailored to characters' personalities" and used "to convey important plot points and character motivations throughout gameplay"
- Emotion-based responses that change based on previous choices add depth
- Timed dialogue responses create tension but limit accessibility
- The fundamental scaling problem: branching narratives scale exponentially while linear code scales linearly — use hub-and-spoke or flag-based systems to manage complexity

---

## 9. Party Management

### 9.1 Party Control Models

**Full Direct Control:**
- Player issues commands to every party member each turn/round
- Final Fantasy (classic), Dragon Quest, Baldur's Gate
- Maximum tactical depth, can be slow with large parties

**Leader Control + AI Companions:**
- Player controls one character; AI manages others
- Dragon's Dogma (1 player + 3 AI "Pawns"), Mass Effect, Star Ocean
- Trade-off between streamlined action and tactical precision

**Programmable AI:**
- Player defines behavior rules; AI executes automatically
- Final Fantasy XII "Gambits" — conditional logic chains (If/Then priority lists)
- Dragon Age: Origins "Tactics" — layered condition/action slots
- Peak of the hybrid approach: real-time feel with strategic depth

**No Direct Control:**
- Player influences but cannot command party members
- The Last Remnant — issue broad orders to squads
- Emphasizes leadership/strategy over micromanagement

### 9.2 Party Composition and Roles

**The "Holy Trinity" (Tank / Healer / DPS):**
- Originated in MUD games, codified by EverQuest and WoW
- Tank absorbs damage via high HP/armor and threat generation
- Healer restores HP and removes debuffs
- DPS (Damage Per Second) eliminates enemies efficiently

**Extended Roles:**
| Role | Function | Example Class |
|---|---|---|
| Tank | Absorb damage, control threat | Knight, Paladin |
| Healer | Restore HP, cure status | Cleric, White Mage |
| DPS (Melee) | Close-range damage | Warrior, Monk, Rogue |
| DPS (Ranged) | Distance damage | Archer, Black Mage |
| Support/Buffer | Enhance ally stats | Bard, Dancer |
| Crowd Control | Disable/limit enemies | Mesmer, Time Mage |
| Debuffer | Weaken enemy stats | Witch, Dark Knight |

**Synergy mechanics:**
- Chrono Trigger "Dual Techs" and "Triple Techs" — specific character combinations unlock unique abilities
- Persona — party member Personas complement the protagonist's equipped Persona
- Fire Emblem "Support" system — adjacent allies boost each other's accuracy, evasion, and critical rate

### 9.3 Party Size Considerations

| Size | Trade-off | Examples |
|---|---|---|
| 1 (Solo) | Full focus, no management overhead, deep build customization | Elder Scrolls, Dark Souls |
| 2-3 | Manageable tactics, clear role definition | Chrono Trigger (3), Mass Effect (3) |
| 4 | Sweet spot for Holy Trinity + flex slot | Final Fantasy (4), Dragon Age (4) |
| 5-6 | Rich tactics, slower combat, UI density | Baldur's Gate (6), Persona 5 (4 active + reserves) |
| 6+ | Full tactical complexity, overwhelming for casual players | Icewind Dale (6), Pillars of Eternity (6) |

### 9.4 Reserve / Swap Systems

Many games allow larger rosters with active/reserve slots:
- Final Fantasy X — instant mid-combat party swap (3 active from 7 total)
- Persona 5 — 4 active from ~9 total, swap on protagonist's turn
- Pokémon — 6 active from unlimited stored, swap costs a turn
- XCOM — squad size upgrades as a progression reward

---

## 10. Leveling Curves and XP Formulas

### 10.1 Experience Curve Types

| Curve Type | Function | Behavior | Best For |
|---|---|---|---|
| Linear | `XP = a * level` | Equal increments per level | Short games, arcade RPGs |
| Quadratic | `XP = a * level^2` | Moderate acceleration | Most JRPGs |
| Exponential | `XP = a * b^level` | Steep late-game slowdown | MMOs, grind-heavy games |
| Logarithmic | `XP = a * log(level)` | Decreasing requirements | Casual/mobile RPGs |
| S-curve (Sigmoid) | `XP = a / (1 + e^(-k*(level-m)))` | Slow → fast → slow | Narrative RPGs with level caps |
| Oscillating | `XP = a * sin(level) + b*level` | Cyclical difficulty waves | Experimental designs |

### 10.2 Real-Game XP Formulas

**D&D (Original):**
```
XP(L) = 500 * L^2 - 500 * L
```
Level 2 = 500 XP, Level 10 = 45,000 XP, Level 20 = 190,000 XP

**Pokémon (Generation I, "Medium Fast" group):**
```
XP(L) = (4 * L^3) / 5
```
Level 10 = 800 XP, Level 50 = 100,000 XP, Level 100 = 800,000 XP

**Disgaea (Levels 1-99):**
```
XP(L) = 0.04 * L^3 + 0.8 * L^2 + 2 * L
```
Gentle polynomial — Disgaea's level cap of 9999 requires a different formula for higher tiers.

**RuneScape:**
```
XP(L) = floor( sum(n=1 to L-1)[ floor(n + 300 * 2^(n/7)) ] / 4 )
```
Hybrid exponential — creates famous "99" grind where final levels require as much XP as all previous levels combined.

**World of Warcraft (Legacy):**
```
delta_XP(L) = ((8 * L) + Diff(L)) * MXP(L) * RF(L)
```
Where Diff = difficulty scaling, MXP = monster XP, RF = generic scaling factor. Piecewise adjustments per expansion.

**Diablo 3:**
Six distinct piecewise quadratic formulas across level ranges 1-60, with coefficients specifically tuned per range for gameplay pacing.

### 10.3 Stat Growth Per Level

**Dice-based growth (JRPG tradition):**
- Fast growth: 3d2 per level (range: 3-6, average: 4.5)
- Medium growth: 1d3 per level (range: 1-3, average: 2)
- Slow growth: 1d2 per level (range: 1-2, average: 1.5)

Different classes receive different growth distributions. A mage might have fast INT growth but slow STR growth.

**Percentage-based growth (Fire Emblem):**
- Each stat has a growth rate percentage (e.g., STR: 45%, SPD: 60%)
- On level up, each stat independently rolls against its growth rate
- Creates natural variance — two instances of the same character develop differently
- Strategic tension: high-growth-rate characters are valuable but random

### 10.4 Shining Force II Model

Fixed 100 XP per level, but XP gains scale inversely with level difference. Fighting an enemy at your level gives ~48 XP; fighting one 3 levels below gives ~12 XP. This naturally prevents over-leveling without artificial caps.

### 10.5 Design Principles

- "The value in gaining a level is related to how difficult it is to achieve"
- Model XP as a function of time to estimate how long each level takes to reach
- Invert the curve to understand progression velocity from the player's perspective
- The "feel" matters more than the math — playtest extensively and adjust coefficients
- Consider diminishing XP from repeated content to push exploration

---

## 11. Enemy Scaling Approaches

### 11.1 Fixed Zone Levels

Each area has a predetermined level range. Enemies never change.

**Strengths:** Clear world progression, exploration rewards, tangible power growth.
**Weaknesses:** Over-leveling trivializes earlier areas, under-leveled players hit walls.
**Examples:** Classic Final Fantasy, Dragon Quest, most JRPGs, early Fallout.

### 11.2 Full Level Scaling

All enemies scale to match the player's current level.

**Three sub-methods:**
1. **Stat scaling** — same enemies, increased HP/damage/defense
2. **Population scaling** — more enemies appear at higher levels
3. **Replacement scaling** — weaker enemies replaced by stronger types (wolves become bears)

Most games combine methods. Oblivion infamously used full stat scaling, where bandits eventually wore Daedric armor.

**Strengths:** All content remains relevant, no trivial encounters.
**Weaknesses:** Undermines progression — players feel no power growth. "The hamster wheel problem."

### 11.3 Bounded / Clamped Scaling

Enemies scale within a defined range. An area might scale from level 5-15; a level 30 character still overpowers it, but a level 8 character faces a reasonable challenge.

**Examples:**
- The Witcher 3 (with optional upscaling)
- Assassin's Creed Odyssey
- Diablo III Adventure Mode

### 11.4 Downscaling (Guild Wars 2 model)

Only scales the *player* down, never enemies up. Each zone has a fixed level range. If you're level 80 entering a level 10-15 zone, you're downscaled to ~level 17 — still stronger than the content, but not trivially so.

**Strengths:**
- All zones remain worth revisiting
- Progression still feels meaningful (you CAN handle zones you couldn't before)
- Prevents immersion-breaking one-shot kills in old areas
- Eliminates "outgrown content" waste

**Weaknesses:** Some players dislike feeling "weaker" in old areas.

### 11.5 Snapshot Scaling (Fallout 3 model)

Enemy levels are determined when the player first enters an area and never adjusted again. Early areas stay easy; late-discovered areas stay hard.

**Strength:** Unique playthrough experience based on exploration order.
**Weakness:** Can lock players out of content if they discover high-level areas too early.

### 11.6 Design Recommendations

- Pure level scaling is widely regarded as the weakest approach — it undermines the core RPG power fantasy
- Bounded scaling or downscaling preserve both challenge and progression
- If using scaling, scale enemy abilities/tactics, not just stat inflation — a smarter enemy is more interesting than a spongier one
- Consider enemy XP scaling inversely with level difference (Shining Force II model) as an alternative to enemy stat scaling

---

## 12. Dungeon Design

### 12.1 Definition and Components

A dungeon is a labyrinthine environment where adventurers enter at one point, collect treasures, evade or slay monsters, rescue people, fall into traps, and ultimately exit at another point. Structurally, dungeons consist of interconnected rooms joined by hallways.

### 12.2 Handcrafted Dungeon Design

**Principles:**
- Every room placement has "Designer Intent" — a reason tied to theme, story, or mechanical purpose
- Pacing alternates between combat, exploration, puzzles, and rest
- Landmarks prevent disorientation (distinctive rooms, visual motifs)
- Non-linear paths with shortcuts reward exploration and backtracking
- Hidden rooms and optional challenges add depth

**Classic dungeon archetypes:**
| Type | Structure | Example |
|---|---|---|
| Linear | Single path, room-to-room | Many JRPG dungeons |
| Hub-and-spoke | Central room with branching wings | Zelda temples |
| Loop | Paths that circle back, unlocking shortcuts | Dark Souls |
| Maze | Intentionally disorienting with dead ends | Wizardry, Etrian Odyssey |
| Vertical | Multiple floors connected by stairs/elevators | Persona, Shin Megami Tensei |

### 12.3 Procedural Dungeon Generation

**Common algorithms:**
- **Binary Space Partitioning (BSP)** — recursively divides available space into rectangular rooms, then connects them with corridors. Produces clean, structured layouts.
- **Agent-based / Drunkard's Walk** — a virtual agent "digs" paths through solid mass, creating organic cave-like structures.
- **Cellular Automata** — start with random noise, apply neighbor rules to smooth into natural cave formations. Fast but hard to guarantee connectivity.
- **Generative Grammars** — define room types and connection rules in a grammar; generator produces valid layouts. Best at capturing higher-level design aspects.
- **Wave Function Collapse** — constrain tile placement based on adjacency rules, producing varied but coherent layouts.

### 12.4 Hybrid Approach (Recommended)

The strongest approach combines both methods:
1. Pre-design "set-piece" rooms that reinforce theme and aesthetic (boss arenas, treasure vaults, story beats)
2. Use procedural generation for the connecting passages and filler rooms
3. Apply constraint rules ensuring set-pieces appear in appropriate positions
4. Post-process for quality: verify connectivity, place encounters using difficulty curves, add environmental storytelling

### 12.5 Encounter Design Within Dungeons

- **Pacing curve** — tension should build toward the boss, with valleys (safe rooms, treasure) to prevent fatigue
- **Resource management** — limited healing/MP creates tension; too much → trivial, too little → frustrating
- **Environmental puzzles** — break up combat monotony (switch puzzles, block pushing, platforming)
- **Point of no return** — clearly signal when backtracking becomes impossible
- **Secrets proportional to thoroughness** — reward players who explore every corner

---

## 13. Inventory Management

### 13.1 Inventory System Types

**Unlimited / Hyperspace Arsenal:**
- No carry limits; collect everything
- Simplest for the player, least realistic
- Examples: Many JRPGs, early Zelda

**Weight-Based:**
- Each item has a numerical weight value; total weight limited by character stats (usually Strength)
- Popular in Western RPGs since Fallout 3, Oblivion, Skyrim
- Strength: realistic, creates meaningful choices about what to carry
- Weakness: constant inventory management, frequent "you are over-encumbered" moments

**Grid-Based (Tetris Inventory):**
- Items represented as shaped icons on a 2D grid
- Small items take 1 slot; large items span multiple slots (a 2-handed sword might be 1x4)
- Inventory management becomes a spatial puzzle
- Examples: Diablo II, Resident Evil 4, Escape from Tarkov
- Strength: visual, tactile, creates memorable management decisions
- Weakness: tedious rearrangement, favors small items over large ones regardless of value

**Slot-Based:**
- Fixed number of slots; each item takes exactly one slot regardless of size
- Examples: Minecraft, many survival games
- Simpler than grid but more restrictive than unlimited

**Equipment Slots (Paper Doll):**
- Character model with labeled body positions: head, chest, legs, hands, feet, rings, amulet, weapon, shield
- Separate from general inventory — worn items don't count against carry capacity
- Near-universal in RPGs as a complement to other inventory types

### 13.2 Design Considerations

- Games emphasizing action should have simpler inventory systems
- Games with methodical/strategic gameplay benefit from elaborate inventory management
- Auto-sort and quick-stack features dramatically improve quality of life
- Item comparison tooltips (show stat differences vs. equipped item) are essential
- Consider a "junk" tag or auto-sell category for vendor trash
- Stack sizes for consumables affect perceived inventory space

### 13.3 Inventory as Game Mechanic

Some games make inventory constraints part of the core experience:
- **Resident Evil** — limited inventory forces survival-horror resource decisions
- **Escape from Tarkov** — grid inventory management is a core gameplay loop
- **Breath of the Wild** — weapon durability + limited weapon slots creates constant gear rotation
- **Darkest Dungeon** — limited inventory means choosing between loot and supplies

---

## 14. Status Effects and Buffs

### 14.1 Classification

**Buffs (Positive Effects):**
- Stat increases (ATK Up, DEF Up, SPD Up)
- Temporary immunities or resistances
- Regeneration (HP Regen, MP Regen)
- Enhanced hit/crit rates

**Debuffs / Status Ailments (Negative Effects):**
- Stat decreases
- Damage over time (DoT)
- Action restriction
- Control loss

### 14.2 Common Status Effects Catalog

**Damage Over Time:**
| Effect | Behavior | Typical Duration | Cure |
|---|---|---|---|
| Poison | Periodic HP loss each turn/tick | Until cured | Antidote, Esuna |
| Burn | Periodic HP loss + may reduce ATK | 3-5 turns | Water, specific cure |
| Bleed | Periodic HP loss, worsened by movement | Until healed | Bandage, rest |
| Rot/Decay | Periodic HP loss + healing reduced | Until cured | Specific cure only |

**Action Restriction:**
| Effect | Behavior | Typical Duration | Cure |
|---|---|---|---|
| Silence | Cannot use magic/skills | 3-5 turns | Echo Herb, Remedy |
| Blind | Drastically reduced accuracy | 3-5 turns | Eye Drops, cure spell |
| Slow | Reduced turn frequency or speed | 3-5 turns | Haste, Remedy |
| Disable | Cannot use physical attacks | 2-3 turns | Time/cure |

**Control Loss:**
| Effect | Behavior | Typical Duration | Cure |
|---|---|---|---|
| Stun/Paralysis | Cannot act at all | 1-2 turns | Wears off quickly |
| Sleep | Cannot act; broken by damage | Until hit or 3-5 turns | Physical hit |
| Confusion/Charm | Attacks random targets (allies or enemies) | 2-4 turns | Physical hit, cure |
| Berserk | Uncontrollable, attacks enemies with boosted ATK | Until end of battle | Specific cure |
| Fear | Chance to skip turn or flee | 2-3 turns | Courage buff |

**Transformation:**
| Effect | Behavior | Typical Duration | Cure |
|---|---|---|---|
| Petrification | Cannot act; high physical DEF, low magic DEF | Permanent until cured | Soft, specific spell |
| Frozen | Cannot act; shatter risk from physical hit | 1-3 turns | Fire, time |
| Zombie | Healing damages, death magic heals | Until cured | Holy Water |
| Toad/Mini | Stats drastically reduced, limited actions | Until cured | Specific cure |

### 14.3 Resistance Systems

**Flat immunity:** Entity is completely immune to certain effects (e.g., undead immune to poison, robots immune to charm).

**Percentage resistance:** Each effect has a base success rate (e.g., 75%); target's resistance reduces it (e.g., 30% resistance → 75% * 0.70 = 52.5% effective chance).

**Tiered resistance:**
- Vulnerable (increased duration/potency)
- Normal (standard effect)
- Resistant (reduced duration/potency)
- Immune (no effect)

### 14.4 Stacking Rules

- **Non-stacking:** Re-application refreshes duration but doesn't increase potency (most common)
- **Stackable intensity:** Multiple applications increase damage/effect (Poison in some games can stack from 1 HP/turn to 200+ HP/turn)
- **Stackable duration:** Re-application adds to remaining duration
- **Diminishing returns:** Each successive application has reduced chance or duration (common in PvP systems)

### 14.5 Design Principles

- Status effects should matter for bosses — immunity to all status effects makes entire ability schools useless. Consider partial resistance or limited vulnerability windows instead.
- Effects should have clear visual/audio indicators so players understand what is happening
- Cure accessibility should match effect severity — permanent petrification needs accessible cures
- Offensive status effects need to feel worthwhile compared to just dealing damage
- Thematic consistency: undead recovering from Rot attacks, fire elementals absorbing Burn

---

## 15. Boss Design Patterns

### 15.1 Core Design Framework

(From Mike Stout's Boss Battle Design, Gamedeveloper.com)

Every boss encounter serves two purposes simultaneously:

**Boss as Test:** The encounter validates player competency with mechanics learned during regular gameplay. A boss in a platformer should test platforming; a boss in a game teaching elemental weaknesses should require exploiting them.

**Boss as Story:** The fight contains narrative beats creating a beginning (introduction/exploration), middle (escalation/adaptation), and end (climax/victory).

### 15.2 Design Preparation Process

1. List all player skills requiring demonstration at this point in the game
2. Brainstorm attacks that specifically test each identified skill
3. Apply thematic elements matching the boss character's identity
4. Design defensive mechanics preventing player dominance (shields, invulnerability phases, retreats)

**Critical principle:** If players can damage the boss continuously without interruption, the boss never executes its designed attack patterns. Bosses need windows of vulnerability alternating with periods of invulnerability/defense.

### 15.3 Multi-Phase Design

Modern boss fights almost universally use phases:

**Phase structure:**
| Phase | Name | Purpose | Intensity |
|---|---|---|---|
| 1 | "Business as Usual" | Introduce boss patterns, let player learn | Low-Medium |
| 2 | "Escalation" | Add new attacks, increase speed/damage | Medium-High |
| 3 | "Climax" / "Desperation" | Full attack repertoire, enrage mechanics | Maximum |

**Phase transitions** create dramatic moments:
- Health thresholds (boss phases at 75%, 50%, 25% HP)
- Timed transitions (after X turns/minutes)
- Condition-based (after player destroys a shield generator, breaks a weak point)
- Visual transformation (boss changes form, arena changes)

### 15.4 Attack Pattern Types

**Fixed Patterns:**
Boss performs attacks in a set repeating sequence (1, 2, 3, 4, repeat). Players learn the pattern through repetition. Best for action games where execution is the challenge.

**Random Pool:**
Boss selects from a pre-defined pool each turn (might do 3, 2, 4, 1 or 1, 2, 2, 3). Prevents pure memorization while maintaining designer control over difficulty.

**Conditional/Reactive:**
Boss behavior changes based on player actions or game state:
- "If player is close → use melee sweep"
- "If player is casting → use interrupt attack"
- "If below 50% HP → use healing ability"

### 15.5 Telegraphing

Telegraphing is a visible or audible cue indicating what attack the boss is about to perform.

**Good telegraphing principles:**
- Powerful moves should have longer, more obvious wind-ups
- Distinct visual/audio cues per attack type (color-coded AoE zones, unique sound effects)
- First phase should have generous telegraph windows; later phases can shorten them
- New attacks in later phases should have extended telegraphs on first use
- Unblockable/unavoidable attacks need the clearest telegraphs

### 15.6 Boss Archetypes

| Archetype | Behavior | Counter-Strategy | Example |
|---|---|---|---|
| Brute/Tank | High HP, slow, devastating hits | Dodge windows, hit-and-run | Ornstein (Dark Souls) |
| Swarm | Many smaller entities or rapid multi-hit attacks | AoE, crowd control | Deacons of the Deep |
| Puzzle Boss | Standard attacks don't work; environmental/mechanical solution required | Observation, experimentation | Koloktos (Zelda: SS) |
| Mirror/Doppelganger | Uses player's own abilities against them | Adapt, exploit AI limitations | Dark Link |
| Gimmick/QTE | Requires specific timed inputs or environmental interaction | Reaction time, pattern recognition | God of War bosses |
| Multi-Target | Multiple targets that must be managed simultaneously | Prioritization, multi-tasking | Ornstein & Smough |
| Transformation | Completely changes moveset mid-fight | Adapt strategy to new form | Friede (DS3, 3 phases) |

### 15.7 Boss Arena Design

- Arena size should match boss mobility — too large trivializes ranged; too small makes melee impossible
- Environmental hazards add complexity (lava floor, falling debris, shrinking arena)
- Cover/terrain features enable strategic positioning
- Clear visual boundaries prevent confusion about playable space
- Arena changes per phase reinforce dramatic progression

### 15.8 Cooldown-Based Boss Design

(From Boss Saga developer blog)

Alternative to traditional MP-based systems: all boss moves operate on cooldowns with varying availability windows. This prevents spam-attacking with powerful moves at battle start and encourages strategic timing about when to use abilities.

Unique one-off mechanics per encounter maintain engagement — each boss introduces a discoverable gameplay element that emerges naturally from existing mechanics rather than feeling like a disconnected gimmick.

---

## 16. New Game+ Implementation

### 16.1 Definition and Origins

New Game Plus (NG+) is a replay mode where players restart the main campaign while carrying over progress from a completed playthrough. Popularized by Chrono Trigger (1995), which used NG+ to unlock 13 different endings and side quests without losing accumulated power.

### 16.2 Three Primary NG+ Types

**Carry-Over NG+:**
Players retain weapons, abilities, levels, and equipment. Creates power fantasy — content that was challenging becomes manageable.
- Example: Resident Evil 4 — carry infinite rocket launcher into NG+
- Risk: trivializes content if not balanced

**Enhanced Difficulty NG+:**
Smarter AI, tougher enemies, restricted resources that scale with player progression.
- Example: The Witcher 3 — NG+ with Death March difficulty
- Enemies scale to player level + offset, maintaining challenge

**Alternate Content NG+:**
New dialogue, hidden story elements, expanded narratives, new endings.
- Example: NieR: Automata — Routes A, B, C each reveal different perspectives on the same events; the "true" ending requires three complete playthroughs
- Example: Persona 5 Royal — NG+ unlocks additional story content and confidant scenes
- Example: Chrono Trigger — 13 endings accessible via NG+ depending on when and how you fight the final boss

### 16.3 Carryover Mechanics (What Transfers)

| Element | Common Approach | Design Reasoning |
|---|---|---|
| Character levels/stats | Always carry over | Core power fantasy |
| Equipment/weapons | Usually carry over | Reduces re-acquisition tedium |
| Currency/gold | Usually carry over | Economic advantage |
| Key items/story items | Reset | Prevent sequence breaking |
| Map exploration | Reset | Maintain discovery |
| Quest progress | Reset | Core content loop |
| Collectibles/achievements | Carry over (tracked) | Completion incentive |
| Skill points/abilities | Usually carry over | Build progression |
| Relationships/reputation | Varies — sometimes carry, sometimes reset | Story coherence vs. convenience |

### 16.4 Difficulty Scaling in NG+

**Elden Ring model (up to NG+7):**
- NG+1: enemies gain ~50-80% more HP and damage
- NG+2 through NG+7: smaller incremental increases (10-20% per cycle)
- Caps at NG+7 — infinite replays beyond that at NG+7 difficulty
- Boss soul rewards increase with each cycle

**Diablo III Torment model:**
- 16 difficulty tiers, each multiplicatively increasing enemy HP/damage
- Loot quality scales with difficulty — higher tiers drop better gear
- Player chooses difficulty freely, not locked to NG+ cycle

### 16.5 Exclusive NG+ Content

Best practices for NG+-exclusive rewards:
- New optional bosses not present in the first playthrough
- Upgraded versions of existing weapons/armor with enhanced stats
- Alternate story branches or dialogue reflecting the character's experience
- Cosmetic rewards (skins, titles, visual effects)
- Secret areas accessible only with NG+ items

### 16.6 Design Principles

**Avoid redundancy:** "The biggest problem for game designers is making the replay experience not feel redundant or frustrating." A barebones NG+ mode that simply replays the same content with stat inflation feels tacked on.

**Narrative integration:** NG+ should feel like a narrative expansion, not just mechanical replay. Meta-commentary (Undertale's Flowey acknowledging resets, NieR: Automata's Route B revealing enemy perspectives) is the gold standard.

**Cutscene skip:** Always allow it in NG+. Forcing players to re-watch cutscenes is the #1 NG+ complaint.

**Build experimentation:** NG+ is where players try the build they didn't use the first time. Respec availability and sufficient resources for alternate builds are important.

**Player engagement data:** PlayStation Network data shows NG+ participants spend 3x more time in games. Elden Ring: 68% of players entered NG+ at least once, with average gameplay duration of 115 hours per player.

---

## Sources

### Character Stats and Attributes
- [RPG Stats: Implementing Character Stats](https://howtomakeanrpg.com/r/a/how-to-make-an-rpg-stats.html)
- [RPG Design: Skill-Based Systems](http://rampantgames.com/blog/?p=3726)
- [Skill vs Attribute Systems: Key Differences](https://www.ttrpg-games.com/blog/skill-vs-attribute-systems-key-differences/)
- [Why Classless TTRPGs Are Redefining Roleplaying Games](https://www.ttrpg-games.com/blog/why-classless-ttrpgs-are-redefining-roleplaying-games/)
- [RPG Stats Explained: Meaning of Every Character Attribute](https://vibromedia.com/rpg-stats/)

### Combat Systems
- [Active Time Battle — Wikipedia](https://en.wikipedia.org/wiki/Active_Time_Battle)
- [Battle System — Final Fantasy Wiki](https://finalfantasy.fandom.com/wiki/Battle_system)
- [Turn-Based Combat — TV Tropes](https://tvtropes.org/pmwiki/pmwiki.php/Main/TurnBasedCombat)
- [Combatant Cooldown System — TV Tropes](https://tvtropes.org/pmwiki/pmwiki.php/Main/CombatantCooldownSystem)

### Class and Job Systems
- [A Classy Clarification of Class Systems in RPGs — Gamedeveloper.com](https://www.gamedeveloper.com/design/a-classy-clarification-of-class-systems-in-rpgs-)
- [Character Class System Analysis — TV Tropes](https://tvtropes.org/pmwiki/pmwiki.php/Main/CharacterClassSystem)
- [How D&D Classes Inspired Final Fantasy Jobs — Screen Rant](https://screenrant.com/dungeons-dragons-classes-final-fantasy-jobs-dnd-ff/)
- [RPGs With The Best Job Systems — TheGamer](https://www.thegamer.com/rpg-games-best-job-systems-skill-class/)

### Skill Trees
- [Exploring Passive Skill Tree in Path of Exile 2](https://www.mmojugg.com/news/exploring-passive-skill-tree-in-path-of-exile-2.html)
- [Path of Exile 2 Passive Skill Tree Explained — PCGamesN](https://www.pcgamesn.com/path-of-exile-2/passive-skill-tree)
- [Skill Trees in TTRPGs: Basics and Design](https://www.ttrpg-games.com/blog/skill-trees-in-ttrpgs-basics-and-design/)

### Equipment and Loot
- [Defining Loot Tables in ARPG Game Design — Gamedeveloper.com](https://www.gamedeveloper.com/design/defining-loot-tables-in-arpg-game-design)
- [Defining Loot Tables — Game Wisdom](https://game-wisdom.com/critical/loot-tables-game-design)
- [The Devil Is in the Details of Action RPGs: Logistics of Loot — Gamedeveloper.com](https://www.gamedeveloper.com/design/the-devil-is-in-the-details-of-action-rpgs---part-one-the-logistics-of-loot)
- [Loot (video games) — Wikipedia](https://en.wikipedia.org/wiki/Loot_(video_games))

### Crafting Systems
- [5 Approaches to Crafting Systems — Envato Tuts+](https://code.tutsplus.com/5-approaches-to-crafting-systems-in-games-and-where-to-use-them--cms-22628a)
- [7 Crafting Systems Game Designers Should Study — Gamedeveloper.com](https://www.gamedeveloper.com/design/7-crafting-systems-game-designers-should-study)

### Quest Design
- [Towards Procedural Quest Generation — Academia.edu](https://www.academia.edu/2600453/Towards_procedural_quest_generation_A_structural_analysis_of_RPG_quests)
- [Situating Quests: Design Patterns — SpringerLink](https://link.springer.com/chapter/10.1007/978-3-642-25289-1_40)
- [Procedural Generation of Branching Quests — ScienceDirect](https://www.sciencedirect.com/science/article/pii/S1875952122000155)

### Dialogue and Reputation
- [RPGs and Their Dialogue Systems — Konrad Hughes](https://konradhughes.com/dev-blog/rpgs-and-their-dialogue-systems)
- [How to Write Perfect Dialogue Trees — GameAnalytics](https://www.gameanalytics.com/blog/how-to-write-perfect-dialogue-trees-for-games)
- [Branching Conversation Systems — Gamedeveloper.com](https://www.gamedeveloper.com/design/branching-conversation-systems-and-the-working-writer-part-1-introduction)
- [Dialogue Tree — Wikipedia](https://en.wikipedia.org/wiki/Dialogue_tree)

### Party Management
- [Rethinking the Trinity of MMO Design — Gamedeveloper.com](https://www.gamedeveloper.com/design/rethinking-the-trinity-of-mmo-design)
- [Damager, Healer, Tank — TV Tropes](https://tvtropes.org/pmwiki/pmwiki.php/Main/DamagerHealerTank)
- [cRPG Full Party Control — Lilura1](https://lilura1.blogspot.com/2017/05/RPG-Full-Party-Control-FPC-Marquee-Selection-Companion-AI-full-party-chargen-building-inventory-management.html)

### Leveling and XP
- [GameDesign Math: RPG Level-Based Progression — Davide Aversa](https://www.davideaversa.it/blog/gamedesign-math-rpg-level-based-progression/)
- [How to Implement a Leveling System — HowToMakeAnRPG](https://howtomakeanrpg.com/r/a/how-to-make-an-rpg-levels.html)
- [Level Systems and Character Growth — Pav Creations](https://pavcreations.com/level-systems-and-character-growth-in-rpg-games/)

### Enemy Scaling
- [Level Scaling — TV Tropes](https://tvtropes.org/pmwiki/pmwiki.php/Main/LevelScaling)
- [Level Scaling — Giant Bomb](https://www.giantbomb.com/level-scaling/3015-608/)

### Dungeon Design
- [Procedural Level Generation in The Dungeoning — Gamedeveloper.com](https://www.gamedeveloper.com/design/procedural-level-generation-in-the-dungeoning)
- [Constructive Generation Methods for Dungeons and Levels — Antonios Liapis](https://antoniosliapis.com/articles/pcgbook_dungeons.php)
- [Dungeon Design, Process and Keys — All Dead Generations](https://alldeadgenerations.blogspot.com/2022/12/dungeon-design-process-and-keys.html)
- [Differing Approaches to Dungeon Design — Dio's Dungeons](https://diosdungeons.substack.com/p/differing-approaches-to-dungeon-design-9b0)

### Inventory
- [Designing an RPG Inventory System That Fits — Icewyrm Games](http://icewyrmgames.github.io/research/designing-an-rpg-inventory-system-that-fits/)
- [Grid Inventory — TV Tropes](https://tvtropes.org/pmwiki/pmwiki.php/Main/GridInventory)

### Status Effects
- [RPG Status Effects — IceDragon.space](https://icedragon.space/posts/rpg-status-effects/)
- [Status Effects — TV Tropes](https://tvtropes.org/pmwiki/pmwiki.php/Main/StatusEffects)

### Boss Design
- [Boss Battle Design and Structure — Gamedeveloper.com](https://www.gamedeveloper.com/design/boss-battle-design-and-structure)
- [Boss Design: How to Make an Unforgettable Boss Battle — Game Design Skills](https://gamedesignskills.com/game-design/game-boss-design/)
- [Our Approach to Crafting an RPG Boss Fight — Boss Saga](https://boss-saga.com/2022/03/15/our-approach-to-crafting-an-rpg-boss-fight/)
- [How Boss Design Has Evolved — SUPERJUMP](https://medium.com/super-jump/how-boss-design-has-evolved-50929f22af89)

### New Game+
- [Designing New Game Plus — Red Hare Studios](https://redharegames.wordpress.com/2025/04/15/simple-article-designing-new-game-plus/)
- [New Game Plus — Grokipedia](https://grokipedia.com/page/New_Game_Plus)
- [10 Games That Show How To Do New Game+ Right — Game Rant](https://gamerant.com/games-best-new-game-plus-modes/)
