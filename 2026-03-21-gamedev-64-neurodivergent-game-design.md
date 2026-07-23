# Neurodivergent Game Design: Comprehensive Research Report

**Date:** 2026-03-21
**Research ID:** gamedev-64
**Scope:** Designing games that serve neurodivergent players — ADHD, autism, dyslexia, dyscalculia, anxiety disorders — covering design principles, beloved games analysis, accessibility overlap, and market considerations.
**Method:** 10 web searches + 8 deep-fetch analyses across academic papers, industry guidelines, accessibility specialists, and community sources.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [ADHD-Friendly Design](#2-adhd-friendly-design)
3. [Autism-Friendly Design](#3-autism-friendly-design)
4. [Dyslexia-Friendly Design](#4-dyslexia-friendly-design)
5. [Dyscalculia Considerations](#5-dyscalculia-considerations)
6. [Anxiety-Friendly Design](#6-anxiety-friendly-design)
7. [Games Beloved by Neurodivergent Communities](#7-games-beloved-by-neurodivergent-communities)
8. [Overlap with General Accessibility](#8-overlap-with-general-accessibility)
9. [Market Size and Player Loyalty](#9-market-size-and-player-loyalty)
10. [Cross-Condition Design Matrix](#10-cross-condition-design-matrix)
11. [Implementation Priority Framework](#11-implementation-priority-framework)
12. [Sources](#12-sources)

---

## 1. Executive Summary

Neurodivergent players are not a niche audience — they are a massive, underserved, and fiercely loyal market segment. Approximately 15–20% of the global population is neurodivergent (ADHD, autism, dyslexia, dyscalculia, anxiety disorders, and others). The gaming industry's $360B+ market means even conservative estimates place the neurodivergent gamer segment at $50B+.

The core insight across all conditions: **neurodivergent-friendly design is universal design**. Features built for ADHD players (clear objectives, immediate feedback) help all players. Features built for autistic players (sensory controls, predictable systems) reduce frustration universally. Features built for dyslexic players (audio alternatives, icon-based UI) improve comprehension for everyone.

Games that accidentally or intentionally serve neurodivergent players — Stardew Valley, Minecraft, Factorio, Animal Crossing — are among the best-selling and most community-loyal franchises in gaming history. This is not a coincidence.

**Key design pillars across all conditions:**

1. **Player agency over sensory experience** — volume sliders, visual toggles, haptic controls
2. **Transparent systems** — show the rules, show the state, never hide information
3. **Flexible pacing** — pause anywhere, save anywhere, no punitive timers
4. **Immediate and frequent feedback** — micro-rewards, visual confirmation, progress indicators
5. **Multiple modalities** — never rely on text alone, audio alone, or visuals alone

---

## 2. ADHD-Friendly Design

ADHD affects approximately 5–7% of children and 2.5–4% of adults worldwide. In gaming, ADHD players are often the most engaged audience — but also the most likely to bounce off a game in the first 10 minutes if design doesn't accommodate their cognitive profile.

### 2.1 Clear Objectives

ADHD brains struggle with ambiguous goals. The research is consistent: clear, structured objectives are the single most important design feature.

**Design recommendations:**

- **Always-visible current objective.** Not buried in a journal — displayed on the HUD or accessible with a single button press. Games should include a reminder of current objectives during gameplay at all times.
- **Multi-step quest breakdowns.** Show all substeps in advance. An autistic player also benefits here (predictability), but for ADHD the purpose is different: it prevents the "what was I doing?" problem after a distraction.
- **Estimated completion times.** Show how long a quest or task will take. This helps ADHD players calibrate whether to start something or save it for later.
- **Quest priority indicators.** Mark which quests are main story vs. side content. ADHD players can hyperfocus on side quests and lose the narrative thread entirely.
- **Breadcrumb navigation.** Visual waypoints, trails, or compass markers that make the next step obvious without requiring memorization.

**Anti-patterns to avoid:**

- Vague quest descriptions ("go explore the region")
- Objectives that require remembering information from 30+ minutes ago without a log
- Branching quest lines with no indication of which branch you're on
- Objectives that disappear from the UI during cutscenes or transitions

### 2.2 Variable Pacing

ADHD attention is not "deficit" — it is *variable*. Design should accommodate both the scattered and hyperfocused states.

**Design recommendations:**

- **Short, discrete task chunks.** Breakable into 5–15 minute segments. Mini-games and side activities serve as "palate cleansers" between longer missions.
- **Dynamic difficulty adjustment.** If a player is struggling (low focus state), reduce difficulty dynamically. If they're in flow (hyperfocus), increase challenge to match. Persona 5's calendar model paces activities naturally.
- **Multiple activity types available simultaneously.** Let players switch between combat, crafting, exploration, and social activities freely. Breath of the Wild's open-world design exemplifies this — multiple pathways to any objective.
- **Session length flexibility.** The game should be equally satisfying in a 15-minute session and a 4-hour session. No content should be gated behind uninterruptible 2-hour blocks.
- **Auto-save with frequency controls.** Frequent auto-save prevents the catastrophic frustration of losing progress. Let players set auto-save intervals.

### 2.3 Fidget Mechanics

Fidgeting stimulates the brain's reward system and improves working memory in ADHD adults by 10–15% (University of Central Florida research). Games can channel this need productively.

**Design recommendations:**

- **Idle animations and interactions.** Let the character fidget, juggle items, or perform small animations when the player is stationary. Give players something to do with their hands during dialogue or cutscenes.
- **Rhythmic background activities.** Fishing, mining, crafting — repetitive actions with satisfying feedback loops serve as in-game fidget tools.
- **Tactile controller feedback.** Subtle haptic responses to UI navigation, not just combat impacts. The physical sensation of scrolling through menus should feel satisfying.
- **Peripheral interaction systems.** Let players interact with the environment during conversations — pick up objects, throw things, pet animals. The Yakuza series does this well with environmental interactions during serious scenes.
- **Satisfying micro-interactions.** Button presses that produce proportional visual/audio feedback. Click sounds, particle effects, screen shake — sensory confirmation of every action.
- **Doodle/scratch spaces.** In strategy or planning screens, let players draw, annotate, or mark up maps. This channels the fidget impulse into the game system.

### 2.4 Dopamine Management

ADHD brains have lower baseline dopamine levels. Games naturally provide dopamine through rewards, but the design must be careful not to create unhealthy dependency cycles.

**Design recommendations:**

- **Frequent micro-rewards.** Every 30–90 seconds of gameplay should produce some form of positive feedback — XP ticks, item pickups, skill improvements, discovery notifications.
- **Variable ratio reward schedules.** Mix predictable rewards (quest completion) with random rewards (loot drops). This creates sustained engagement without the "is it worth it?" calculation that kills motivation.
- **Progress visualization.** Show progress bars, completion percentages, skill trees filling up. The visual representation of advancement triggers dopamine even between major milestones.
- **Avoid reward desensitization.** If every action produces a fireworks display, nothing feels special. Escalate reward intensity with achievement significance.
- **Break nudges without punishment.** "You've been playing for 2 hours — great run! Your progress is saved." Never penalize stepping away. Never frame breaks as failure.
- **Re-engagement hooks.** When a player returns after a break, show them what they accomplished last session and what's next. The Persona series' "previously on" summaries do this well.

**Anti-patterns to avoid:**

- Loot boxes and gambling mechanics that exploit dopamine-seeking behavior
- Punitive daily login rewards that create obligation instead of joy
- Long stretches (15+ minutes) with no feedback or reward
- FOMO-based limited-time events that create anxiety instead of excitement

### 2.5 Hyperfocus Exploitation and Management

Hyperfocus is the ADHD superpower — intense, sustained concentration on engaging activities. Games should harness it while preventing burnout.

**Design recommendations:**

- **Flow state design.** When a player enters hyperfocus, the game should support it: reduce interruptions, maintain challenge-skill balance, provide continuous feedback. Factorio is the gold standard here.
- **Natural stopping points.** Design content with clear chapter breaks, save-and-quit moments, and narrative pauses. Even during hyperfocus, players should encounter natural "I could stop here" moments every 20–30 minutes.
- **Time awareness features.** Optional real-world clock display, play session timer, configurable alerts ("You've been playing for X hours"). Crucially: these must be optional and non-judgmental.
- **Post-session summaries.** When a player finally stops, show them what they accomplished. This validates the hyperfocus session and provides closure.
- **Compulsion management exit ramps.** Elden Ring: Nightreign's sub-one-hour runs provide clear endpoints vs. the open-ended "one more boss" pattern that can trap players for hours.

---

## 3. Autism-Friendly Design

Autism affects approximately 1–2% of the population, with significant underdiagnosis in women and non-white populations. Autistic gamers often have intense, long-term relationships with games — but sensory overload, social anxiety, and unpredictable systems can make many games inaccessible.

### 3.1 Sensory Controls

Sensory processing differences are a core feature of autism. What is mildly stimulating for neurotypical players can be overwhelming for autistic players.

**Design recommendations:**

- **Audio dynamic range reduction.** Reduce the gap between the loudest and quietest sounds. Many games have gunshots at 100dB and dialogue at 40dB (relative). Offer compression so the range narrows — loud noises are quieter, quiet sounds are louder.
- **Separate audio sliders for everything.** At minimum: master, music, SFX, voice, ambient, UI sounds. Ideally also: weather, combat, environmental, notification. Some autistic players need to mute specific sound categories (e.g., crowd noise) while keeping others.
- **Tinnitus and misophonia modes.** Target common sensitivity triggers: high-pitched whines, chewing sounds, crowd murmur, sudden sharp noises. Provide toggles to remove or reduce specific frequency ranges.
- **Visual intensity controls.** Brightness, contrast, saturation, particle density, screen shake intensity, motion blur, chromatic aberration — all should be independently adjustable. Photosensitivity is commonly comorbid with autism.
- **On-screen warnings before sensory events.** Life is Strange: Double Exposure warns players before loud noises or bright flashes. The warning itself should be configurable (icon, text, both) and should optionally allow pausing before the event plays.
- **Background movement toggle.** Allow hiding or reducing background animations, environmental movement, NPC ambient behavior. Reduce visual noise.
- **Haptic granularity.** Toggle or slider for vibration/haptics. Some autistic players find haptic feedback grounding; others find it distressing. Individual control is essential.

### 3.2 Predictable Systems

Autistic players often thrive in systems with clear, consistent rules. Unpredictability creates anxiety; mastery creates joy.

**Design recommendations:**

- **Transparent game mechanics.** Show the player how systems work. Don't hide damage formulas, probability calculations, or AI behavior behind "mystery." Provide an in-game codex or wiki explaining every system.
- **Predictable mappings.** One action produces one effect, consistently. If pressing X opens doors, it should always open doors — never contextually switch to "talk" or "attack" without clear visual indication.
- **Advance warning of changes.** Announce major map changes, mechanics updates, seasonal shifts, and difficulty spikes well in advance. The anxiety of "something might change" is often worse than the change itself.
- **Consistent UI.** Menu layouts, button mappings, and interaction patterns should never change between game sections. If the inventory opens with Tab in the overworld, it should open with Tab in dungeons too.
- **Replay accessibility.** Allow replaying specific levels, sections, and minigames after completion. Repetition is comforting and supports mastery. Multiple save files allow revisiting favorite content.
- **Deterministic systems where possible.** Random number generators create unpredictability. Where randomness is core to gameplay (loot, combat), show the player the probability. "30% chance to critical hit" is better than unexplained damage variation.

### 3.3 Special Interest Depth

Autistic players often develop intense, sustained interests in specific topics. Games that provide depth in niche areas can create lifelong fans.

**Design recommendations:**

- **Deep lore and world-building.** Provide extensive, optional lore — codex entries, environmental storytelling, readable books, NPC dialogue trees. The key is *optional*: surface the game for casual players, but let dedicated players dig endlessly. Dark Souls, Elder Scrolls, and Hollow Knight excel here.
- **Detailed crafting and collection systems.** Cataloging, collecting, and completing sets is inherently satisfying for players drawn to systematization. Pokémon's Pokédex, Breath of the Wild's Hyrule Compendium, and Stardew Valley's museum are exemplars.
- **Customization depth.** Let players spend hours adjusting character appearance, base layout, equipment loadouts, and settings. The customization itself is content.
- **Data and statistics.** Provide play statistics, combat analytics, resource tracking, and historical data. Some autistic players will spend more time analyzing their stats than playing the game — and enjoy it more.
- **Modding support.** Allow players to create, share, and install modifications. This channels special interests into creative output and extends game lifespan enormously. Minecraft, Factorio, and Stardew Valley owe much of their neurodivergent appeal to mod communities.

### 3.4 Social Anxiety Accommodation

Many autistic players experience social anxiety. Multiplayer features should accommodate this without excluding these players from social content.

**Design recommendations:**

- **Ping and emote communication systems.** Apex Legends' ping system allows complex tactical communication without voice chat. Symbol-based chat (emojis, stickers) and pre-composed messages reduce the pressure of real-time text composition.
- **AAC device integration.** Augmentative and Alternative Communication devices should work with in-game voice chat systems.
- **Optional social content.** Never gate progression behind mandatory multiplayer. Provide solo alternatives for every multiplayer quest. If content is designed as co-op, offer AI companion alternatives.
- **Non-verbal subtext clarification.** Add optional dialogue annotations explaining tone, sarcasm, and emotional context. Tone tags in dialogue choices ("sarcastic," "sincere," "threatening") prevent social misreading. Marvel's Avengers included scene analysis explaining social dynamics.
- **Dialogue choice transparency.** Show what the character will actually say, not a paraphrased summary. Show the likely NPC reaction before committing. Extend or disable dialogue choice timers.
- **Glossary for idioms and abstract language.** Provide hover-over or inline explanations for figurative language, slang, and cultural references.
- **Asynchronous multiplayer options.** Trading systems, message boards, and shared worlds that don't require real-time social interaction. Dark Souls' messages and Stardew Valley's co-op farm (playable solo with shared resources) are models.

### 3.5 Comorbid Condition Support

Autism rarely exists in isolation. Common comorbidities that affect game design:

- **Dyspraxia (developmental coordination disorder):** Offer fine motor control alternatives — aim assist, simplified inputs, toggle vs. hold options.
- **ADHD:** 30–50% of autistic individuals also have ADHD. All ADHD design recommendations in Section 2 apply.
- **Epilepsy:** Photosensitive epilepsy is commonly comorbid with autism. All visual safety measures are critical.
- **EDS/chronic pain:** Convert button holds to toggles. Reduce sustained input requirements. Allow motion control opt-outs.
- **Alexithymia (difficulty identifying emotions):** Provide explicit emotional state indicators for the player character, not just NPCs.

---

## 4. Dyslexia-Friendly Design

Dyslexia affects approximately 5–10% of the population. It primarily affects reading speed, accuracy, and comprehension — but different types of dyslexia affect different processing pathways.

### 4.1 Typography and Font Design

Font choice is the most discussed dyslexia accommodation in gaming, but the reality is more nuanced than "use OpenDyslexic."

**The OpenDyslexic question:**

OpenDyslexic is an open-source font designed to help avoid common reading errors by using weighted bottoms to differentiate letters, wider spacing, and unique letter shapes. However:

- Research from 2016 found **no statistically significant improvement** in reading speed or accuracy compared to Arial or Times New Roman.
- Community responses are **divided** — some dyslexic players find it helpful, others report it makes reading harder.
- It has become the gaming industry's default alternative font option, which creates a false "finish line" for dyslexia accessibility.

**Best practice: offer a selection of fonts, not just one.**

Recommended font palette for games:

| Font | Why It Works | Notes |
|------|-------------|-------|
| **Comic Sans** | Most commonly suggested by dyslexic readers despite aesthetic stigma | Familiar, distinct letter shapes |
| **OpenDyslexic** | Weighted bottoms help some readers orient letters | Divisive — must be optional, never forced |
| **Atkinson Hyperlegible** | Designed for low vision, praised by dyslexic community | Clean, professional aesthetic |
| **Arial Black Rounded** | Sans-serif, distinct shapes, good spacing | Good general-purpose option |
| **A monospaced font** | Consistent letter spacing prevents crowding | Courier New, JetBrains Mono, etc. |
| **Game's stylized default** | Maintains artistic vision for players who prefer it | Always include as the top option |

**Bionic Reading** (bolding the first few letters of each word) shows promise for some dyslexic and ADHD readers, though the technique is proprietary and requires licensing research.

### 4.2 Text Formatting Best Practices

Beyond font choice, text presentation significantly impacts readability:

- **Bold important words** instead of underlining or italicizing them. Underlines obscure descenders (g, p, y); italics distort letter shapes.
- **Left-align text.** Justified text creates uneven word spacing that disrupts reading flow.
- **Limit line length.** 50–70 characters per line maximum. Long lines cause "line return" errors where readers jump to the wrong line.
- **Generous line spacing.** 1.5x–2x line height minimum. Cramped text is significantly harder for dyslexic readers.
- **High contrast by default.** Dark text on light background or light text on dark background. Offer contrast customization.
- **Avoid text over busy backgrounds.** Subtitle backdrops, text boxes with solid backgrounds, or semi-transparent overlays are essential.
- **Adjustable text size.** Minimum 18px equivalent for body text. Let players scale up to at least 200%.
- **Reduce text volume.** Every word must earn its place. If information can be conveyed with an icon + tooltip instead of a paragraph, do that.

### 4.3 Audio Alternatives

For players with severe dyslexia, text-heavy games are simply inaccessible without audio support.

**Design recommendations:**

- **Full voice acting for all text.** Including menus, tutorials, item descriptions, and lore entries — not just dialogue. The advanced-tier Game Accessibility Guidelines recommend "pre-recorded voiceovers for all text, including menus and installers."
- **Text-to-speech fallback.** Where full voice acting is not budget-feasible, integrate system TTS or in-engine TTS for generated/dynamic text.
- **Audio descriptions of visual information.** Quest markers, map features, and environmental cues should have audio alternatives.
- **Narrated tutorials.** Never rely on text-only tutorials. Combine text + voiceover + visual demonstration.

### 4.4 Icon-Based UI

Reducing dependence on text is the most effective dyslexia accommodation.

**Design recommendations:**

- **Icon language for items, abilities, and status effects.** Develop a consistent visual vocabulary. Every item category, status effect, and ability type should have a distinct, recognizable icon.
- **Color-coding with redundancy.** Use color to reinforce categories, but never as the sole differentiator (colorblindness comorbidity). Shape + color + icon = three channels of information.
- **Visual quest guides.** Map markers, directional indicators, and visual breadcrumbs instead of text-based quest logs.
- **Contextual icons for interaction.** Show what an interaction will do with an icon before the player commits. A speech bubble icon for dialogue, a gear icon for crafting, a sword icon for combat.
- **Highlight important words** in any remaining text. Bold key nouns and verbs so scanning is possible without full reading comprehension.

### 4.5 Types of Dyslexia

Different types require different accommodations — a fact most game accessibility efforts miss:

| Type | Affects | Game Design Response |
|------|---------|---------------------|
| **Phonological (auditory)** | Sound-letter mapping | Avoid phonics-based puzzles; provide visual alternatives to audio cues |
| **Surface (visual)** | Visual word recognition | Font options, high contrast, text formatting controls |
| **Rapid naming** | Speed of word retrieval | Remove timed reading; never auto-advance dialogue |
| **Double deficit** | Both phonological + rapid naming | Full audio alternatives + unlimited reading time |

---

## 5. Dyscalculia Considerations

Dyscalculia affects approximately 3–7% of the population — comparable to dyslexia — but receives far less attention in game accessibility discussions.

### 5.1 What Dyscalculia Affects in Games

- **Damage numbers and health bars:** Understanding "2,847 damage" or "47% health" requires rapid numerical processing.
- **Resource management:** "You need 12 iron, 4 gold, and 7 wood" requires holding and comparing quantities.
- **Timers and countdowns:** "3:47 remaining" requires time-number mapping.
- **Currency and shopping:** Comparing prices, calculating whether you can afford something, understanding exchange rates.
- **Stats and character building:** Comparing stat values, understanding percentages, optimizing builds with numerical tradeoffs.
- **Spatial reasoning tasks:** Map navigation, distance estimation, puzzle geometry (some dyscalculia subtypes affect spatial processing).

### 5.2 Design Recommendations

**Visual quantity representation:**

- **Replace or supplement numbers with visual bars, icons, and spatial representations.** Instead of "47/100 HP," show a bar. Instead of "12 iron needed, you have 8," show 12 iron silhouettes with 8 filled in.
- **Subitizing-friendly displays.** Quantities of 1–4 can be instantly perceived without counting. For larger quantities, group in clusters of 3–4 with spacing between groups.
- **Color-coded affordability.** In shops, show items the player can afford in green/white and items they cannot afford in red/grey. Don't require mental arithmetic.
- **Relative comparisons.** "This sword is stronger than your current sword" (with a visual arrow up) is more accessible than "+7 ATK (current: 23, new: 30)."

**Timer alternatives:**

- **Visual countdowns.** Shrinking circles, filling bars, or environmental cues (the sun setting, a candle burning down) instead of numerical timers.
- **Generous timing.** When timers exist, err toward generous. Dyscalculic players often experience time estimation difficulties alongside number difficulties.

**Resource management support:**

- **Auto-crafting.** "You have enough materials — craft?" instead of requiring the player to count and compare.
- **Shopping assistance.** Show the delta ("costs 50, you have 73, you'll have 23 left") and visualize it.
- **Calculator tools.** In games with complex resource chains (Factorio, Satisfactory), provide in-game calculators or ratio helpers.

**Multisensory approaches:**

- **Tactile/haptic feedback for quantities.** Controller vibrations that scale with value — one pulse per item, stronger pulses for higher damage.
- **Audio quantity cues.** Pitch, rhythm, or instrument variations that map to numerical values.

### 5.3 Math Anxiety Prevention

Dyscalculia is strongly associated with math anxiety — a visceral emotional response to numerical tasks. Design must avoid triggering this:

- **Never require mental math for core gameplay.** If the player needs to calculate something, the game should calculate it.
- **Remove timed math tasks.** No "solve the equation before the timer runs out" puzzles as mandatory content.
- **Frame statistics as choices, not math problems.** "This weapon is faster but weaker" vs. "ATK: -7, SPD: +12."
- **Use board-game-style concrete representations.** Physical-feeling UI elements that can be manipulated — sliding tokens, stacking blocks, moving pieces — that make quantities tangible.

---

## 6. Anxiety-Friendly Design

Anxiety disorders affect approximately 30% of adults at some point in their lives, with significant overlap in neurodivergent populations (particularly autism and ADHD). Game-induced anxiety can prevent players from engaging with content they would otherwise enjoy.

### 6.1 Safe Spaces

**Design recommendations:**

- **Literal safe zones.** Areas in the game world where no enemies spawn, no timers run, and no negative events occur. The player's home base, towns, and rest areas should be genuinely safe. Animal Crossing's entire design is a safe space.
- **Togglable enemy encounters.** Terraria's Journey Mode allows players to control enemy spawns, weather, and time. This level of control should be standard in games with anxiety-inducing combat.
- **Practice modes and sandboxes.** Let players experiment with mechanics without consequences. Practice levels, creative modes, and training areas reduce the anxiety of "wasting resources" or "doing it wrong."
- **Undo and retry systems.** The ability to reverse mistakes immediately reduces the stakes of every decision. Quick-save/quick-load, rewind mechanics (Prince of Persia, Forza), and "undo last action" buttons.

### 6.2 Controllable Intensity

**Design recommendations:**

- **Granular difficulty settings.** Not just "Easy/Normal/Hard" — individual sliders for: combat difficulty, puzzle difficulty, resource scarcity, timer strictness, enemy aggression, death penalty severity. Celeste's Assist Mode is the gold standard, offering individual toggles for game speed, dash count, stamina, and invincibility.
- **Content warnings with skip options.** Warn about anxiety-triggering content (jump scares, body horror, claustrophobic spaces, drowning, heights) and allow skipping or reducing intensity.
- **No forced failure states.** Never make the player watch their character die in an unskippable animation. Never force the player to experience a loss they can't prevent. Failure should be quick, informative, and recoverable.
- **Volume and visual intensity controls.** Combat can be tense through mechanics without being loud and flashy. Offer "reduced intensity" visual modes that maintain gameplay but soften the sensory impact.

### 6.3 Panic Cycle Prevention

Some game design patterns can trigger or worsen anxiety/panic cycles:

**Anti-patterns to avoid:**

- **Escalating timers.** Countdown timers that speed up as time runs out are specifically designed to create panic. Offer alternatives.
- **Permanent consequences for timed decisions.** "Choose in 5 seconds or lose this character forever" is hostile to anxious players.
- **Ambient dread mechanics.** Sanity meters, corruption systems, and "the darkness is closing in" mechanics can mirror real anxiety experiences too closely. Make these optional.
- **Social pressure in multiplayer.** "Your team is waiting for you" notifications, visible performance rankings, and real-time spectating by other players.
- **Resource anxiety.** When resources are extremely scarce and mistakes are costly, every decision becomes anxiety-inducing. Offer generous resource modes.

**Design recommendations:**

- **Pause anywhere, including cutscenes.** Anxiety doesn't wait for a convenient moment. The ability to pause, breathe, and return is critical.
- **Save anywhere.** Checkpoint-only save systems create anxiety about losing progress. Let players save their state at any moment.
- **Calm environment options.** Games like Journey and Abzû demonstrate that nature, rhythm, and exploration without threat can provide engagement without anxiety. Offer peaceful exploration modes in otherwise intense games.
- **Breathing and grounding prompts.** Optional loading screen tips that include breathing exercises or grounding techniques. Normalize mental health self-care within the game experience.

---

## 7. Games Beloved by Neurodivergent Communities

### 7.1 Stardew Valley

**Why it works:**

- **Structure with freedom.** Daily routine (wake up, farm, socialize, sleep) provides predictability while allowing complete freedom in what activities to pursue. This satisfies both autistic need for routine and ADHD need for choice.
- **No fail state.** You can't lose. Crops may wilt, but the game never punishes you. This eliminates anxiety.
- **Special interest depth.** Fishing, mining, farming, cooking, relationships, community events, artifact collection — each system is deep enough to become an obsession.
- **Low sensory load.** Pixel art, gentle music, no sudden loud noises. Visual and audio intensity are inherently low.
- **Social interaction on your terms.** NPCs have predictable schedules and dialogue patterns. Relationships progress at the player's pace. No real-time social pressure.
- **Mod support.** Over 5,000 mods on Nexus allow players to customize every aspect of the experience.
- **Self-paced progression.** No time limits on goals. The "Perfection" endgame is optional and untimed.

**Community signals:** The game's subreddit and social media presence consistently show neurodivergent players identifying it as a "comfort game" and "safe space." TikTok has thousands of videos linking Stardew Valley to autism and ADHD experiences.

### 7.2 Minecraft

**Why it works:**

- **Sandbox freedom.** No required objectives in Creative mode. Survival mode provides clear goals (shelter, food, exploration) without pressure.
- **Predictable systems.** Block physics, crafting recipes, and mob behavior follow consistent rules. Once learned, the system is fully transparent.
- **Special interest enabler.** Players build replicas of real buildings, create computers using Redstone logic, design automated farms — the game becomes a canvas for any interest.
- **Therapeutic applications.** Published research on "therapeutically applied Minecraft groups" shows it creates opportunities for "building social capacity and confidence in an engaging, low-stakes environment with peers" (PMC, 2024).
- **Sensory control.** Resource packs change every texture and sound. Players can create or install packs that match their sensory preferences exactly.
- **Community.** NDCraft and similar neurodivergent-specific servers provide safe social spaces with understanding moderators.

### 7.3 Factorio

**Why it works:**

- **Systems thinking paradise.** The entire game is a logic puzzle about optimizing production chains. This appeals to autistic systematizing interests and ADHD hyperfocus.
- **Hyperfocus trap (in the best way).** Community members describe the experience as "make brain go brrrrrr" — the constant problem-solving and optimization creates a flow state that can last hours.
- **Transparent mechanics.** Every ratio, every production rate, every logistic calculation is visible and precise. Nothing is hidden.
- **Satisfying progression.** Watching a factory grow from manual crafting to automated production provides continuous visual evidence of progress.
- **No time pressure.** In default settings, the player sets the pace. Biter attacks can be disabled entirely.
- **Deep modding.** The modding community has created total conversions that extend playtime by hundreds of hours.

### 7.4 Other Notable Games

| Game | Primary Appeal | Conditions Served |
|------|---------------|-------------------|
| **Animal Crossing** | Zero-pressure social simulation, daily routine, collection depth | Autism, anxiety, ADHD |
| **Celeste** | Granular assist mode, clear mechanics, emotional narrative about anxiety | Anxiety, ADHD |
| **Deep Rock Galactic** | Ping-based communication, cooperative without competitive pressure | Autism, social anxiety |
| **Satisfactory** | 3D Factorio — systematization, optimization, visual progress | Autism, ADHD hyperfocus |
| **Terraria** | Journey Mode controls, creative freedom, extensive content depth | Anxiety, autism, ADHD |
| **Hollow Knight** | Deep lore, precise mechanics, interconnected world to master | Autism (special interest), ADHD (flow state) |
| **Cities: Skylines** | Pattern recognition, systematic optimization, no fail state | Autism, ADHD |
| **No Man's Sky** | Exploration, collection, base building, optional multiplayer | Autism, anxiety, ADHD |
| **Pokémon** | Collection/cataloging, predictable battle system, special interest depth | Autism, ADHD |
| **Dwarf Fortress** | Extreme systems depth, emergent storytelling, mastery curve | Autism (systematization) |

### 7.5 Common Design Threads

Across all beloved games, five patterns emerge:

1. **Player-controlled pacing.** The player decides when to engage and when to rest.
2. **Transparent, learnable systems.** Rules are consistent and eventually masterable.
3. **Depth without pressure.** Content is deep enough for obsession but not demanding enough to create stress.
4. **Creative expression.** Players can make something that is uniquely theirs.
5. **Optional sociality.** Social features exist but are never mandatory.

---

## 8. Overlap with General Accessibility

### 8.1 The Universal Design Argument

A systematic literature review of 48 empirical studies (2014–2025) found that "accessibility for neurodivergent players continues to be treated as condition-specific rather than as a universal design principle grounded in cognitive diversity." This is a missed opportunity.

Features designed for neurodivergent players benefit everyone:

| Neurodivergent Feature | Universal Benefit |
|----------------------|-------------------|
| Clear objectives (ADHD) | All players understand what to do next |
| Sensory controls (autism) | All players customize their experience |
| Font options (dyslexia) | All players read comfortably |
| Visual quantity display (dyscalculia) | All players process information faster |
| Pause anywhere (anxiety) | All players handle real-life interruptions |
| Save anywhere (anxiety) | All players protect their progress |
| Icon-based UI (dyslexia) | All players navigate faster |
| Difficulty sliders (anxiety) | All players find their challenge sweet spot |
| Audio alternatives (dyslexia) | All players engage in different contexts (commuting, etc.) |
| Predictable systems (autism) | All players build accurate mental models |

### 8.2 Game Accessibility Guidelines (gameaccessibilityguidelines.com)

The industry-standard reference organizes cognitive accessibility into three tiers:

**Basic (should be in every game):**
- Avoid flickering images and repetitive patterns
- Allow players to progress through text at their own pace
- Include interactive tutorials
- Use simple, clear language and text formatting
- Easy readable default font size
- Start game without navigating multiple menu levels

**Intermediate (recommended for broad audiences):**
- Highlight important words
- Provide text color/contrast choices
- Save thumbnails with game saves
- Ensure no essential info is text-only
- Narrative progress summaries
- Practice modes without failure
- Control reminders during gameplay
- Current objective reminders during gameplay
- Contextual in-game help/tips
- Clear indication of interactive elements
- Distinct audio for key objects/events
- Option to hide background movement
- Separate volume controls for effects, speech, music
- Game speed adjustment option
- Haptic toggle/slider

**Advanced (for maximum accessibility):**
- Hide all non-interactive elements
- Replay all narrative and instructions
- Avoid sudden unexpected movement or events
- Option to disable blood and gore
- Pre-recorded voiceovers for all text including menus
- Symbol-based chat

### 8.3 Industry Movement (2025)

- **Entertainment Software Association** announced its Accessibility Games Initiative in March 2025, providing 24 accessibility tags for product labeling.
- **IGDA Neurodiversity SIG** actively promotes neurodivergent perspectives in game development — noting that neurodivergent developers bring unique strengths to game design.
- **UK games industry data:** 18% of UK game industry employees self-identify as neurodivergent (2021 Statista), suggesting the industry itself has significant neurodivergent representation.
- **Xbox Accessibility Guidelines** and **PlayStation Access Controller** have set hardware-level accessibility standards that cognitive features are beginning to match.

### 8.4 Cognitive Accessibility as Emerging Standard

A 2025 Springer Nature literature review noted that while visual, auditory, and motor accessibility have established presets in most games, **cognitive accessibility lags significantly behind.** Recurring features in the research included:

- Customizable settings
- Multimodal feedback systems
- Adaptive difficulty mechanisms

These address differences in sensory processing, attention span, and cognitive flexibility — but are not yet standardized across the industry the way controller remapping or subtitle options are.

---

## 9. Market Size and Player Loyalty

### 9.1 Population Estimates

| Condition | Global Prevalence | Estimated Gamers (of ~3.4B total) |
|-----------|------------------|----------------------------------|
| ADHD | 5–7% children, 2.5–4% adults | 85–136M |
| Autism | 1–2% | 34–68M |
| Dyslexia | 5–10% | 170–340M |
| Dyscalculia | 3–7% | 102–238M |
| Anxiety disorders | 30% (lifetime) | ~1B (some point in life) |
| **Any neurodivergence** | **15–20%** | **510–680M** |

Note: Significant comorbidity means these don't sum linearly. The "any neurodivergence" figure accounts for overlap.

### 9.2 Market Value

The global gaming market was valued at **$319.8B in 2024** and projected to reach **$362.7B in 2025** (CAGR 13.4%). Conservative estimates of the neurodivergent segment:

- **15% of $362.7B = $54.4B** — if neurodivergent players spend at the same rate as neurotypical players.
- **Likely higher** — neurodivergent players often spend more time in fewer games, increasing per-title spending on DLC, cosmetics, and expansions for games that serve them well.

### 9.3 Loyalty Dynamics

No formal market research specifically tracks neurodivergent gamer loyalty, but community signals are strong:

**Indicators of elevated loyalty:**

- **Longer play sessions.** ADHD hyperfocus and autistic special interest patterns produce average session lengths well above neurotypical norms for games that capture attention.
- **Higher lifetime engagement.** Autistic players commonly log 1,000+ hours in a single title. Stardew Valley, Minecraft, and Factorio all have disproportionately high average playtimes.
- **Community formation.** Neurodivergent players form dedicated communities (NDCraft, autism-specific Discord servers, ADHD gaming subreddits) that sustain games long after typical player drop-off.
- **Word-of-mouth intensity.** When a game genuinely serves neurodivergent players, the community signals this loudly and consistently. Stardew Valley's "autism game" identity on TikTok and Reddit is organic marketing that ConcernedApe never paid for.
- **Modding contribution.** Neurodivergent players who hyperfocus on a game often create mods, guides, wikis, and tools that extend the game's lifespan and attract new players.
- **Resistance to churn.** Neurodivergent players are less likely to chase trends and more likely to deeply invest in games that meet their needs. This creates stable, predictable revenue.

**Indicators of elevated abandonment when design is hostile:**

- First-10-minutes bounces when objectives are unclear (ADHD)
- Immediate uninstalls after sensory overload events (autism)
- Never starting text-heavy games (dyslexia)
- Avoiding multiplayer entirely due to social pressure (autism, anxiety)
- Quitting after a single anxiety-triggering event (anxiety disorders)

### 9.4 Business Case Summary

The neurodivergent gamer segment represents:
- **$50B+ in annual spending**
- **Disproportionately high lifetime value per player**
- **Organic marketing through community advocacy**
- **Extended game lifespan through modding and community creation**
- **Low marginal cost to serve** — most accommodations benefit all players

The ROI on neurodivergent-friendly design is among the highest in the accessibility space because the features serve 100% of players while being essential for 15–20%.

---

## 10. Cross-Condition Design Matrix

Features that serve multiple conditions simultaneously — highest priority for implementation.

| Feature | ADHD | Autism | Dyslexia | Dyscalculia | Anxiety |
|---------|:----:|:------:|:--------:|:-----------:|:-------:|
| Pause anywhere | X | X | | | X |
| Save anywhere | X | | | | X |
| Adjustable text size/font | | | X | | |
| Separate volume controls | | X | | | X |
| Clear current objective display | X | X | | | |
| Icon-based UI | | | X | X | |
| Visual progress bars | X | | | X | |
| Difficulty sliders | | | | | X |
| Full voice acting | | | X | | |
| Predictable input mapping | | X | | | X |
| Practice/sandbox mode | X | | | | X |
| Session time awareness | X | | | | |
| Micro-reward frequency | X | | | | |
| Advance event warnings | | X | | | X |
| Dynamic range compression | | X | | | X |
| Auto-save | X | | | | X |
| Replay sections | | X | | | |
| Visual quantity display | | | | X | |
| Timer alternatives | | | | X | X |
| Background movement toggle | | X | | | |
| Non-verbal communication | | X | | | X |
| Multiple pathways | X | | | | |
| Mod support | | X | | | |
| Content warnings | | X | | | X |
| Bionic reading option | X | | X | | |

---

## 11. Implementation Priority Framework

### Tier 1: Foundation (implement first — affects all players)

1. **Pause and save anywhere.** Zero technical excuse not to in 2026. Serves ADHD, autism, anxiety.
2. **Separate audio controls.** Master, music, SFX, voice, ambient, UI at minimum. Serves autism, anxiety.
3. **Always-visible current objective.** Serves ADHD, autism.
4. **Adjustable text size and font selection.** Include at minimum: default, OpenDyslexic, Comic Sans, a sans-serif, a monospaced option. Serves dyslexia.
5. **Auto-save with configurable frequency.** Serves ADHD, anxiety.

### Tier 2: Core Accessibility (implement second — high impact, moderate effort)

6. **Granular difficulty options.** Individual sliders, not presets. Celeste Assist Mode as reference. Serves anxiety, ADHD.
7. **Icon-based UI with text redundancy.** Every piece of information should be conveyed visually AND textually. Serves dyslexia, dyscalculia.
8. **Visual quantity representation.** Bars, icons, and spatial displays alongside numbers. Serves dyscalculia.
9. **Dynamic range compression toggle.** Audio and visual. Serves autism, anxiety.
10. **Interactive tutorials with multiple modalities.** Visual + audio + interactive, not text-only. Serves dyslexia, ADHD.

### Tier 3: Differentiated Experience (implement third — high loyalty impact)

11. **Practice/sandbox modes.** Low-stakes experimentation spaces. Serves anxiety, ADHD.
12. **Advance warning system for sensory events.** Configurable warnings before loud/bright/sudden events. Serves autism, anxiety.
13. **Non-verbal communication systems.** Ping systems, emote wheels, pre-composed messages. Serves autism, social anxiety.
14. **Session time awareness.** Optional play clock, session timer, break suggestions. Serves ADHD.
15. **Content depth systems.** Codex, lore database, statistics, collection tracking. Serves autism (special interest).

### Tier 4: Excellence (implement for competitive differentiation)

16. **Full voice acting for all text.** Including menus and UI elements. Serves dyslexia.
17. **Dialogue tone tags and subtext clarification.** Serves autism.
18. **AI-driven adaptive difficulty.** Real-time adjustment based on player performance patterns. Serves ADHD, anxiety.
19. **Mod support and customization depth.** Serves autism, ADHD.
20. **Bionic reading toggle.** Bold first letters of words in all text display. Serves dyslexia, ADHD.

---

## 12. Sources

### Academic and Research Sources

- [Developing Serious Video Games to Treat ADHD: Tutorial Guide (JMIR, PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC9379781/)
- [The Use of Mobile Games in ADHD Management: Scoping Review (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8931195/)
- [Method for Developing Accessible Mobile Serious Games for Children with ASD (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8997419/)
- [Therapeutically Applied Minecraft Groups with Neurodivergent Youth (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC10958151/)
- [Commercial Off-The-Shelf Video Games for Reducing Stress and Anxiety: Systematic Review (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8406113/)
- [Empowering Children with ASD: Design of a Serious Game for Anxiety and Stress Reduction (MDPI Sensors)](https://www.mdpi.com/1424-8220/20/4/966)
- [How to Create Video Games with Cognitive Accessibility Features: Literature Review (Springer Nature, 2025)](https://link.springer.com/article/10.1007/s10209-025-01231-5)
- [Neurodivergent-Focused Game Accessibility: Systematic Literature Review (MDPI, 2025)](https://www.mdpi.com/2673-7272/6/1/18)
- [Design and Iterative Development of Serious Exergames for Children with ASD (JMIR, 2026)](https://games.jmir.org/2026/1/e77727)
- [Game-Based Interventions for Children and Adolescents with ASD: Systematic Review and Meta-Analysis (Frontiers, 2025)](https://www.frontiersin.org/journals/pediatrics/articles/10.3389/fped.2025.1498563/full)
- [Reward Feedback in VR Serious Games for Children with Attention Deficits (JMIR, 2025)](https://games.jmir.org/2025/1/e67338)
- [Serious Games for Executive Functions in Neurodiverse Children: Systematic Review (JMIR, 2024)](https://games.jmir.org/2024/1/e59053)
- [Multiple Ways Video Games Make Education Inclusive: Systematic Review of Cognitive Enhancement (MDPI, 2025)](https://www.mdpi.com/2414-4088/9/6/56)
- [Benefits, Barriers, and Accessibility in Video Games: Focus Group Study (Taylor & Francis, 2025)](https://www.tandfonline.com/doi/full/10.1080/17483107.2025.2568171)
- [Gamified Environments and Serious Games for Students with ASD: Review (Springer Nature)](https://link.springer.com/article/10.1007/s40489-023-00381-7)
- [An Inclusive Design Approach for Developing Video Games for Children with ASD (ScienceDirect)](https://www.sciencedirect.com/science/article/abs/pii/S0747563216300188)
- [Gaming in Dyscalculia: A Review on disMAT (ResearchGate)](https://www.researchgate.net/publication/315862541_Gaming_in_Dyscalculia_A_Review_on_disMAT)
- [Game Changer: Exploring Board Games in the Lives of Autistic People (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12476318/)

### Industry Guidelines and Specialist Sources

- [Game Accessibility Guidelines (Full List)](https://gameaccessibilityguidelines.com/full-list/)
- [Autistic Player Accessibility in Video Games (Access-Ability, 2025)](https://access-ability.uk/2025/03/07/autistic-player-accessibility-in-video-games/)
- [Video Games Need to Better Support Dyslexic Players (Access-Ability, 2022)](https://access-ability.uk/2022/04/25/video-games-need-to-better-support-dyslexic-players/)
- [The Nuance of Dyslexia Friendly Fonts in Games (Access-Ability, 2024)](https://access-ability.uk/2024/06/21/the-nuance-of-dyslexia-friendly-fonts-in-games/)
- [Customizing Game Mechanics for ADHD: What Developers Need to Know (Medevel)](https://medevel.com/customizing-game-mechanics-for-adhd-what-developers-need-to-know/)
- [Game Accessibility in 2025: Designing Inclusive Player Experiences (DaydreamSoft)](https://www.daydreamsoft.com/blog/designing-accessible-games-for-everyone-a-2025-guide)
- [IGDA Neurodivergent in Game Development SIG](https://igda.org/sigs/neurodiversity/)
- [OpenDyslexic Font](https://opendyslexic.org/)
- [UK Games Industry Neurodiversity 2021 (Statista)](https://www.statista.com/statistics/1096492/neurodiversity-of-employees-in-the-games-industry-in-the-uk/)

### Community and Analysis Sources

- [Gaming and Neurodivergence: Why Video Games Are a Haven (Upward Behavioral Health)](https://upwardbehavioralhealth.com/gaming-and-neurodivergence-why-video-games-are-a-haven-for-neurodivergent-minds)
- [ADHD and Video Game Hyperfixation: Understanding the Connection (Broadmoor Psych)](https://www.broadmoorpsych.com/post/adhd-and-video-game-hyperfixation-understanding-the-connection)
- [How Minecraft Helps Kids with ADHD, Autism, OCD (Level Up Wellness)](https://levelupwellnesshub.com/minecraft-therapy/)
- [Stardew Valley and Mental Health (Medium)](https://medium.com/@AlexiaGlasgow/stardew-valley-and-mental-health-165bee30f5f0)
- [Stardew Valley: Paradise for Gamers on the Spectrum? (Autism Forums)](https://www.autismforums.com/threads/stardew-valley-paradise-for-gamers-on-the-spectrum.39022/)
- [Social Cipher: SEL Curriculum and Game for Neurodivergent Youth](https://www.socialcipher.com/)
- [AI Gamification: Improving Neurodivergent Executive Function (EONSR)](https://eonsr.com/en/ai-gamification-a-new-frontier-for-improving-neurodivergent-executive-function/)
- [Serious Games for ADHD: How Gamification Supports Cognitive Training (PropelADHD)](https://www.propeladhd.com/blog/serious-games-for-adhd-how-gamification-supports-cognitive-training)
- [Understanding ADHD and Gaming: What the Research Says (Sprout in Motion)](https://sproutinmotion.com/adhd-screen-time-video-games/)
- [Complete Anxiety Relief Gaming Guide 2026 (OfZenAndComputing)](https://www.ofzenandcomputing.com/complete-anxiety-relief-gaming-guide/)
- [Cozy Video Games Proven to Reduce Stress and Anxiety (Skillsearch)](https://www.skillsearch.com/news/item/cozy-video-games)
- [How Gamification & Digital Tools Transform Learning for Neurodivergent Students (DyslexiaSite)](https://dyslexiasite.com/how-gamification-digital-tools-are-transforming-learning-for-neurodivergent-students/)
- [ADHD Gamification: Boosting Focus (ADHD Centre UK)](https://www.adhdcentre.co.uk/adhd-gamification-and-its-role-in-boosting-focus-and-learning/)
- [Board Games for ADHD: Finding Focus Through Strategic Play (Smoothie Wars)](https://www.smoothiewars.com/blog/board-games-adhd-focus-engagement-guide)
- [WCAG Benefits and Neurodiversity (WCAG.com)](https://www.wcag.com/blog/digital-accessibility-and-neurodiversity/)
- [Accessibility in Gaming: Designing Inclusive Play (Accesify)](https://www.accesify.io/blog/accessibility-in-gaming-inclusive-play/)

### Market Data

- [Gaming Market Size Report 2033 (MarketDataForecast)](https://www.marketdataforecast.com/market-reports/gaming-market)
- [Video Game Market Size Report 2030 (Grand View Research)](https://www.grandviewresearch.com/industry-analysis/video-game-market)
- [Gaming Report 2025 (Bain & Company)](https://www.bain.com/insights/topics/gaming-report/)
- [Video Games Industry Statistics 2026 (BayelsaWatch)](https://bayelsawatch.com/video-games-industry-statistics/)

### Educational / Dyscalculia Sources

- [Board Games That Help Dyscalculia Kids (Monster Math)](https://www.monstermath.app/blog/5-amazing-card-board-games-that-help-dyscalculia-kids-love-math-cm9831mwe001i10vo1xreyuyg)
- [Tactile Math Games for Dyscalculic Learners (Monster Math)](https://www.monstermath.app/blog/8-tactile-math-games-for-dyscalculic-learners)
- [Math Games for Dyscalculia (Study.com)](https://study.com/academy/lesson/math-games-for-dyscalculia-in-the-classroom.html)
- [Maths for Dyscalculia (dyscalculia.me)](https://www.dyscalculia.me/maths-for-dyscalculia)
- [Math Anxiety Solutions (dyscalculia.me)](https://www.dyscalculia.me/anxiety-math-kids)
- [Dyscalculia Games (dyscalculia.org)](https://www.dyscalculia.org/dyscalculia/games)
