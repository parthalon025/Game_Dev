# Deep Research: Rhythm & Music Game Design

**Date:** 2026-03-21
**Domain:** Game Development (Series #80)
**Scope:** Beat detection, note charting, input timing, BPM sync, UI patterns, major game mechanics, procedural generation, rhythm-action hybrids, accessibility, Godot implementation, FMOD integration

---

## Table of Contents

1. [Beat Detection and Audio Analysis](#1-beat-detection-and-audio-analysis)
2. [Note Chart Creation and File Formats](#2-note-chart-creation-and-file-formats)
3. [Input Timing and Hit Windows](#3-input-timing-and-hit-windows)
4. [BPM Sync and Audio Latency Compensation](#4-bpm-sync-and-audio-latency-compensation)
5. [Rhythm Game UI Patterns](#5-rhythm-game-ui-patterns)
6. [Popular Rhythm Game Mechanics](#6-popular-rhythm-game-mechanics)
7. [Procedural Rhythm Generation from Audio](#7-procedural-rhythm-generation-from-audio)
8. [Rhythm-Action Hybrids](#8-rhythm-action-hybrids)
9. [Rhythm Game Accessibility](#9-rhythm-game-accessibility)
10. [Godot Rhythm Game Implementation](#10-godot-rhythm-game-implementation)
11. [FMOD Beat Callbacks](#11-fmod-beat-callbacks)
12. [Sources](#12-sources)

---

## 1. Beat Detection and Audio Analysis

### 1.1 Onset Detection via Spectral Flux

Spectral flux is the dominant technique for onset detection in rhythm game contexts. The algorithm measures how the frequency spectrum of an audio signal changes between consecutive frames.

**Core Pipeline:**

1. **Windowed FFT** -- Divide the audio into overlapping windows (typically 1024 samples with a Hamming window at 44.1kHz). Apply the Short-Time Fourier Transform (STFT) to each window.
2. **Spectral Difference** -- For each frequency bin, compute the difference in magnitude between the current and previous frame. Only positive differences (increases in energy) are summed to produce the spectral flux value.
3. **Thresholding** -- Compare each spectral flux value against a running mean plus some number of standard deviations. Peaks above the threshold indicate onsets.
4. **Peak Picking** -- Select local maxima from the thresholded onset function to identify discrete note events.

The spectral flux method works because musical onsets (note attacks, drum hits) cause sudden increases in spectral energy across multiple frequency bins simultaneously. ([Giant Scam / Medium](https://medium.com/giant-scam/algorithmic-beat-mapping-in-unity-intro-d4c2c25d2f27))

### 1.2 Energy-Based Beat Detection

An alternative approach operates on energy in specific frequency bands rather than full-spectrum flux.

**Mathematical Framework (Parallelcube):**

- Energy per frame: `E = (1/n) * SUM(FFT[i])` where n is the number of bins in the target range
- History buffer: 43 samples covering 1 second (at 44100 Hz / 1024 window)
- Running average: `avg(H) = (1/43) * SUM(H[i])`
- Variance: `var(H) = (1/43) * SUM((H[i] - avg(H))^2)`
- Dynamic threshold: `threshold = -15 * var(H) + 1.55`
- Beat triggers when: `E > threshold * avg(H)`

**Target Frequency Bands:**

| Band | Frequency Range | Target Instrument |
|------|----------------|-------------------|
| Bass | 60-130 Hz | Kick drums |
| Low mid | 301-750 Hz | Snare drums |

The variance-based threshold is calibrated from two points: (0 variance, 1.55 threshold) and (0.02 variance, 1.25 threshold), allowing automatic adaptation to noisy genres. ([Parallelcube](https://www.parallelcube.com/2018/03/30/beat-detection-algorithm/))

### 1.3 Multi-Timescale Analysis

Research on deep learning-based chart generation uses multiple STFT window sizes simultaneously:

| Window Size | Duration (at 44.1kHz) | Captures |
|-------------|----------------------|----------|
| 1024 samples | ~23 ms | Pitch, timbre (low-level) |
| 2048 samples | ~46 ms | Melody fragments |
| 4096 samples | ~93 ms | Rhythm, melody (high-level) |

All windows use a 10ms stride. The multi-scale approach lets algorithms capture both transient attacks (short windows) and broader musical context (long windows). ([Springer / Liang & Li](https://link.springer.com/chapter/10.1007/978-3-030-34644-7_11))

### 1.4 Beat Tracking vs. Onset Detection

These are related but distinct problems:

- **Onset detection** finds where individual notes begin (local events)
- **Beat tracking** finds the regular pulse of the music (global periodicity)

Beat tracking typically builds on onset detection by applying autocorrelation or comb filters to the onset signal to estimate tempo, then uses the Viterbi algorithm or similar to place beats at regular intervals aligned with detected onsets. ([audioXpress](https://audioxpress.com/article/audio-processing-beat-tracking-explained), [Columbia / McFee](https://www.ee.columbia.edu/~dpwe/pubs/McFeeE14-beats.pdf))

---

## 2. Note Chart Creation and File Formats

### 2.1 StepMania .sm Format

The .sm format is the most widely adopted open chart format, used across StepMania, NotITG, and many derivative engines.

**Header Tags:**

```
#TITLE:Song Name;
#ARTIST:Artist Name;
#OFFSET:-0.046;          // Seconds before first beat
#BPMS:0.0=125.5,4.0=150.0;  // Beat=BPM pairs
#STOPS:4.25=0.120;       // Beat=Seconds pause pairs
```

**Note Data Structure:**

```
#NOTES:
     dance-single:        // Chart type (4-key)
     Description:         // Author/description
     Challenge:           // Difficulty name
     12:                  // Numeric difficulty rating
     0.5,0.5,0.5,0.5,0.5:  // Radar values
// Measure data follows, comma-separated
0001
0000
0000
1000
,    // Next measure
0010
0100
1000
0001
;    // End of chart
```

**Note Type Codes:**

| Code | Type |
|------|------|
| 0 | No note |
| 1 | Tap note |
| 2 | Hold head |
| 3 | Hold/roll tail |
| 4 | Roll head |
| M | Mine (avoid) |
| L | Lift note |
| F | Fake note (cosmetic) |

Measures support up to 192 divisions (48 per beat in 4/4 time), enabling precision at 4th, 8th, 12th, 16th, 24th, 32nd, 48th, 64th, and 192nd note subdivisions. The number of rows in a measure determines its subdivision -- 4 rows = quarter notes, 8 rows = eighth notes, etc. ([eve-ning.github.io](https://eve-ning.github.io/website-jekyll/vsrg/2020/05/18/the-stepmania-format.html), [StepMania Wiki](https://step-mania.fandom.com/wiki/.sm))

### 2.2 Beat Saber Map Format

Beat Saber uses JSON-based map files with three schema versions:

**v2 (Legacy):** Verbose field names (`_time`, `_lineIndex`, `_lineLayer`, `_type`, `_cutDirection`)

**v3 (1.20.0+):** Abbreviated names for faster parsing (`b` for beat, `x`/`y` for position)

**v4 (1.34.5+):** Manual compression strategy -- metadata stored in separate arrays with index references. Supports gzip compression.

**File Structure:**
- `Info.dat` -- Song metadata and file references
- Audio data file -- Processed audio information
- Beatmap file -- Note and obstacle collections
- Lightshow file (v4) -- Lighting event collections

Custom data fields (`customData`) allow mod-specific extensions like NoodleExtensions mapping. ([BSMG Wiki](https://bsmg.wiki/mapping/map-format.html))

### 2.3 Chart Editors

| Editor | Target Games | Key Feature |
|--------|-------------|-------------|
| Editor on Fire (EOF) | Clone Hero, YARG, Rocksmith, Rock Band | Multi-format export |
| Beatrice | Custom rhythm games | Simple timestamp editor |
| RhythmGE | Custom rhythm games | Developer-focused timestamp tool |
| MoonScraper | Clone Hero | Community standard for GH-style |
| ChroMapper | Beat Saber | Full 3D preview |

([EOF GitHub](https://github.com/raynebc/editor-on-fire), [Beatrice](https://alphros.itch.io/beatrice), [RhythmGE](https://github.com/MadL1me/RhythmGE))

---

## 3. Input Timing and Hit Windows

### 3.1 Judgment Systems

Rhythm games universally use tiered judgment systems where player accuracy is scored based on how close their input timing is to the ideal beat time.

**Common Judgment Tiers (best to worst):**

| Tier | Typical Name | Score Weight |
|------|-------------|-------------|
| 1 | Marvelous / Perfect+ | 100% |
| 2 | Perfect | 100% |
| 3 | Great | 50-80% |
| 4 | Good | 20-50% |
| 5 | Bad / Boo | 0-10% |
| 6 | Miss | 0% |

### 3.2 Timing Window Specifications by Game

**osu! (standard mode) -- Formula-based windows:**

The timing windows scale with Overall Difficulty (OD):
- 300 (Perfect): `+/- (78 - 6 * OD)` ms
- 100 (Good): `+/- (138 - 8 * OD)` ms
- 50 (Meh): `+/- (198 - 10 * OD)` ms

At OD 10 (hardest): 300 = +/-18ms, 100 = +/-58ms, 50 = +/-98ms
At OD 0 (easiest): 300 = +/-78ms, 100 = +/-138ms, 50 = +/-198ms

Modifiers scale these windows: HalfTime multiplies by 4/3, DoubleTime multiplies by 2/3. ([osu! wiki](https://osu.ppy.sh/wiki/en/Beatmap/Overall_difficulty))

**Competitive Arcade Games (approximate windows):**

| Game | Perfect Window | Notes |
|------|---------------|-------|
| DDR | +/-15ms (Marvelous) | 1 frame at 60fps |
| IIDX | +/-16ms (Just Great) | 2-frame limit |
| Cytus | +/-70ms | Mobile-optimized |
| Arcaea | +/-25ms | Mobile |
| Deemo | +/-50ms | Mobile |
| Dynamix | +/-59ms | Mobile |

([Native Audio Crash Course](https://exceed7.com/native-audio/rhythm-game-crash-course/index.html), [FFR Wiki](https://ffr.fandom.com/wiki/Timing_Window))

### 3.3 Frame-Based vs. Millisecond-Based Timing

Two paradigms exist:

**Frame-based (older arcade games):** Judgment happens in discrete frame intervals. FFR uses 7 frames for its entire hit window. IIDX uses frame boundaries. Disadvantage: accuracy depends on framerate.

**Millisecond-based (modern games):** Timing is calculated using high-resolution timers independent of framerate. Sega rhythm games (Chunithm, maimai) convert frame offsets to milliseconds internally. Advantage: consistent behavior across hardware. ([GekiChuMai article](https://listed.to/@donmai/41511/gekichumai-timing-windows-and-offsets))

### 3.4 Overlapping Window Resolution

When multiple notes have overlapping timing windows and a single input arrives, games must decide which note to credit. Common approaches:

- **Nearest note** -- Credit the note closest in time to the input
- **Latest possible** -- Credit the latest eligible note (FFR approach, makes dense patterns harder)
- **First uncredited** -- Credit the earliest note that hasn't been hit yet (prevents skipping)

---

## 4. BPM Sync and Audio Latency Compensation

### 4.1 The Three Latencies

Every rhythm game must account for three distinct latency sources:

| Latency Type | Source | Typical Range | Compensable? |
|-------------|--------|---------------|-------------|
| Audio output | DAC + speakers/headphones | 5-200ms | Yes (calibration) |
| Visual output | GPU + display pipeline | 1-50ms | Yes (calibration) |
| Input | Controller/touch → game thread | 1-30ms | Partially |

**Key insight:** Audio latency is usually the largest and most variable. Response sounds (hit/miss feedback) cannot be pre-calibrated because they would need to play before the input that triggers them. ([Native Audio Crash Course](https://exceed7.com/native-audio/rhythm-game-crash-course/index.html))

### 4.2 Platform-Specific Audio Latency

**Android -- The 10 Millisecond Problem:**

Android audio latency ranges from 35ms to 1000ms depending on hardware and OS version. Unity buffer size settings:

| Unity Setting | Buffer Samples | Approximate Latency |
|--------------|---------------|-------------------|
| Best Latency | 256 | ~6ms |
| Good Latency | 512 | ~12ms |
| Best Performance | 1024 | ~23ms |

Some devices (Huawei P20/Mate 20 series) cannot handle 256 or 512 sample buffers without underruns. ([Superpowered](https://superpowered.com/androidaudiopathlatency))

**iOS:** Generally consistent, low-latency audio with CoreAudio. Best Latency setting works reliably across most devices.

**Windows:** "Best Latency always results in unusable buffer size" -- WASAPI exclusive mode or ASIO bypass needed for professional-grade latency.

### 4.3 The Correct Synchronization Architecture

**Anti-pattern: Chasing the audio playhead.** Continuously reading `dspTime` or `AudioStreamPlayer.get_playback_position()` introduces jitter because the audio and main threads run asynchronously with different clock sources.

**Correct approach:**

1. Schedule audio playback at a known future `dspTime` (e.g., `AudioSource.PlayScheduled()` in Unity)
2. Maintain a local float timer incremented by `delta` each frame
3. Anchor the local timer to the scheduled start time
4. Base all gameplay logic (note positions, hit detection) on the local timer
5. Apply calibration offset to the local timer, not the audio

This produces smooth visual consistency. The audio may drift by a few milliseconds over a long song, but players perceive this as acceptable compared to per-frame jitter from audio polling. ([Native Audio Crash Course](https://exceed7.com/native-audio/rhythm-game-crash-course/index.html))

### 4.4 Calibration Systems

**Two-offset calibration (standard):**

- **Audio offset:** Compensates for delay between when audio is scheduled and when the player hears it
- **Input offset (often called "video offset"):** Compensates for delay between when the player presses a button and when the game registers it

**Calibration methods:**

| Method | Description | Pros | Cons |
|--------|-------------|------|------|
| Manual slider | Player adjusts ms offset | Precise for experienced players | Confusing for casual players |
| Tap calibration | Player taps along to a metronome; game measures deviation | Intuitive | Requires musical ability |
| Auto-calibration | Game adjusts offset based on in-game timing patterns | Seamless | Can be inaccurate |
| Leaky integrator | Gradually shifts beat window based on player's consistent early/late bias | Invisible to player | Can mask genuine mis-timing |

**BPM: Bullets Per Minute's approach:** Assumes users have under 80ms latency. Early shots are delayed to the next beat; late shots fire immediately. Players exceeding 80ms get auto-rhythm mode that holds shots until the next beat. ([Audiokinetic Blog](https://www.audiokinetic.com/en/blog/syncing-music-and-gameplay-in-bpm/))

### 4.5 Audio File Preparation

- Trim leading silence from audio files (check in Audacity)
- Audio with slow fade-in will feel laggy even when perfectly timed
- Use lossless formats (WAV/FLAC) for backing tracks to avoid codec decode latency
- On mobile, pre-decode compressed audio during loading rather than streaming

---

## 5. Rhythm Game UI Patterns

### 5.1 Note Highway Layouts

**Vertical Scrolling (DDR, Guitar Hero, osu!mania, FNF):**

Notes fall (or rise) along vertical lanes toward a receptor line. The receptor is typically at the bottom (notes fall down) or top (notes rise up, as in DDR's default). Advantages: natural reading direction, accommodates jackhammer patterns (rapid same-lane notes), supports wide aspect ratios.

**3D Perspective Highway (Guitar Hero, Beat Saber):**

Notes approach along a vanishing-point perspective, creating the illusion of depth. Guitar Hero's "note highway" is the canonical example. Beat Saber extends this to full 3D with notes existing in spatial positions the player physically reaches. Introduces readability challenges at far distances.

**Radial/Circular (maimai, Superbeat Xonic):**

Notes approach from or toward a circular perimeter. Advantages: leverages the entire screen, enables gradual difficulty progression through note positioning. Disadvantages: complicates simultaneous note recognition, harder to read multi-directional patterns.

**Grid (Jubeat, Pop'n Music):**

Notes appear on a 2D grid rather than scrolling. Players must watch the entire grid for appearing notes. Removes scrolling entirely, making pattern reading fundamentally different -- players process spatial position rather than temporal approach.

**Fluid Lane (Voez, Arcaea):**

Lanes dynamically appear, move, and disappear during gameplay. Creates visual artistry opportunities but increases cognitive load. Similar to "pouring latte art" -- the designer has full freedom over where notes emerge. ([Native Audio / Game Design](https://exceed7.com/native-audio/rhythm-game-crash-course/game-design-and-notecharting.html))

### 5.2 Visual Feedback Systems

**Judgment Display:** Text appears at the receptor (Perfect/Great/Good/Miss) with color coding. Common: gold for perfect, green for great, blue for good, red for miss.

**Combo Counter:** Running count of consecutive successful hits, prominently displayed. Resets on miss. Psychologically powerful motivator.

**Score/Accuracy:** Real-time score and/or accuracy percentage. Some games show letter grade (S/A/B/C/D) updating live.

**Health/Life Bar:** Fills on hits, drains on misses. Reaching zero = song failure. Some games (Hi-Fi Rush, Melatonin) make the health bar non-lethal for accessibility.

**Hit Timing Indicator:** A small bar or marker showing whether the hit was early or late relative to perfect. Helps players self-correct their timing offset.

### 5.3 Visual Design Principles for Readability

- **Color-coded beat snapping:** Different colors for 4th, 8th, 16th note subdivisions (DDR, StepMania). Enables reading ahead without counting.
- **Simultaneous note indicators:** Yellow highlight or connecting line for notes meant to be hit simultaneously.
- **Approach circles:** osu!'s signature mechanic -- a shrinking ring that converges on the note, providing timing information.
- **Warning indicators:** Pre-signals for upcoming complex patterns (SDVX knob warnings, air note indicators in Chunithm).
- **Pitch-position mapping:** Human cognition expects higher-frequency sounds to map to right/up positions. Breaking this convention works for variety but should be intentional.
- **Lane configuration:** Finger-to-lane mapping creates unequal difficulty. Ring/pinky fingers require more effort than index fingers, so outside lanes are inherently harder.

### 5.4 Dynamic Visual Elements

Games like SDVX, Ongeki, and Arcaea modify lane positions, shapes, and viewing perspectives mid-song. However, for touch-screen games, shifting control zones risks input confusion. Environmental visual changes tied to song progression enhance immersion but excessive effects cause fatigue rather than engagement. ([Native Audio / Game Design](https://exceed7.com/native-audio/rhythm-game-crash-course/game-design-and-notecharting.html))

---

## 6. Popular Rhythm Game Mechanics

### 6.1 Guitar Hero / Clone Hero

**Core Mechanic:** Fret + strum. Players hold colored fret buttons and press a strum bar in time with scrolling notes on a 3D highway.

**Note Types:**

| Type | Description |
|------|-------------|
| Standard gem | Hold fret + strum |
| HOPO (Hammer-On/Pull-Off) | Glowing gem; no strum needed if combo active |
| Sustain/hold | Hold fret after strum for duration |
| Open note | Strum without any fret (Clone Hero) |
| Tap note | Any fret/strum registers (Clone Hero) |

**Scoring:**
- Base: 50 points per note
- Multiplier: x1 (0-9 streak), x2 (10-19), x3 (20-29), x4 (30+)
- Star Power: Doubles current multiplier (max x8), earned by completing SP phrases
- Whammy bar on sustain SP notes generates additional SP meter

**Key Design Insight:** The two-step fret+strum mechanic simulates guitar playing. HOPOs add expressiveness by allowing fast passages without strumming every note, but require an active combo. ([Guitar Hero Wiki](https://guitarhero.neoseeker.com/wiki/Game_Mechanics), [WikiHero](https://guitarhero.fandom.com/wiki/Note_types))

### 6.2 Beat Saber

**Core Mechanic:** VR saber slashing. Players swing virtual lightsabers to cut approaching blocks in specified directions.

**Scoring per block (max 115):**

| Component | Max Points | Criteria |
|-----------|-----------|---------|
| Pre-swing angle | 70 | >100 degrees before contact |
| Post-swing angle | 30 | >60 degrees follow-through |
| Center accuracy | 15 | How close to block center |

**Note Types:**

| Type | Behavior |
|------|----------|
| Color note | Slash with correct saber in arrow direction |
| Dot note | Slash with correct saber in any direction |
| Bomb | Avoid contact |
| Wall/obstacle | Dodge physically |
| Arc | Visual guide between notes (no score) |
| Chain | Multi-segment with 20 pts per link |

**Combo Multiplier:** 1x (0-1), 2x (2-5), 4x (6-13), 8x (14+). Cut in half on miss/wrong direction/bomb hit. ([BSMG Wiki](https://bsmg.wiki/ranking-guide.html))

### 6.3 osu!

**Four Game Modes:**

| Mode | Mechanic | Input |
|------|----------|-------|
| osu!standard | Click/tap circles, drag sliders, spin spinners | Mouse/tablet |
| osu!taiko | Drum hits (red=center, blue=rim) | Keyboard |
| osu!catch | Catch falling fruit | Keyboard (left/right) |
| osu!mania | Falling notes in lanes (VSRG) | Keyboard |

**Approach Rate (AR):** Controls how quickly notes appear. Higher AR = less time to react.
**Circle Size (CS):** Controls hit circle size. Higher CS = smaller targets.
**Overall Difficulty (OD):** Controls timing window strictness (see Section 3.2).
**HP Drain:** Controls health bar loss rate on misses.

**Performance Points (PP):** The ranking metric. Accounts for star difficulty, accuracy, combo, mods, and pattern complexity. Not a simple score -- it evaluates player skill holistically. ([osu! wiki](https://osu.ppy.sh/wiki/en/Gameplay/Accuracy), [Wikipedia](https://en.wikipedia.org/wiki/Osu!))

### 6.4 Friday Night Funkin'

**Core Mechanic:** Call-and-response. Opponent sings a pattern (left strumline), player echoes (right strumline) using four directional inputs.

**Engine:** HaxeFlixel (Haxe language, cross-platform). Fully open-source, driving a massive modding community.

**Gameplay Elements:**
- Four arrow directions (left, down, up, right)
- Notes scroll from bottom to top
- Health bar: fills on accurate hits, drains on misses or when opponent hits well
- Win condition: survive the song without health reaching zero

**Modding Ecosystem:** The open-source nature allows complete engine modifications (Psych Engine, Codename Engine, FNF#). Custom characters, songs, mechanics, and even new engine rewrites are common. ([FNF Wiki](https://fridaynightfunkin.wiki.gg/wiki/Friday_Night_Funkin'), [FunkinCrew GitHub](https://github.com/FunkinCrew/Funkin))

### 6.5 Crypt of the NecroDancer

See Section 8.1 for detailed coverage as a rhythm-action hybrid.

---

## 7. Procedural Rhythm Generation from Audio

### 7.1 Classical Approaches (Audiosurf-Style)

Audiosurf pioneered algorithmic beat mapping where any audio file generates a playable level. The pipeline:

1. **Spectral analysis** -- Multi-band FFT to identify energy distribution over time
2. **Onset detection** -- Spectral flux with threshold to find note positions
3. **Tempo estimation** -- Autocorrelation or comb filters on onset signal
4. **Feature extraction** -- Map audio features to gameplay parameters (intensity to speed, frequency to lane position, etc.)
5. **Difficulty scaling** -- Reduce note density for easier difficulties

Running detection over multiple frequency ranges simultaneously allows the algorithm to distinguish instruments -- knowing which "instruments" have activity at different times enables better gameplay decisions than whole-spectrum analysis alone. ([Giant Scam / Medium](https://medium.com/giant-scam/algorithmic-beat-mapping-in-unity-intro-d4c2c25d2f27))

### 7.2 Deep Learning Approaches

**C-BLSTM Architecture (Liang & Li, 2019):**

Two-stage pipeline:
1. **Timestamp prediction** -- C-BLSTM model predicts onset times from multi-timescale STFT features
2. **Action type prediction** -- Second model classifies note types at each predicted timestamp

Key innovations:
- **Fuzzy labels** -- Instead of binary (note/no-note), labels have a Gaussian distribution around the true onset time. This handles the ambiguity of multiple valid charts per song.
- **Difficulty as input** -- The difficulty level is fed as a feature to the network, allowing a single model to generate charts at any requested difficulty.
- Improved F-Score from 0.8159 to 0.8430 on timestamp prediction.

([Springer / Liang & Li](https://link.springer.com/chapter/10.1007/978-3-030-34644-7_11), [HAL INRIA](https://inria.hal.science/hal-03652042/document))

**BeatLearning (Open Source):**

Uses modern transformer architectures with a tokenizer approach. Aims to create generalizable models that handle multiple game formats with tunable difficulty parameters. Represents the frontier of accessible procedural generation tools. ([BeatLearning GitHub](https://github.com/sedthh/BeatLearning))

**TaikoNation (2021):**

Focuses on patterning -- not just when notes occur but what patterns they form. Addresses the gap between onset-accurate but musically bland generated charts and human-crafted charts that consider flow, difficulty curves, and pattern vocabulary. ([arXiv](https://arxiv.org/pdf/2107.12506))

### 7.3 Hybrid Approaches

Music Information Retrieval (MIR) pipelines combine multiple techniques:

| Stage | Technique | Purpose |
|-------|-----------|---------|
| Onset detection | Spectral flux + peak picking | Note timing |
| Tempo detection | Autocorrelation + beat tracking | BPM and grid |
| Genre detection | ML classification | Style-appropriate patterns |
| Difficulty mapping | Feature analysis + scaling | Multi-level charts |

([IEEE Xplore](https://ieeexplore.ieee.org/document/9400133/))

---

## 8. Rhythm-Action Hybrids

### 8.1 Crypt of the NecroDancer -- Rhythm-Roguelike

**Core Design:** Every action (movement, attack, item use) must be performed on the beat. The dungeon is grid-based and turn-based, but turns are paced by the music.

**Beat Window -- 100% Leeway:**

Designer Ryan Clark initially used 20% leeway (~100ms at 120 BPM), matching traditional rhythm games. This caused frustration during combat because players who felt they were on-beat would get penalized. The solution: **100% leeway**, meaning any input that is closer to the intended beat than to an adjacent beat is accepted.

The game uses a **leaky integrator** for auto-calibration:
- Tracks player timing deviations during gameplay
- Gradually shifts effective beat positions to match player behavior
- Maximum drift: half a beat from the true position
- Prevents persistent "unfair" misses

**Enemy AI:**
- All enemies have deterministic movement patterns dictated by beat timing
- Skeletons dance before moving, slimes patrol in color-coded patterns
- Both player and enemies move simultaneously on each beat (revised after feedback from designer Matt Thorson)
- Player actions take priority in collision detection

**Design Philosophy:** "A rhythm game that goes to great lengths to require as little rhythm as possible." Challenge comes from tactical combat decisions, not rhythm precision. Maintaining combo multiplier incentivizes consistent beat-hitting but off-beat play is never fatal. ([Gamasutra / Game Developer](https://www.gamedeveloper.com/audio/game-design-deep-dive-finding-the-beat-in-i-crypt-of-the-necrodancer-i-))

### 8.2 BPM: Bullets Per Minute -- Rhythm-FPS

**The Cursed Problem:** Two conflicting promises -- "you shoot on the beat" and "bullets fire when you pull the trigger." These cannot both be true simultaneously.

**Solution:**
- Early shots: Delayed to the next beat (player sees bullet fire on-beat)
- Late shots: Fire immediately (players already expect delay)
- High-latency players (>80ms): Auto-rhythm mode holds shots until next beat
- All actions (reload, jump, dash, shoot) must happen on-beat for maximum effectiveness

**Audio Integration:** Uses Wwise (professional audio middleware) for precise beat synchronization. The soundtrack drives all gameplay timing. ([Audiokinetic Blog](https://www.audiokinetic.com/en/blog/syncing-music-and-gameplay-in-bpm/))

### 8.3 Hi-Fi Rush -- Rhythm-Action Brawler

**Design Approach:** Rhythm is rewarded but never required. Players can attack, dodge, and move freely. Attacking on-beat increases damage and triggers special combo animations, but off-beat attacks still connect.

The entire game world pulses to the music -- environmental objects, enemy movements, character walking animations. This makes rhythm feel emergent rather than imposed. (See Section 9 for accessibility details.)

### 8.4 Other Notable Hybrids

| Game | Genre Hybrid | Beat Constraint |
|------|-------------|----------------|
| Cadence of Hyrule | Rhythm + Zelda action-adventure | Optional beat mode |
| Metal: Hellsinger | Rhythm-FPS | Damage scales with accuracy |
| Melatonin | Rhythm + minigames | Pure rhythm, varied mechanics |
| Muse Dash | Rhythm + runner | Lane-based runner with beat hits |
| Soundfall | Rhythm + twin-stick shooter | Actions more effective on-beat |

---

## 9. Rhythm Game Accessibility

### 9.1 Core Accessibility Challenges

Rhythm games present unique accessibility barriers:

1. **Audio dependence** -- The primary information channel is sound, excluding deaf/HoH players
2. **Precise timing** -- Small hit windows exclude players with motor disabilities
3. **Visual complexity** -- Fast-scrolling notes can trigger photosensitivity or overwhelm cognitive processing
4. **Reaction speed** -- Higher difficulties require sub-100ms reaction times

### 9.2 Visual Alternatives to Audio

**Environmental pulsing (Cadence of Hyrule, Hi-Fi Rush):** Game world elements visually bounce/pulse to the beat. Enemies, objects, and backgrounds provide rhythm information without sound.

**On-screen metronome (Hi-Fi Rush):** Optional visual beat indicator at screen bottom. Pressing Select brings up a metronome visualization showing the current beat position.

**Companion visualizer (Hi-Fi Rush):** A robot cat character hovers near the player, pulsing with the beat. Customizable through accessibility settings.

**Approach circles (osu!):** Shrinking rings converge on the note at the moment it should be hit, providing purely visual timing information.

**Controller haptics (PS5 DualSense):** Adaptive triggers and haptic feedback that communicate beat timing through touch. Music "can be appreciated by deaf and hard-of-hearing players through rhythm and vibration." However, haptics should only supplement visual cues, never replace them. ([Morgan Baker / a11yTO](https://leahybaker.com/a11ytogaming2020/), [Access-Ability UK](https://access-ability.uk/2023/02/09/hi-fi-rush-and-audio-visual-rhythm-game-feedback/))

### 9.3 Timing Window Adjustments

| Feature | Implementation | Games |
|---------|--------------|-------|
| Adjustable hit windows | Wider timing tolerance at lower difficulties | Most rhythm games |
| No-fail mode | Health bar cannot reach zero | osu!, Beat Saber, Hi-Fi Rush |
| Auto-play/assist | Game hits notes automatically | Hi-Fi Rush, DDR |
| Slow mode | Reduce game speed by percentage | Celeste (Assist Mode), various |
| Practice mode | Loop sections at reduced speed | Guitar Hero, Clone Hero |
| Single-button mode | All inputs mapped to one button | Hi-Fi Rush |

### 9.4 Design Principles for Inclusive Rhythm Games

1. **Reward on-beat, don't punish off-beat** -- Hi-Fi Rush gives bonus damage for on-beat attacks but never requires it. This is the most impactful single accessibility decision.
2. **Layer multiple feedback channels** -- Visual + audio + haptic. Never rely on a single channel.
3. **Separate difficulty from timing strictness** -- Let players choose pattern complexity independently from timing window width.
4. **Provide calibration** -- Every rhythm game needs user-adjustable audio and input offset.
5. **Avoid cognitive overload from accessibility features** -- Closed captions, visual cues, and haptics simultaneously can be more overwhelming than the original problem. Let players toggle each independently.
6. **Consult with disabled players during development** -- "Include deaf and hard of hearing individuals during production to determine which accessibility features are essential."

([The Tacoma Ledger](https://thetacomaledger.com/2023/02/27/the-ingenious-accessibility-of-hi-fi-rush/), [Can I Play That](https://caniplaythat.com/2023/01/25/hi-fi-rush-drops-the-beat-and-an-accessibility-guide/))

---

## 10. Godot Rhythm Game Implementation

### 10.1 Audio Timing Architecture

**The core problem:** Godot's main thread and audio thread have separate clocks. Communication between them introduces a few milliseconds of delay. Additionally, Godot's audio system works in chunks -- sounds can only be played at ~15ms intervals (default chunk size).

**Correct time tracking:**

```gdscript
# DON'T: poll audio position every frame (introduces jitter)
var time = $AudioStreamPlayer.get_playback_position()

# DO: maintain your own timer anchored to audio start
var song_time: float = 0.0

func _process(delta):
    if playing:
        song_time += delta
```

**Compensating for output latency:**

```gdscript
# Get actual playback position accounting for output pipeline
var time = $AudioStreamPlayer.get_playback_position()
time += AudioServer.get_time_since_last_mix()
time -= AudioServer.get_output_latency()
```

This three-part calculation accounts for: where the audio stream thinks it is, how long since the last audio mix happened, and the hardware output latency. ([Godot Docs](https://docs.godotengine.org/en/stable/tutorials/audio/sync_with_audio.html))

### 10.2 Beat Tracking in GDScript

```gdscript
var bpm: float = 120.0
var beat_length: float  # seconds per beat
var last_beat: int = -1

func _ready():
    beat_length = 60.0 / bpm

func _process(delta):
    song_time += delta
    var current_beat = int(song_time / beat_length)
    if current_beat != last_beat:
        last_beat = current_beat
        emit_signal("beat", current_beat)
```

### 10.3 Scheduling Sounds Precisely

```gdscript
# Schedule a sound to play at the next audio mix boundary
func play_on_next_mix(player: AudioStreamPlayer):
    var time_to_mix = AudioServer.get_time_to_next_mix()
    # If the beat is very close, the sound will play on the next mix
    # This is the best precision Godot can offer (~15ms)
    player.play()
```

Scheduling sounds in the future is not natively supported in Godot (unlike Unity's `PlayScheduled`). The workaround is to call `play()` at the frame closest to the target time, accepting ~15ms variance from audio chunking. Higher framerates improve precision. ([Godot Docs](https://docs.godotengine.org/en/stable/tutorials/audio/sync_with_audio.html))

### 10.4 RhythmNotifier Addon (Godot 4)

The RhythmNotifier addon provides a node that emits rhythmic signals synchronized with an AudioStreamPlayer, accounting for output latency.

**Key API:**

```gdscript
@onready var r: RhythmNotifier = $RhythmNotifier

func _ready():
    # Emit every 4 beats (measure boundaries in 4/4)
    r.beats(4).connect(func(count):
        print("Measure %d" % (count + 1))
    )

    # Emit once at beat 8.5
    r.beats(0, false, 8.5).connect(func(_i):
        print("Beat eight and a half!")
    )

    # Lead-in beats before music starts
    r.beats(0, false, 4).connect(func(_i):
        r.audio_stream_player.play()
    , CONNECT_ONE_SHOT)
    r.running = true  # Start signaling without audio

    # Dynamic BPM changes
    r.bpm = 60
    r.beats(4).connect(func(count):
        if count == 4:
            r.bpm = 120  # Speed up after 4 measures
    )
```

**Features:**
- 0-indexed beats (musicians count from 1, addon counts from 0)
- Supports running without an AudioStreamPlayer (for lead-ins or non-musical rhythm)
- Handles pause, stop, seek operations on the audio player
- Dynamic BPM changes via property assignment
- `current_position` property for precise time queries

([RhythmNotifier GitHub](https://github.com/michaelgundlach/rhythm_notifier))

### 10.5 Godot 4.3+ Audio Features

New audio stream types relevant to rhythm games:

| Type | Purpose |
|------|---------|
| AudioStreamInteractive | State-machine-based music transitions |
| AudioStreamPlaylist | Sequential audio stream playback |
| AudioStreamSynchronized | Multiple streams playing in sync |

These enable adaptive music systems where gameplay state changes trigger musical transitions without breaking beat alignment. ([Godot Blog / blips.fm](https://blog.blips.fm/articles/the-new-music-features-in-godot-43-explained))

### 10.6 Note Spawning Pattern

```gdscript
# Note scene spawning based on chart data
var chart: Array  # [{beat: float, lane: int, type: String}, ...]
var scroll_speed: float = 400.0  # pixels per second
var look_ahead: float = 2.0  # seconds of notes visible
var next_note_index: int = 0

func _process(delta):
    song_time += delta
    var look_ahead_time = song_time + look_ahead

    # Spawn notes that will arrive within the look-ahead window
    while next_note_index < chart.size():
        var note_data = chart[next_note_index]
        var note_time = note_data.beat * beat_length
        if note_time <= look_ahead_time:
            spawn_note(note_data, note_time)
            next_note_index += 1
        else:
            break

func spawn_note(data: Dictionary, target_time: float):
    var note = NoteScene.instantiate()
    note.target_time = target_time
    note.lane = data.lane
    # Position based on time until arrival
    var time_until = target_time - song_time
    note.position.y = -time_until * scroll_speed
    add_child(note)
```

---

## 11. FMOD Beat Callbacks

### 11.1 Architecture Overview

FMOD provides beat and marker synchronization through its event callback system. Timeline callbacks are tied directly to the FMOD DSP clock, offering superior precision compared to frame-based polling.

**Two callback types for rhythm games:**

| Callback | Trigger | Data Available |
|----------|---------|---------------|
| `TIMELINE_BEAT` | Every musical beat | Beat number, BPM, time signature |
| `TIMELINE_MARKER` | At destination markers | Marker name (string) |

### 11.2 Setup and Configuration

**FMOD Studio side:**
1. Add Tempo Markers to the timeline (right-click > Add Tempo Marker) specifying BPM and time signature
2. Add Destination Markers at specific musical events (right-click > Add Destination Marker)
3. Markers can represent notes, section changes, or arbitrary gameplay triggers

**Unity/Engine side:**

```csharp
// Timeline info storage
class TimelineInfo {
    public int currentMusicBeat;
    public FMOD.StringWrapper lastMarker;
}

// Setup
void AssignBeatEvent(EventInstance instance) {
    TimelineInfo info = new TimelineInfo();
    GCHandle handle = GCHandle.Alloc(info);
    instance.setCallback(BeatEventCallback,
        EVENT_CALLBACK_TYPE.TIMELINE_BEAT |
        EVENT_CALLBACK_TYPE.TIMELINE_MARKER);
    instance.setUserData(GCHandle.ToIntPtr(handle));
}

// Callback (static, runs on audio thread)
[AOT.MonoPInvokeCallback(typeof(EVENT_CALLBACK))]
static FMOD.RESULT BeatEventCallback(
    EVENT_CALLBACK_TYPE type,
    IntPtr instancePtr,
    IntPtr parameterPtr) {

    // Unmarshal based on type
    if (type == EVENT_CALLBACK_TYPE.TIMELINE_BEAT) {
        var props = Marshal.PtrToStructure<TIMELINE_BEAT_PROPERTIES>(parameterPtr);
        // props.beat, props.bar, props.tempo, props.timesignatureupper/lower
    }
    else if (type == EVENT_CALLBACK_TYPE.TIMELINE_MARKER) {
        var props = Marshal.PtrToStructure<TIMELINE_MARKER_PROPERTIES>(parameterPtr);
        // props.name (string marker name)
    }
    return FMOD.RESULT.OK;
}
```

**FMOD 2.1+ Note:** The callback signature changed to use `IntPtr instancePtr` instead of direct instance references. ([Alessandro Fama](https://alessandrofama.com/tutorials/fmod/unity/beat-marker-system))

### 11.3 Why DSP Clock > Frame Polling

| Approach | Precision | Thread | Drift Risk |
|----------|-----------|--------|-----------|
| `Update()` polling | ~16ms (60fps) | Main | High -- frame variance |
| Timeline callbacks | Sub-ms (DSP clock) | Audio | Low -- hardware clock |
| `getTimelinePosition()` | ~1-5ms | Main (querying audio) | Medium -- cross-thread |

Timeline callbacks run on the audio thread and fire at the exact DSP sample when the beat occurs. Frame-based polling in `Update()` can be up to one frame late (16.67ms at 60fps). For rhythm games where judgment windows can be as tight as 15ms, this difference matters. ([FMOD Forums](https://qa.fmod.com/t/sync-actions-to-audio-in-a-rhythm-game/22135/4))

### 11.4 Advanced: Marker-Driven Gameplay (City of Beats Pattern)

City of Beats uses FMOD destination markers as the authoritative timeline for all gameplay events:

**Marker Types:**

| Marker | Triggers | Purpose |
|--------|----------|---------|
| A1 | Bass drum hits | Enemy movement |
| B1 | Snare hits | Enemy weapon fire |
| Numbered | Chord changes | Harmonic parameter for SFX |

**Harmonic System:** Rather than layered stems with fade transitions, numbered markers designate chord progressions. Sound effects (explosions, pickups) read the most recent harmony marker and set their pitch parameter accordingly, creating cohesive musical integration.

**Player Weapon as Instrument:** Each scale degree occupies a discrete parameter slot. Weapon melodies are numeric sequences. When the player fires, the engine checks the last repeater marker and triggers the corresponding note.

**Performance Optimization:** Initial implementation with thousands of markers in FMOD caused performance issues. Solution: offload regular/rhythmic sequences (melodies, harmony markers) to JSON files, keep only complex/irregular rhythms (drum hits, attack patterns) as FMOD markers. ([Nicholas Singer / City of Beats](https://www.nicholassinger.com/blog/city-of-beats-and-the-creation-of-musical-gameplay))

### 11.5 EasyRhythm (Open Source Unity Package)

An open-source Unity package built on FMOD specifically for rhythm game development, providing a higher-level API for beat tracking and music synchronization. Wraps FMOD's callback system in a more developer-friendly interface. ([Unity Discussions](https://discussions.unity.com/t/easyrhythm-for-fmod-open-source-unity-package/801928))

---

## 12. Sources

### Beat Detection and Audio Analysis
- [Algorithmic Beat Mapping in Unity (Giant Scam / Medium)](https://medium.com/giant-scam/algorithmic-beat-mapping-in-unity-intro-d4c2c25d2f27)
- [Beat Detection Algorithm (Parallelcube)](https://www.parallelcube.com/2018/03/30/beat-detection-algorithm/)
- [Audio Processing: Beat Tracking Explained (audioXpress)](https://audioxpress.com/article/audio-processing-beat-tracking-explained)
- [Better Beat Tracking Through Robust Onset Aggregation (McFee, Columbia)](https://www.ee.columbia.edu/~dpwe/pubs/McFeeE14-beats.pdf)
- [beat-detection GitHub Topic](https://github.com/topics/beat-detection)
- [BeatFinder (rzumer)](https://github.com/rzumer/BeatFinder)
- [Algorithmic Beat Mapping Unity (jesse-scam)](https://github.com/jesse-scam/algorithmic-beat-mapping-unity)

### Note Chart Creation and File Formats
- [StepMania .sm Format (eve-ning)](https://eve-ning.github.io/website-jekyll/vsrg/2020/05/18/the-stepmania-format.html)
- [StepMania Wiki .sm](https://step-mania.fandom.com/wiki/.sm)
- [Beat Saber Map Format (BSMG Wiki)](https://bsmg.wiki/mapping/map-format.html)
- [Editor on Fire (raynebc)](https://github.com/raynebc/editor-on-fire)
- [Beatrice (Alphros)](https://alphros.itch.io/beatrice)
- [RhythmGE (MadL1me)](https://github.com/MadL1me/RhythmGE)
- [BSMG Mapping Guide](https://bsmg.wiki/mapping/)

### Input Timing and Hit Windows
- [osu! Overall Difficulty (osu! wiki)](https://osu.ppy.sh/wiki/en/Beatmap/Overall_difficulty)
- [osu! Accuracy (osu! wiki)](https://osu.ppy.sh/wiki/en/Gameplay/Accuracy)
- [osu! Judgement System (osu! wiki)](https://osu.ppy.sh/wiki/en/Gameplay/Judgement/osu!)
- [osu!mania Judgement System (osu! wiki)](https://osu.ppy.sh/wiki/en/Gameplay/Judgement/osu!mania)
- [Timing Window (FFR Wiki)](https://ffr.fandom.com/wiki/Timing_Window)
- [GekiChuMai Timing Windows and Offsets](https://listed.to/@donmai/41511/gekichumai-timing-windows-and-offsets)
- [Rhythm Game Crash Course (Native Audio)](https://exceed7.com/native-audio/rhythm-game-crash-course/index.html)

### BPM Sync and Audio Latency
- [Rhythm Game Crash Course (Native Audio)](https://exceed7.com/native-audio/rhythm-game-crash-course/index.html)
- [Latency Calibration is Surprisingly Hard (Steam Guide)](https://steamcommunity.com/sharedfiles/filedetails/?id=3434111928)
- [Syncing Music and Gameplay in BPM (Audiokinetic)](https://www.audiokinetic.com/en/blog/syncing-music-and-gameplay-in-bpm/)
- [Android Audio Path Latency (Superpowered)](https://superpowered.com/androidaudiopathlatency)
- [Rhythm Quest Devlog 10 -- Latency Calibration](https://rhythmquestgame.com/devlog/10.html)
- [SonicSYNC Ultra-Low Latency (CRI Middleware)](https://blog.criware.com/index.php/2022/06/16/introducing-sonicsync-for-ultra-low-latency/)

### Rhythm Game UI
- [Game Design and Notecharting (Native Audio)](https://exceed7.com/native-audio/rhythm-game-crash-course/game-design-and-notecharting.html)

### Popular Rhythm Game Mechanics
- [Guitar Hero Game Mechanics (Neoseeker Wiki)](https://guitarhero.neoseeker.com/wiki/Game_Mechanics)
- [Guitar Hero Note Types (WikiHero)](https://guitarhero.fandom.com/wiki/Note_types)
- [Guitar Hero HOPO (WikiHero)](https://guitarhero.fandom.com/wiki/Hammer-ons_and_Pull-offs)
- [Beat Saber Ranking & Scoring Guide (BSMG Wiki)](https://bsmg.wiki/ranking-guide.html)
- [Beat Saber Scoring Guide (Steam)](https://steamcommunity.com/sharedfiles/filedetails/?id=2585074407)
- [osu! Wikipedia](https://en.wikipedia.org/wiki/Osu!)
- [Friday Night Funkin' Wiki](https://fridaynightfunkin.wiki.gg/wiki/Friday_Night_Funkin')
- [Funkin Source (GitHub)](https://github.com/FunkinCrew/Funkin)
- [FNF Mechanics (Funkipedia)](https://fridaynightfunking.fandom.com/wiki/Mechanics)

### Procedural Generation
- [Procedural Content Generation of Rhythm Games Using Deep Learning (Springer)](https://link.springer.com/chapter/10.1007/978-3-030-34644-7_11)
- [Procedural Content Generation of Rhythm Games (HAL INRIA)](https://inria.hal.science/hal-03652042/document)
- [BeatLearning (GitHub)](https://github.com/sedthh/BeatLearning)
- [TaikoNation: Patterning-focused Chart Generation (arXiv)](https://arxiv.org/pdf/2107.12506)
- [Automatic Beatmap Generation with MIR and ML (IEEE)](https://ieeexplore.ieee.org/document/9400133/)

### Rhythm-Action Hybrids
- [Game Design Deep Dive: Crypt of the NecroDancer (Game Developer)](https://www.gamedeveloper.com/audio/game-design-deep-dive-finding-the-beat-in-i-crypt-of-the-necrodancer-i-)
- [Crypt of the NecroDancer Sub-beat Mechanics (Fandom Wiki)](https://crypt-of-the-necrodancer.fandom.com/wiki/Sub-beat_Mechanics)
- [Crypt of the NecroDancer Wikipedia](https://en.wikipedia.org/wiki/Crypt_of_the_NecroDancer)

### Accessibility
- [Hi-Fi Rush Audio Visual Rhythm Game Feedback (Access-Ability UK)](https://access-ability.uk/2023/02/09/hi-fi-rush-and-audio-visual-rhythm-game-feedback/)
- [The Ingenious Accessibility of Hi-Fi RUSH (The Tacoma Ledger)](https://thetacomaledger.com/2023/02/27/the-ingenious-accessibility-of-hi-fi-rush/)
- [Hi-Fi Rush Accessibility Guide (Can I Play That)](https://caniplaythat.com/2023/01/25/hi-fi-rush-drops-the-beat-and-an-accessibility-guide/)
- [Deaf Accessibility Tools in Gaming (Morgan Baker / a11yTO)](https://leahybaker.com/a11ytogaming2020/)
- [Deaf Accessibility in Video Games (Morgan Baker)](https://leahybaker.com/deaf_access/)
- [Video Game Accessibility Best Practices (Accessibly)](https://accessiblyapp.com/blog/video-game-accessibility/)

### Godot Implementation
- [Sync Gameplay with Audio (Godot Docs)](https://docs.godotengine.org/en/stable/tutorials/audio/sync_with_audio.html)
- [RhythmNotifier Addon (GitHub)](https://github.com/michaelgundlach/rhythm_notifier)
- [RhythmNotifier (Godot Asset Library)](https://godotengine.org/asset-library/asset/3417)
- [Building a Rhythm Game in Godot Part 1 (Medium)](https://medium.com/@sergejmoor01/building-a-rhythm-game-in-godot-part-1-synchronizing-gameplay-with-music-258b0bcab458)
- [Building a Rhythm Game in Godot Part 2 (Medium)](https://medium.com/@sergejmoor01/building-a-rhythm-game-in-godot-part-2-highscore-and-user-inputs-89b4188e448e)
- [Sample Rhythm Game (TheDevRatt)](https://github.com/TheDevRatt/Rhythm-Game)
- [Beat Shooter Godot (v-pukman-gd)](https://github.com/v-pukman-gd/beat-shooter-godot)
- [Godot 4.3 Music Features (blips.fm)](https://blog.blips.fm/articles/the-new-music-features-in-godot-43-explained)
- [Godot Proposal: Synchronize Audio with BPM](https://github.com/godotengine/godot-proposals/issues/8937)

### FMOD Integration
- [Beat and Marker System with FMOD in Unity (Alessandro Fama)](https://alessandrofama.com/tutorials/fmod/unity/beat-marker-system)
- [Sync Actions to Audio in Rhythm Game (FMOD Forums)](https://qa.fmod.com/t/sync-actions-to-audio-in-a-rhythm-game/22135)
- [Timeline Callbacks for Rhythm Games (FMOD Forums)](https://qa.fmod.com/t/how-about-using-timeline-callbacks-for-rhythm-driven-game/17046)
- [Perfect Beat Tracking in Unity (FMOD Forums)](https://qa.fmod.com/t/perfect-beat-tracking-in-unity/18788)
- [GetTimelinePosition Accuracy (FMOD Forums)](https://qa.fmod.com/t/gettimelineposition-accuracy-for-rhythm-game/20202)
- [EasyRhythm for FMOD (Unity Discussions)](https://discussions.unity.com/t/easyrhythm-for-fmod-open-source-unity-package/801928)
- [City of Beats Musical Gameplay (Nicholas Singer)](https://www.nicholassinger.com/blog/city-of-beats-and-the-creation-of-musical-gameplay)
- [Syncing Game Events to Music (CMU Jam Session)](https://project-archives.etc.cmu.edu/2019/fall/jam-session/index.php/2019/12/06/synchronizing-game-events-to-music/)
