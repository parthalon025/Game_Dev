# Godot 4 Audio Cookbook

**Date:** 2026-03-21
**Domain:** Game Development — Audio Systems
**Confidence:** High (sourced from official Godot docs, class references, and established community tutorials)
**Cynefin:** Complicated — well-documented patterns with multiple proven approaches

---

## Table of Contents

1. [AudioStreamPlayer Nodes](#1-audiostreamplayer-nodes)
2. [Audio Bus Architecture](#2-audio-bus-architecture)
3. [Audio Effects Reference](#3-audio-effects-reference)
4. [SFX Pooling Pattern](#4-sfx-pooling-pattern)
5. [AudioStreamRandomizer — Variation Without Repetition](#5-audiostreamrandomizer--variation-without-repetition)
6. [Music Manager Autoload](#6-music-manager-autoload)
7. [Crossfade Transitions](#7-crossfade-transitions)
8. [Adaptive Music System (4.3+)](#8-adaptive-music-system-43)
9. [Spatial Audio (3D)](#9-spatial-audio-3d)
10. [Area-Based Reverb Zones](#10-area-based-reverb-zones)
11. [Audio Import Settings](#11-audio-import-settings)
12. [Common Patterns and Best Practices](#12-common-patterns-and-best-practices)

---

## 1. AudioStreamPlayer Nodes

Godot 4 provides three AudioStreamPlayer node types, each serving a different spatial context. All three share a common API surface but differ in how they position sound.

### 1.1 AudioStreamPlayer (Non-Positional)

**Inherits:** Node < Object
**Use case:** UI sounds, background music, dialog, any sound that should play at uniform volume regardless of position.

**Properties:**

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `autoplay` | bool | `false` | If true, calls `play()` when entering the scene tree |
| `bus` | StringName | `"Master"` | Target audio bus. Falls back to Master if name doesn't exist at runtime |
| `max_polyphony` | int | `1` | Max simultaneous sounds. Calling `play()` beyond this cuts oldest sounds |
| `mix_target` | MixTarget | `0` (STEREO) | Speaker routing for surround setups |
| `pitch_scale` | float | `1.0` | Pitch/tempo multiplier. `2.0` = double pitch, `0.5` = half pitch |
| `playing` | bool | `false` | Whether audio is active. Setting is equivalent to play()/stop() |
| `stream` | AudioStream | null | The audio resource to play. Setting stops all current playback |
| `stream_paused` | bool | `false` | Pauses/resumes all sounds. Auto-changes when node pauses or exits tree |
| `volume_db` | float | `0.0` | Volume in decibels (offset of stream's volume) |
| `volume_linear` | float | — | Convenience property; converts to/from volume_db using db_to_linear() |
| `playback_type` | PlaybackType | `0` | Experimental. Forces playback type (relevant for Web exports) |

**Methods:**

| Method | Signature | Description |
|--------|-----------|-------------|
| `play()` | `play(from_position: float = 0.0)` | Plays from beginning or given position in seconds |
| `stop()` | `stop()` | Stops all sounds |
| `seek()` | `seek(to_position: float)` | Restarts sounds at given position. No-op if nothing playing |
| `get_playback_position()` | Returns `float` | Current position in seconds. Returns 0.0 if nothing playing |
| `get_stream_playback()` | Returns `AudioStreamPlayback` | Returns the latest playback object |
| `has_stream_playback()` | Returns `bool` | True if any sound is active (even if paused) |

**Signals:**

- `finished()` — Emitted when sound finishes without interruption. NOT emitted by `stop()` or when exiting tree. NOT emitted for looping audio.

**MixTarget Enum:**

| Value | Constant | Description |
|-------|----------|-------------|
| 0 | `MIX_TARGET_STEREO` | Audio plays on first channel (default) |
| 1 | `MIX_TARGET_SURROUND` | Audio plays on all surround channels |
| 2 | `MIX_TARGET_CENTER` | Audio plays on second channel (usually center) |

**Basic usage:**

```gdscript
# Play a sound effect
@onready var player := $AudioStreamPlayer

func play_sound(sound: AudioStream) -> void:
    player.stream = sound
    player.play()

# Play from a specific position
player.play(2.5)  # Start at 2.5 seconds

# Adjust volume (dB scale)
player.volume_db = -6.0  # Half volume

# Pause/resume
player.stream_paused = true
player.stream_paused = false

# Route to a specific bus
player.bus = "SFX"
```

### 1.2 AudioStreamPlayer2D (2D Positional)

**Inherits:** Node2D < CanvasItem < Node < Object
**Use case:** Sound effects in 2D games that should pan and attenuate based on position relative to the listener (camera).

Panning goes left when the source is left of screen, right when right of screen. Volume attenuates with distance.

Key differences from AudioStreamPlayer:
- Has `max_distance` property controlling audible range
- Has `attenuation` property controlling distance falloff curve
- Has `panning_strength` property
- Area2D nodes can redirect contained AudioStreamPlayer2D sounds to specific buses

### 1.3 AudioStreamPlayer3D (3D Positional)

**Inherits:** Node3D < Node < Object
**Use case:** Positional sound in 3D games — footsteps, ambient sources, environmental SFX.

Provides distance attenuation, directional emission, Doppler effect, and automatic low-pass filtering for distant sounds.

Full property reference in [Section 9: Spatial Audio](#9-spatial-audio-3d).

---

## 2. Audio Bus Architecture

### 2.1 Core Concepts

Audio buses are channels through which audio signals flow, analogous to a mixing console. Godot uses a **decibel (dB) scale**:

- 0 dB = maximum amplitude in digital audio (clipping threshold)
- Every -6 dB halves volume; every +6 dB doubles it
- Working range: -60 dB to 0 dB
- -80 dB is effectively silent
- Audio below -60 to -80 dB is considered inaudible

### 2.2 Bus Routing

- The leftmost bus is always **Master** — final output to speakers
- Non-master buses route audio **leftward** to a parent bus (avoids routing loops)
- Buses form a tree structure; any bus can target any bus to its left
- Stream players reference buses by **name** (StringName)
- If a bus is renamed, player references break and fall back to Master
- Bus rearrangement (moving/adding/removing) preserves references

### 2.3 Creating a Bus Layout

Standard game audio setup:

```
Master
├── Music        (background music, crossfade players)
├── SFX          (sound effects)
│   ├── Footsteps
│   └── Weapons
├── Voice        (dialog, voice-over)
├── Ambient      (environmental loops)
└── UI           (menu clicks, notifications)
```

**Steps in the Godot editor:**
1. Open the **Audio** tab at the bottom panel
2. Click **Add Bus** to create new buses
3. Name each bus (click the bus name to rename)
4. Set the **Send** dropdown to route to parent bus
5. Adjust volume with the bus fader

### 2.4 Bus Layout Resource

- Default layout auto-saves to `res://default_bus_layout.tres`
- Custom layouts can be saved/loaded as `AudioBusLayout` resources
- Load at runtime: `AudioServer.set_bus_layout(preload("res://my_layout.tres"))`

### 2.5 AudioServer API

The `AudioServer` singleton provides programmatic bus control:

```gdscript
# Get bus count and names
var count = AudioServer.bus_count
var name = AudioServer.get_bus_name(0)  # "Master"

# Find bus index by name
var idx = AudioServer.get_bus_index("SFX")

# Set volume (in dB)
AudioServer.set_bus_volume_db(idx, -6.0)

# Mute/unmute
AudioServer.set_bus_mute(idx, true)

# Solo a bus (only this bus audible)
AudioServer.set_bus_solo(idx, true)

# Add/remove effects
AudioServer.add_bus_effect(idx, AudioEffectReverb.new())
AudioServer.remove_bus_effect(idx, effect_index)

# Enable/disable specific effect
AudioServer.set_bus_effect_enabled(idx, effect_index, false)

# Read peak volume (for VU meters)
var peak_left = AudioServer.get_bus_peak_volume_left_db(idx, 0)
var peak_right = AudioServer.get_bus_peak_volume_right_db(idx, 0)
```

### 2.6 Volume Slider Pattern

```gdscript
# HSlider setup: min_value=0.0, max_value=1.0, step=0.01
# Converts linear slider to logarithmic dB

func _on_volume_slider_value_changed(value: float) -> void:
    var bus_idx = AudioServer.get_bus_index("Master")
    AudioServer.set_bus_volume_db(bus_idx, linear_to_db(value))

# Read current volume back to slider
func _ready() -> void:
    var bus_idx = AudioServer.get_bus_index("Master")
    $VolumeSlider.value = db_to_linear(AudioServer.get_bus_volume_db(bus_idx))
```

### 2.7 Automatic Bus Disabling

Godot detects when a bus has been silent for a few seconds and automatically disables it (including all effects) to save CPU. Disabled buses show a blue VU meter instead of red-green. No manual management needed.

---

## 3. Audio Effects Reference

Effects are added to buses and process all audio passing through. They are applied in order (top to bottom in the bus panel). Effects are NOT supported on Web platform when playback mode is Sample (the default).

**Recommended processing chain order:** EQ -> Compressor -> Reverb -> Limiter

### 3.1 Complete Effects List

#### Amplify
Changes signal volume. Setting too high causes digital clipping (crackles/pops).

#### BandLimitFilter / BandPassFilter
Resonant filters blocking frequencies around the Cutoff point. BandPass simulates sound through old telephone lines or megaphones. Modulating the BandPass frequency simulates a wah-wah pedal.

#### Capture
Copies audio frames into an internal buffer. Used for microphone capture or real-time network audio transmission.

#### Chorus
Duplicates a signal with slight timing and pitch alterations via LFO, then mixes back with original. Creates lush, wide sound. Works well on voices, instruments, or any source.

#### Compressor
Dynamic range compressor — attenuates signal when amplitude exceeds threshold. Key parameters:

| Parameter | Description |
|-----------|-------------|
| Threshold | Level above which compression activates |
| Ratio | Degree of attenuation (e.g., 4:1 means 4dB input = 1dB output above threshold) |
| Attack | How quickly compression engages (slower = punchier transients) |
| Release | How quickly compression releases |
| Gain | Post-compression makeup gain |
| Mix | Dry/wet blend |
| Sidechain | Use another bus's level for threshold detection |

**Common uses:**
- Master bus: compress before limiter for subtle loudness control
- Voice channels: even out level variations
- Sidechaining: duck music/SFX when voice plays (set sidechain to Voice bus)
- Punchy SFX: use slower attack to preserve transients

#### Delay
Duplicates signal with timed repeats and decaying volume. Simulates large acoustic spaces (canyons, halls). Complementary to reverb.

Parameters include tap controls (delay time, level, pan) for up to 2 taps, plus dry level and feedback amount.

#### Distortion
Three types:
- **Overdrive:** Guitar pedal / megaphone sound
- **Tan:** Alternative overdrive flavor
- **Bit Crushing:** Clamps amplitude — flat and crunchy

All add higher frequencies, helping sounds stand out in a mix.

#### EQ / EQ6 / EQ10 / EQ21
Frequency band equalizers with 6, 10, or 21 bands. Useful on Master bus to cut frequencies the target device can't reproduce (e.g., phone speakers can't reproduce low frequencies). EQ is the base class; EQ6/10/21 are concrete implementations.

Tip: Disable EQ when headphones are detected for best quality.

#### Filter (Base Class)
Abstract parent for all filter types. Do not use directly.

#### HardLimiter
Prevents signal from exceeding a dB threshold. Recommended as the final effect on the Master bus as a safety net against clipping. Replaces the older Limiter effect.

#### HighPassFilter
Cuts frequencies below the Cutoff frequency. Reduces bass content.

#### HighShelfFilter
Reduces all frequencies above the Cutoff frequency (gentler than HighPassFilter).

#### Limiter (Deprecated)
Old limiter — use HardLimiter instead. Reduces all samples by a fixed amount, which distorts the waveform.

#### LowPassFilter
Cuts frequencies above Cutoff, with optional resonance boost near cutoff. Simulates muffled sound — underwater, behind walls, or distant sources.

#### LowShelfFilter
Reduces all frequencies below the Cutoff frequency (gentler than HighPassFilter).

#### NotchFilter
Opposite of BandPassFilter. Removes a band of frequencies at the Cutoff frequency.

#### Panner
Adjusts stereo balance between left and right channels. Use headphones when configuring.

#### Phaser
De-phases two signal duplicates creating a sweeping, whooshing sound. Great for sci-fi effects or altered voices.

#### PitchShift
Adjusts pitch independently of speed. Creates unusually high or deep voices. Sounds unnatural when pushed too far.

#### Record
Records sound from a microphone.

#### Reverb
Simulates rooms of different sizes. Key parameters:

| Parameter | Description |
|-----------|-------------|
| Room Size | Size of the simulated room (larger = longer reverb tail) |
| Damping | High-frequency absorption (higher = more muffled reverb) |
| Spread | Stereo width of the reverb |
| Hipass | High-pass filter on reverb signal |
| Dry | Level of unprocessed signal |
| Wet | Level of processed (reverb) signal |
| Predelay | Delay before reverb onset (simulates room distance) |

Commonly output from Area3D nodes for zone-based reverb. Can also be applied globally for a "chamber" feel.

#### SpectrumAnalyzer
Does not alter audio. Provides frequency spectrum data for visualization. Add to a bus and use `get_magnitude_for_frequency_range()` to read spectrum data.

Demo: `godot-demo-projects/audio/spectrum`

#### StereoEnhance
Uses algorithms to enhance stereo width of a signal.

---

## 4. SFX Pooling Pattern

The object pool pattern avoids creating/destroying AudioStreamPlayer nodes at runtime. Pre-allocate a pool and reuse players as they finish.

### 4.1 Basic SFX Pool (Autoload)

```gdscript
# audio_manager.gd — Register as Autoload named "AudioManager"
extends Node

var num_players := 8
var bus := "SFX"

var available: Array[AudioStreamPlayer] = []
var queue: Array[AudioStream] = []


func _ready() -> void:
    for i in num_players:
        var player := AudioStreamPlayer.new()
        add_child(player)
        available.append(player)
        player.finished.connect(_on_stream_finished.bind(player))
        player.bus = bus


func _on_stream_finished(stream: AudioStreamPlayer) -> void:
    available.append(stream)


func play(sound: AudioStream) -> void:
    queue.append(sound)


func _process(_delta: float) -> void:
    if not queue.is_empty() and not available.is_empty():
        var player := available.pop_front() as AudioStreamPlayer
        player.stream = queue.pop_front()
        player.play()
```

**Usage from any script:**

```gdscript
var hit_sound := preload("res://audio/sfx/hit.wav")
AudioManager.play(hit_sound)
```

### 4.2 Enhanced SFX Pool with Volume and Pitch

```gdscript
extends Node

var num_players := 16
var bus := "SFX"
var available: Array[AudioStreamPlayer] = []

func _ready() -> void:
    for i in num_players:
        var player := AudioStreamPlayer.new()
        add_child(player)
        available.append(player)
        player.finished.connect(_on_stream_finished.bind(player))
        player.bus = bus

func _on_stream_finished(player: AudioStreamPlayer) -> void:
    player.pitch_scale = 1.0  # Reset pitch
    player.volume_db = 0.0    # Reset volume
    available.append(player)

func play_sound(sound: AudioStream, volume_db: float = 0.0, pitch: float = 1.0) -> void:
    if available.is_empty():
        push_warning("AudioManager: No available players")
        return
    var player := available.pop_front() as AudioStreamPlayer
    player.stream = sound
    player.volume_db = volume_db
    player.pitch_scale = pitch
    player.play()

func play_varied(sound: AudioStream, pitch_range: float = 0.1, vol_range: float = 1.0) -> void:
    var pitch := randf_range(1.0 - pitch_range, 1.0 + pitch_range)
    var vol := randf_range(-vol_range, vol_range)
    play_sound(sound, vol, pitch)
```

### 4.3 2D/3D Positional SFX Pool

For positional audio, instantiate AudioStreamPlayer2D/3D nodes at the source position:

```gdscript
# Play a one-shot positional sound at a world position
func play_sfx_at_position(sound: AudioStream, pos: Vector3, bus: String = "SFX") -> void:
    var player := AudioStreamPlayer3D.new()
    player.stream = sound
    player.bus = bus
    player.max_polyphony = 1
    add_child(player)
    player.global_position = pos
    player.play()
    player.finished.connect(player.queue_free)
```

---

## 5. AudioStreamRandomizer — Variation Without Repetition

`AudioStreamRandomizer` is Godot's built-in solution for SFX variation. It wraps a pool of audio streams and applies random pitch/volume shifting during playback.

### 5.1 Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `playback_mode` | PlaybackMode | `0` | How streams are selected |
| `random_pitch` | float | `1.0` | Max frequency multiplier. Range: `1/value` to `value`. `1.0` = no variation, `2.0` = half to double |
| `random_pitch_semitones` | float | `0.0` | Max pitch deviation in semitones. Setting also sets `random_pitch` |
| `random_volume_offset_db` | float | `0.0` | Max volume deviation in dB. `3.0` = range of -3dB to +3dB |
| `streams_count` | int | `0` | Number of streams in the pool |

### 5.2 PlaybackMode Enum

| Value | Constant | Description |
|-------|----------|-------------|
| 0 | `PLAYBACK_RANDOM_NO_REPEATS` | Random selection, avoids same stream twice in a row (default) |
| 1 | `PLAYBACK_RANDOM` | Purely random selection, repeats allowed |
| 2 | `PLAYBACK_SEQUENTIAL` | Plays streams in pool order |

### 5.3 Methods

| Method | Description |
|--------|-------------|
| `add_stream(index, stream, weight=1.0)` | Insert stream at index. Negative index = append |
| `remove_stream(index)` | Remove stream at index |
| `set_stream(index, stream)` | Replace stream at index |
| `get_stream(index)` | Get stream at index |
| `move_stream(from, to)` | Reorder streams |
| `set_stream_probability_weight(index, weight)` | Higher weight = more likely selection in random modes |
| `get_stream_probability_weight(index)` | Get weight at index |

### 5.4 Editor Setup

1. Select your AudioStreamPlayer node
2. In Inspector, click the Stream field -> "New AudioStreamRandomizer"
3. Click the stream field again to expand
4. Click "Add Stream" for each sound variant
5. Drag audio files from FileSystem to each Element's Stream field
6. Set `random_pitch` (e.g., `1.1` for subtle variation)
7. Set `random_volume_offset_db` (e.g., `2.0`)
8. Set `playback_mode` (usually `RANDOM_NO_REPEATS`)

### 5.5 GDScript Setup

```gdscript
func _ready() -> void:
    var randomizer := AudioStreamRandomizer.new()
    randomizer.playback_mode = AudioStreamRandomizer.PLAYBACK_RANDOM_NO_REPEATS
    randomizer.random_pitch = 1.15  # +/- ~15% pitch variation
    randomizer.random_volume_offset_db = 2.0  # +/- 2dB volume variation

    # Add sound variants
    randomizer.add_stream(-1, preload("res://audio/sfx/footstep_01.wav"))
    randomizer.add_stream(-1, preload("res://audio/sfx/footstep_02.wav"))
    randomizer.add_stream(-1, preload("res://audio/sfx/footstep_03.wav"))

    # Weight the first sound higher
    randomizer.set_stream_probability_weight(0, 2.0)

    $AudioStreamPlayer.stream = randomizer
```

### 5.6 When to Use

- **Footsteps** — 3-5 variants with pitch/volume randomization
- **Impacts/hits** — prevents "machine gun" repetition
- **UI clicks** — subtle pitch variation adds life
- **Gunshots** — multiple recordings with slight variations
- **Environmental ambience** — random bird calls, drips, creaks

---

## 6. Music Manager Autoload

A persistent autoload singleton handles background music across scene changes.

### 6.1 Why Autoload

When `get_tree().change_scene_to_file()` is called, all nodes in the current scene are freed — including any AudioStreamPlayers. An autoload node persists independently from the scene tree, ensuring uninterrupted music.

### 6.2 Simple Persistent Music Player

```gdscript
# background_music.gd — Autoload named "BackgroundMusic"
extends Node

@onready var player := AudioStreamPlayer.new()

func _ready() -> void:
    add_child(player)
    player.bus = "Music"

func play_music(track: AudioStream) -> void:
    if player.stream == track and player.playing:
        return  # Already playing this track
    player.stream = track
    player.play()

func stop_music() -> void:
    player.stop()
```

Register: **Project > Project Settings > Autoload** -> Browse to `background_music.tscn` or `.gd` -> Name: `BackgroundMusic`

### 6.3 Full Music Manager with Fade and Crossfade

```gdscript
# music_manager.gd — Autoload named "MusicManager"
extends Node

const MUTE_DB := -80.0
const DEFAULT_DB := 0.0
const FADE_TIME := 2.0

var current_player: AudioStreamPlayer

@onready var player_a: AudioStreamPlayer = AudioStreamPlayer.new()
@onready var player_b: AudioStreamPlayer = AudioStreamPlayer.new()

func _ready() -> void:
    add_child(player_a)
    add_child(player_b)
    player_a.bus = "Music"
    player_b.bus = "Music"
    current_player = player_a

func fade_in(track: AudioStream) -> void:
    current_player.stream = track
    current_player.volume_db = MUTE_DB
    current_player.play()
    var tween := create_tween().set_ease(Tween.EASE_OUT).set_trans(Tween.TRANS_EXPO)
    tween.tween_property(current_player, "volume_db", DEFAULT_DB, FADE_TIME)

func fade_out() -> void:
    var tween := create_tween().set_ease(Tween.EASE_IN).set_trans(Tween.TRANS_SINE)
    tween.tween_property(current_player, "volume_db", MUTE_DB, FADE_TIME)
    tween.tween_callback(current_player.stop)

func crossfade_to(track: AudioStream) -> void:
    # Fade out current
    var old_player := current_player
    var tween_out := create_tween().set_ease(Tween.EASE_IN).set_trans(Tween.TRANS_SINE)
    tween_out.tween_property(old_player, "volume_db", MUTE_DB, FADE_TIME)
    tween_out.tween_callback(old_player.stop)

    # Switch to other player and fade in
    current_player = player_b if current_player == player_a else player_a
    current_player.stream = track
    current_player.volume_db = MUTE_DB
    current_player.play()
    var tween_in := create_tween().set_ease(Tween.EASE_OUT).set_trans(Tween.TRANS_EXPO)
    tween_in.tween_property(current_player, "volume_db", DEFAULT_DB, FADE_TIME)

func stop_music() -> void:
    player_a.stop()
    player_b.stop()
```

**Usage:**

```gdscript
# From any scene
var village_music := preload("res://audio/music/village_theme.ogg")
var dungeon_music := preload("res://audio/music/dungeon_theme.ogg")

func _ready() -> void:
    MusicManager.fade_in(village_music)

func enter_dungeon() -> void:
    MusicManager.crossfade_to(dungeon_music)
```

### 6.4 Music Area Pattern (2D)

Trigger music changes when the player enters specific zones:

```gdscript
# music_area.gd — Attach to Area2D nodes
extends Area2D
class_name MusicArea

@export var track: AudioStream

func _on_body_entered(body: Node2D) -> void:
    if body is Player:
        if body.music_area_stack.is_empty():
            MusicManager.fade_in(track)
        else:
            MusicManager.crossfade_to(track)
        body.music_area_stack.append(self)

func _on_body_exited(body: Node2D) -> void:
    if body is Player:
        body.music_area_stack.erase(self)
        if not body.music_area_stack.is_empty():
            var last_track: AudioStream = body.music_area_stack[-1].track
            MusicManager.crossfade_to(last_track)
        else:
            MusicManager.fade_out()
```

The stack pattern handles nested overlapping areas correctly — exiting an inner zone falls back to the outer zone's track.

---

## 7. Crossfade Transitions

### 7.1 Tween-Based Crossfade (Recommended)

See the `crossfade_to()` method in [Section 6.3](#63-full-music-manager-with-fade-and-crossfade) above. Key points:

- Use **exponential ease-out** for fade-in (`TRANS_EXPO` + `EASE_OUT`)
- Use **sine ease-in** for fade-out (`TRANS_SINE` + `EASE_IN`)
- Audio volume follows a logarithmic scale, so linear interpolation will cause the music to fade out almost instantly — always use easing curves
- MUTE_DB of `-80.0` is effectively silent without actual zero (which can't be represented in dB)

### 7.2 AnimationPlayer-Based Crossfade

For more complex transitions, use AnimationPlayer:

**Node structure:**
```
BackgroundMusic (Node, Autoload)
├── Track1 (AudioStreamPlayer)
├── Track2 (AudioStreamPlayer)
└── AnimationPlayer
```

**Animation "FadeToTrack1":**
- Track1 volume_db: keyframe -80.0 at t=0, keyframe 0.0 at t=2.0 (ease-out curve)
- Track2 volume_db: keyframe 0.0 at t=0, keyframe -80.0 at t=2.0 (ease-in curve)
- Track2 playing: keyframe `false` at t=2.0

**Animation "FadeToTrack2":** Reverse of above.

```gdscript
extends Node

@onready var anim_player := $AnimationPlayer
@onready var track_1 := $Track1
@onready var track_2 := $Track2

func crossfade_to(audio_stream: AudioStream) -> void:
    if track_1.playing and track_2.playing:
        return  # Already crossfading

    if track_2.playing:
        track_1.stream = audio_stream
        track_1.play()
        anim_player.play("FadeToTrack1")
    else:
        track_2.stream = audio_stream
        track_2.play()
        anim_player.play("FadeToTrack2")
```

### 7.3 Choosing Between Approaches

| Approach | Best For | Complexity |
|----------|----------|------------|
| Tween | Simple fade in/out/cross | Low |
| AnimationPlayer | Complex multi-property transitions, visual editor | Medium |
| AudioStreamInteractive | Beat-synced transitions, adaptive music | High (built-in) |

---

## 8. Adaptive Music System (4.3+)

Godot 4.3 introduced three native stream types that provide functionality previously requiring middleware (FMOD, Wwise, CRI ADX2).

### 8.1 AudioStreamPlaylist

Plays sub-streams sequentially, like a playlist.

**Properties:**

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `fade_time` | float | `0.3` | Seconds of crossfade between tracks |
| `loop` | bool | `true` | Restart playlist after last track |
| `shuffle` | bool | `false` | Randomize track order |
| `stream_count` | int | `0` | Number of tracks (max: 64 `MAX_STREAMS`) |

**Methods:**
- `set_list_stream(stream_index, audio_stream)` — Assign track at index
- `get_list_stream(stream_index)` — Get track at index
- `get_bpm()` — Get BPM of current track

**Setup:**
1. AudioStreamPlayer -> Stream -> "New AudioStreamPlaylist"
2. Set stream_count to number of tracks
3. Assign audio files to each stream slot
4. Enable loop and/or shuffle as desired
5. Set fade_time for smooth transitions (0-1 seconds)

**Use case:** Background music variety — loop through 4-5 ambient tracks to prevent audio fatigue during long play sessions.

### 8.2 AudioStreamSynchronized (Vertical Layers)

Plays multiple audio streams simultaneously in perfect sync. Essential for the **vertical layers** adaptive music technique.

**Concept:** A music composition is divided into individual layers (drums, bass, melody, strings, percussion). Each layer is a separate audio file with identical length and tempo. Layers are enabled/disabled dynamically to match game state.

**Properties:**

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `stream_count` | int | `0` | Number of synchronized streams (max: 32 `MAX_STREAMS`) |

**Methods:**
- `set_sync_stream(stream_index, audio_stream)` — Assign stream at index
- `get_sync_stream(stream_index)` — Get stream at index
- `set_sync_stream_volume(stream_index, volume_db)` — Control layer volume
- `get_sync_stream_volume(stream_index)` — Get layer volume

**Setup:**
1. AudioStreamPlayer -> Stream -> "New AudioStreamSynchronized"
2. Set stream_count to number of layers
3. Assign each layer file (must be same length/tempo)
4. Enable looping on each source file in Import settings

**Runtime layer control:**

```gdscript
@onready var music_player := $AudioStreamPlayer

# Assuming layers: 0=drums, 1=bass, 2=melody, 3=strings
func set_intensity(level: int) -> void:
    var playback := music_player.get_stream_playback() as AudioStreamPlaybackSynchronized
    if not playback:
        return
    var stream := music_player.stream as AudioStreamSynchronized

    match level:
        0:  # Calm — drums only
            stream.set_sync_stream_volume(0, 0.0)
            stream.set_sync_stream_volume(1, -80.0)
            stream.set_sync_stream_volume(2, -80.0)
            stream.set_sync_stream_volume(3, -80.0)
        1:  # Exploration — drums + bass
            stream.set_sync_stream_volume(0, 0.0)
            stream.set_sync_stream_volume(1, 0.0)
            stream.set_sync_stream_volume(2, -80.0)
            stream.set_sync_stream_volume(3, -80.0)
        2:  # Alert — drums + bass + melody
            stream.set_sync_stream_volume(0, 0.0)
            stream.set_sync_stream_volume(1, 0.0)
            stream.set_sync_stream_volume(2, 0.0)
            stream.set_sync_stream_volume(3, -80.0)
        3:  # Combat — all layers
            stream.set_sync_stream_volume(0, 0.0)
            stream.set_sync_stream_volume(1, 0.0)
            stream.set_sync_stream_volume(2, 0.0)
            stream.set_sync_stream_volume(3, 0.0)
```

### 8.3 AudioStreamInteractive (State Machine Music)

The most powerful adaptive music tool. Manages multiple clips with intelligent, beat-synced transitions via a transition table.

**Properties:**
- `clip_count` (int, default 0) — Number of music clips
- `initial_clip` (int, default 0) — Which clip plays first

**TransitionFromTime Enum — When to leave current clip:**

| Value | Constant | Description |
|-------|----------|-------------|
| 0 | `TRANSITION_FROM_TIME_IMMEDIATE` | Transition instantly |
| 1 | `TRANSITION_FROM_TIME_NEXT_BEAT` | Wait for next beat boundary |
| 2 | `TRANSITION_FROM_TIME_NEXT_BAR` | Wait for next bar boundary |
| 3 | `TRANSITION_FROM_TIME_END` | Wait for clip to finish |

**TransitionToTime Enum — Where to start destination clip:**

| Value | Constant | Description |
|-------|----------|-------------|
| 0 | `TRANSITION_TO_TIME_SAME_POSITION` | Match playhead position (same length clips only) |
| 1 | `TRANSITION_TO_TIME_START` | Start from beginning |

**FadeMode Enum:**

| Value | Constant | Description |
|-------|----------|-------------|
| 0 | `FADE_DISABLED` | No fade |
| 1 | `FADE_IN` | Fade in next clip, current finishes naturally |
| 2 | `FADE_OUT` | Fade out current, next starts independently |
| 3 | `FADE_CROSS` | Crossfade between clips |
| 4 | `FADE_AUTOMATIC` | Engine picks best fade logic (recommended) |

**AutoAdvanceMode Enum:**

| Value | Constant | Description |
|-------|----------|-------------|
| 0 | `AUTO_ADVANCE_DISABLED` | No auto-advance (default) |
| 1 | `AUTO_ADVANCE_ENABLED` | Auto-advance to specified clip when current finishes |
| 2 | `AUTO_ADVANCE_RETURN_TO_HOLD` | Return to previously held clip |

**Key method — `add_transition()`:**

```gdscript
add_transition(
    from_clip: int,
    to_clip: int,
    from_time: TransitionFromTime,
    to_time: TransitionToTime,
    fade_mode: FadeMode,
    fade_beats: float,
    use_filler_clip: bool = false,  # Play a "stinger" during transition
    filler_clip: int = -1,
    hold_previous: bool = false     # With auto-advance, return to prev clip
)
```

### 8.4 AudioStreamInteractive Setup Workflow

**Step 1 — Prepare audio files:**
- Use OGG or MP3 (WAV doesn't support BPM metadata in Godot)
- In Import dock: enable Loop, set BPM, Beat Count, and Bar Beats (usually 4)
- Reimport each file after setting metadata

**Step 2 — Create the interactive stream:**
1. AudioStreamPlayer -> Stream -> "New AudioStreamInteractive"
2. Add clips (village theme, combat theme, victory sting, defeat sting)
3. Assign audio files to each clip's Stream property

**Step 3 — Configure transition table:**

Example for village/combat with win/lose stings:

| From | To | FromTime | ToTime | Fade |
|------|----|----------|--------|------|
| Village | Combat | NEXT_BAR | SAME_POSITION | AUTOMATIC |
| Combat | Village | NEXT_BAR | SAME_POSITION | AUTOMATIC |
| Village | Victory | NEXT_BEAT | START | AUTOMATIC |
| Village | Defeat | NEXT_BEAT | START | AUTOMATIC |
| Combat | Victory | NEXT_BEAT | START | AUTOMATIC |
| Combat | Defeat | NEXT_BEAT | START | AUTOMATIC |

Rationale: Background transitions use bar-aligned timing for musical smoothness. Win/lose stings use beat-aligned timing for responsive feedback.

**Step 4 — Trigger from code:**

```gdscript
@onready var music_player := $AudioStreamPlayer

func _ready() -> void:
    # The "switch_to_clip" parameter is exported — set via Inspector
    # or control via the AudioStreamPlaybackInteractive
    music_player.play()

func enter_combat() -> void:
    var playback := music_player.get_stream_playback() as AudioStreamPlaybackInteractive
    playback.switch_to_clip_by_name(&"Combat")

func exit_combat() -> void:
    var playback := music_player.get_stream_playback() as AudioStreamPlaybackInteractive
    playback.switch_to_clip_by_name(&"Village")

func win_encounter() -> void:
    var playback := music_player.get_stream_playback() as AudioStreamPlaybackInteractive
    playback.switch_to_clip_by_name(&"Victory")
```

### 8.5 Community Plugins

For projects needing features beyond the built-in system:

- **AdaptiSound** ([MrWalkmanDev/AdaptiSound](https://github.com/MrWalkmanDev/AdaptiSound)) — Complete Audio Manager for Godot 4.3 with interactive/adaptive music tools, BGM/BGS/BPM track types, and parallel layer control
- **AMP (Adaptive Music Player)** ([DatLycan/Godot-AMP](https://github.com/DatLycan/Godot-AMP)) — AdaptiveMusicPlayer and AudioStemPlayer nodes for stem-based adaptive music
- **meta_player** ([irmozius/meta_player](https://github.com/irmozius/meta_player)) — Adaptive music plugin for Godot 4.0

---

## 9. Spatial Audio (3D)

### 9.1 AudioStreamPlayer3D — Complete Reference

Plays audio with positional effects based on the relative position of the listener. Automatically applies distance attenuation, directional filtering, low-pass filtering for distance, and optional Doppler effect.

**Full Properties:**

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `area_mask` | int | `1` | Which Area3D layers affect this player for reverb/bus overrides |
| `attenuation_filter_cutoff_hz` | float | `5000.0` | Low-pass filter cutoff for distant sounds. Set to `20500` to disable |
| `attenuation_filter_db` | float | `-24.0` | How much the distance filter affects loudness |
| `attenuation_model` | AttenuationModel | `0` | Distance falloff curve |
| `autoplay` | bool | `false` | Play when added to scene tree |
| `bus` | StringName | `"Master"` | Target audio bus |
| `doppler_tracking` | DopplerTracking | `0` | Doppler effect mode |
| `emission_angle_degrees` | float | `45.0` | Cone angle for unattenuated reception |
| `emission_angle_enabled` | bool | `false` | Enable directional emission |
| `emission_angle_filter_attenuation_db` | float | `-12.0` | Attenuation outside emission cone |
| `max_db` | float | `3.0` | Absolute maximum volume (prevents clipping at close range) |
| `max_distance` | float | `0.0` | Beyond this, sound is silent. 0 = unlimited. Always linear regardless of model |
| `max_polyphony` | int | `1` | Max simultaneous sounds from this node |
| `panning_strength` | float | `1.0` | Multiplied with project 3D panning setting. 0=no panning, 1=full panning |
| `pitch_scale` | float | `1.0` | Pitch/tempo multiplier |
| `playing` | bool | `false` | Active playback state |
| `stream` | AudioStream | null | Audio resource to play |
| `stream_paused` | bool | `false` | Pause state |
| `unit_size` | float | `10.0` | Distance scaling factor. Higher = audible over larger distance |
| `volume_db` | float | `0.0` | Base volume before attenuation |
| `volume_linear` | float | — | Convenience accessor for volume_db |

### 9.2 Attenuation Models

| Value | Constant | Behavior |
|-------|----------|----------|
| 0 | `ATTENUATION_INVERSE_DISTANCE` | Linear falloff (default). Gradual, predictable |
| 1 | `ATTENUATION_INVERSE_SQUARE_DISTANCE` | Squared falloff. More realistic — loud up close, drops fast |
| 2 | `ATTENUATION_LOGARITHMIC` | Logarithmic falloff. Best approximation of real-world sound |
| 3 | `ATTENUATION_DISABLED` | No distance attenuation. Sound is still positional (panned). Combine with max_distance for clamped linear |

**Practical guidance:**
- `INVERSE_DISTANCE` (default): Good general-purpose, predictable for game designers
- `INVERSE_SQUARE_DISTANCE`: More realistic for outdoor environments
- `LOGARITHMIC`: Closest to real physics, good for immersive sims
- `DISABLED` + `max_distance`: Useful for ambient sound that should be equally loud within a radius

### 9.3 Doppler Effect

Simulates pitch shift from relative velocity between emitter and listener.

**DopplerTracking Enum:**

| Value | Constant | Description |
|-------|----------|-------------|
| 0 | `DOPPLER_TRACKING_DISABLED` | No Doppler (default) |
| 1 | `DOPPLER_TRACKING_IDLE_STEP` | Track during `_process()` frames |
| 2 | `DOPPLER_TRACKING_PHYSICS_STEP` | Track during `_physics_process()` frames |

**Setup:** Must be enabled on BOTH the AudioStreamPlayer3D AND the Camera3D/AudioListener3D. Choose `IDLE_STEP` for objects moved in `_process()`, `PHYSICS_STEP` for physics-driven objects.

### 9.4 Emission Angle (Directional Sound)

Simulates speakers, megaphones, or any directional sound source:

```gdscript
# Directional speaker — full volume in a 90-degree cone,
# attenuated by 12dB outside
@onready var speaker := $AudioStreamPlayer3D
speaker.emission_angle_enabled = true
speaker.emission_angle_degrees = 45.0  # Half-angle of the cone
speaker.emission_angle_filter_attenuation_db = -12.0
```

### 9.5 AudioListener3D

By default, the Camera3D acts as the audio listener. For decoupled control:

```gdscript
# Add AudioListener3D as child of your player character
# (not the camera, if camera has different behavior)
@onready var listener := $AudioListener3D

func _ready() -> void:
    listener.make_current()
```

### 9.6 Hiding Does Not Mute

Hiding an AudioStreamPlayer3D (setting `visible = false`) does NOT stop its audio. To mute:

```gdscript
# Proper muting
player_3d.volume_db = -100.0  # Effectively silent

# Or stop entirely
player_3d.stop()
```

---

## 10. Area-Based Reverb Zones

Area3D nodes can override audio bus routing and add reverb to 3D sounds that enter their space.

### 10.1 Setup Steps

1. **Create the reverb bus:**
   - In Audio tab, add a new bus (e.g., "CaveReverb")
   - Add AudioEffectReverb to the bus
   - Configure reverb parameters (room_size, damping, wet, dry, etc.)
   - Route to Master (or another parent bus)

2. **Create the Area3D zone:**
   - Add Area3D to your scene
   - Add CollisionShape3D child (defines the reverb zone boundaries)
   - Shape determines where the effect applies

3. **Configure Area3D audio properties:**

```gdscript
# In the Inspector, or via script:
@onready var cave_area := $CaveArea3D

func _ready() -> void:
    cave_area.audio_bus_override = true
    cave_area.audio_bus_name = "CaveReverb"

    cave_area.reverb_bus_enabled = true
    cave_area.reverb_bus_name = "CaveReverb"
    cave_area.reverb_bus_amount = 0.8        # 0.0-1.0, how much reverb
    cave_area.reverb_bus_uniformity = 0.5    # 0.0-1.0, reverb evenness across room
```

### 10.2 Reverb Bus Properties on Area3D

| Property | Type | Description |
|----------|------|-------------|
| `audio_bus_override` | bool | If true, override the audio bus for sounds in this area |
| `audio_bus_name` | StringName | Which bus to route sounds to |
| `reverb_bus_enabled` | bool | Enable reverb bus routing |
| `reverb_bus_name` | StringName | Which bus receives reverb (must have AudioEffectReverb) |
| `reverb_bus_amount` | float | How much of the signal goes to the reverb bus (0.0-1.0) |
| `reverb_bus_uniformity` | float | How evenly reverb is heard across the area. High = warehouse-like uniform reverb. Low = reverb intensity varies with distance to walls |

### 10.3 Practical Reverb Presets

```gdscript
# Cave — large, damp, echo-rich
func setup_cave_reverb(bus_idx: int) -> void:
    var reverb := AudioEffectReverb.new()
    reverb.room_size = 0.9
    reverb.damping = 0.3
    reverb.spread = 1.0
    reverb.dry = 0.6
    reverb.wet = 0.4
    reverb.predelay_msec = 30.0
    AudioServer.add_bus_effect(bus_idx, reverb)

# Bathroom — small, tiled, bright reflections
func setup_bathroom_reverb(bus_idx: int) -> void:
    var reverb := AudioEffectReverb.new()
    reverb.room_size = 0.3
    reverb.damping = 0.1
    reverb.spread = 0.5
    reverb.dry = 0.5
    reverb.wet = 0.5
    reverb.predelay_msec = 5.0
    AudioServer.add_bus_effect(bus_idx, reverb)

# Cathedral — vast, long decay
func setup_cathedral_reverb(bus_idx: int) -> void:
    var reverb := AudioEffectReverb.new()
    reverb.room_size = 1.0
    reverb.damping = 0.2
    reverb.spread = 1.0
    reverb.dry = 0.4
    reverb.wet = 0.6
    reverb.predelay_msec = 50.0
    AudioServer.add_bus_effect(bus_idx, reverb)
```

### 10.4 Nested Reverb Zones

A large cave area might apply strong reverb with long decay. A smaller, higher-priority Area3D inside it (e.g., a narrow tunnel) can divert some sound to a second reverb bus with shorter decay. This creates natural transitions as the player moves through connected spaces.

Priority is controlled by the Area3D's `priority` property — higher values take precedence when areas overlap.

### 10.5 Underwater Audio Effect

A common pattern using Area3D bus overrides:

```gdscript
# Setup:
# 1. Create "Underwater" bus with LowPassFilter (cutoff ~500Hz) + slight Reverb
# 2. Create Area3D with CollisionShape3D matching water volume

@onready var water_area := $WaterArea3D

func _ready() -> void:
    water_area.audio_bus_override = true
    water_area.audio_bus_name = "Underwater"
    water_area.reverb_bus_enabled = true
    water_area.reverb_bus_name = "Underwater"
    water_area.reverb_bus_amount = 0.7
    water_area.reverb_bus_uniformity = 0.9  # Water reverb is very uniform
```

### 10.6 Limitations

- Reverb zones are NOT supported on Web platform when playback mode is Sample (the default)
- Reverb only affects AudioStreamPlayer3D (not 2D or non-positional)
- No built-in transition blending between zones (the switch is instant)

---

## 11. Audio Import Settings

### 11.1 Format Selection Guide

| Format | File Size (1s, mono 44kHz) | CPU Cost | Best For |
|--------|---------------------------|----------|----------|
| WAV (PCM, uncompressed) | ~88 KB | Very low | Short SFX, many simultaneous sounds |
| WAV (IMA ADPCM) | ~22 KB | Very low | SFX where slight quality loss is acceptable |
| WAV (Quite OK Audio) | ~17 KB | Low | SFX — better quality than IMA ADPCM, slightly more CPU |
| MP3 (192 Kb/s, stereo) | ~24 KB | Medium | Mobile/web when CPU limited |
| OGG Vorbis (128 Kb/s, stereo) | ~16 KB | Higher | Music, speech, long ambient sounds |
| OGG Vorbis (96 Kb/s, stereo) | ~12 KB | Higher | Music where smaller size matters |

**Rule of thumb:**
- **WAV** for short, repetitive SFX (footsteps, gunshots, UI clicks)
- **OGG Vorbis** for music, speech, and long sound effects
- **MP3** for mobile/web where CPU is constrained (especially with many simultaneous compressed sounds)

### 11.2 WAV Import Options

| Option | Description |
|--------|-------------|
| **Force > 8 Bit** | Reduce to 8-bit. Not recommended — significant quality loss |
| **Force > Mono** | Convert stereo to mono. Halves file size. Good for most SFX |
| **Force > Max Rate** | Cap sample rate (e.g., 22050 for voice, 44100 for music). Reduces file size |
| **Edit > Trim** | Removes silence below -50dB from start/end (after normalization). 500-sample fade applied |
| **Edit > Normalize** | Adjusts peak volume to 0dB. Makes quiet recordings louder |
| **Edit > Loop Mode** | Detect from WAV / Disabled / Forward / Ping-Pong / Backward |
| **Loop Begin/End** | Sample positions for loop points (-1 = end of file) |
| **Compress > Mode** | PCM (uncompressed), IMA ADPCM, Quite OK Audio (default). QOA recommended for SFX |

### 11.3 OGG Vorbis & MP3 Import Options

| Option | Description |
|--------|-------------|
| **Loop** | Enable looping (the `finished` signal won't fire when looping) |
| **Loop Offset** | Where to return after reaching end (seconds from beginning). 0 = loop entire file |
| **BPM** | Beats per minute — required for AudioStreamInteractive transitions |
| **Beat Count** | Total beats in the file — required for interactive music |
| **Bar Beats** | Beats per bar (usually 4) — required for interactive music |

**Advanced Import Settings:** Double-click an OGG/MP3 in FileSystem dock to open the advanced editor with waveform preview, loop point editing, and BPM configuration.

**Important:** Unlike WAV, OGG/MP3 only support forward looping with a loop-begin point (no loop-end, no ping-pong/backward).

### 11.4 Optimization Tips

- No audible benefit to 24-bit audio in a game context
- No benefit to sample rates above 48 kHz unless slowing audio at runtime
- Most SFX can be converted to mono
- Voice can be reduced to 22 kHz sample rate (human voice rarely exceeds 11 kHz)
- Use real-time reverb via bus effects instead of baking reverb into SFX files — saves significant file size and allows runtime control
- Enable Trim to remove DAW-inserted silence (reduces latency and file size)

---

## 12. Common Patterns and Best Practices

### 12.1 Project Bus Layout Template

A production-ready bus layout for most games:

```
Master
├── Music         (background music — add Compressor for even levels)
├── SFX           (sound effects)
│   ├── Footsteps (optional sub-bus)
│   └── Weapons   (optional sub-bus)
├── Voice         (dialog — add Compressor for even levels)
├── Ambient       (environmental loops — add LowPassFilter for muffling)
├── UI            (menu clicks, notifications)
├── CaveReverb    (AudioEffectReverb — routed from Area3D zones)
└── Underwater    (LowPassFilter + Reverb — routed from Area3D zones)
```

Final Master bus chain: EQ6 -> Compressor -> HardLimiter

### 12.2 Volume Settings UI Pattern

```gdscript
# settings_menu.gd
extends Control

@onready var master_slider := $MasterSlider
@onready var music_slider := $MusicSlider
@onready var sfx_slider := $SFXSlider
@onready var voice_slider := $VoiceSlider

func _ready() -> void:
    _load_volumes()

func _load_volumes() -> void:
    master_slider.value = db_to_linear(
        AudioServer.get_bus_volume_db(AudioServer.get_bus_index("Master")))
    music_slider.value = db_to_linear(
        AudioServer.get_bus_volume_db(AudioServer.get_bus_index("Music")))
    sfx_slider.value = db_to_linear(
        AudioServer.get_bus_volume_db(AudioServer.get_bus_index("SFX")))
    voice_slider.value = db_to_linear(
        AudioServer.get_bus_volume_db(AudioServer.get_bus_index("Voice")))

func _on_master_slider_changed(value: float) -> void:
    AudioServer.set_bus_volume_db(
        AudioServer.get_bus_index("Master"), linear_to_db(value))

func _on_music_slider_changed(value: float) -> void:
    AudioServer.set_bus_volume_db(
        AudioServer.get_bus_index("Music"), linear_to_db(value))

func _on_sfx_slider_changed(value: float) -> void:
    AudioServer.set_bus_volume_db(
        AudioServer.get_bus_index("SFX"), linear_to_db(value))

func _on_voice_slider_changed(value: float) -> void:
    AudioServer.set_bus_volume_db(
        AudioServer.get_bus_index("Voice"), linear_to_db(value))

func _on_mute_toggled(pressed: bool) -> void:
    AudioServer.set_bus_mute(
        AudioServer.get_bus_index("Master"), pressed)
```

### 12.3 Sidechain Ducking (Music Under Dialog)

```gdscript
# Setup:
# 1. Add Compressor to Music bus
# 2. Set Compressor's Sidechain to "Voice"
# Now music automatically ducks when voice plays

# Compressor settings for sidechain ducking:
# Threshold: -20 dB
# Ratio: 4:1
# Attack: 10ms (fast to duck)
# Release: 200ms (smooth recovery)
```

### 12.4 One-Shot Sound Helper

```gdscript
# Utility function — play and forget
static func play_one_shot(parent: Node, sound: AudioStream,
        volume_db: float = 0.0, bus: String = "SFX") -> void:
    var player := AudioStreamPlayer.new()
    player.stream = sound
    player.volume_db = volume_db
    player.bus = bus
    parent.add_child(player)
    player.play()
    player.finished.connect(player.queue_free)
```

### 12.5 Audio Preloading

```gdscript
# Preload frequently used sounds to avoid hitches
class_name SFXLibrary

const JUMP := preload("res://audio/sfx/jump.wav")
const LAND := preload("res://audio/sfx/land.wav")
const HIT := preload("res://audio/sfx/hit.wav")
const COIN := preload("res://audio/sfx/coin.wav")
const DEATH := preload("res://audio/sfx/death.wav")

# Usage: AudioManager.play(SFXLibrary.JUMP)
```

### 12.6 Don't Bake Reverb Into SFX

From the official docs: audio files with baked-in reverb are significantly larger (2-10x) than dry versions. Use Godot's bus effects and Area3D reverb zones instead. This saves disk space, allows runtime control, and ensures correct trimming.

### 12.7 AudioStreamPolyphonic (Many Simultaneous Sounds)

For scenarios needing many overlapping sounds from a single player (e.g., particle effects each playing a sound):

```gdscript
var poly_stream := AudioStreamPolyphonic.new()
$AudioStreamPlayer.stream = poly_stream
$AudioStreamPlayer.play()

var playback := $AudioStreamPlayer.get_stream_playback() as AudioStreamPlaybackPolyphonic

# Play multiple sounds through one player
playback.play_stream(preload("res://audio/sfx/spark_01.wav"))
playback.play_stream(preload("res://audio/sfx/spark_02.wav"), 0.0, -3.0, 1.1)
```

### 12.8 Sync Gameplay with Audio

```gdscript
# Get accurate playback position
func get_accurate_position() -> float:
    return $AudioStreamPlayer.get_playback_position() + \
        AudioServer.get_time_since_last_mix()
```

The `get_playback_position()` method is only updated when the AudioServer mixes audio (not every frame). Adding `get_time_since_last_mix()` compensates for the gap.

---

## Sources

- [Audio Streams — Godot Engine Docs](https://docs.godotengine.org/en/stable/tutorials/audio/audio_streams.html)
- [Audio Buses — Godot Engine Docs](https://docs.godotengine.org/en/stable/tutorials/audio/audio_buses.html)
- [Audio Effects — Godot Engine Docs](https://docs.godotengine.org/en/stable/tutorials/audio/audio_effects.html)
- [Importing Audio Samples — Godot Engine Docs](https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_audio_samples.html)
- [AudioStreamPlayer Class Reference](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html)
- [AudioStreamPlayer3D Class Reference](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer3d.html)
- [AudioStreamRandomizer Class Reference](https://docs.godotengine.org/en/stable/classes/class_audiostreamrandomizer.html)
- [AudioStreamInteractive Class Reference](https://docs.godotengine.org/en/stable/classes/class_audiostreaminteractive.html)
- [AudioStreamPlaylist Class Reference](https://docs.godotengine.org/en/stable/classes/class_audiostreamplaylist.html)
- [AudioStreamSynchronized Class Reference](https://docs.godotengine.org/en/stable/classes/class_audiostreamsynchronized.html)
- [Audio Manager — Godot 4 Recipes (KidsCanCode)](https://kidscancode.org/godot_recipes/4.x/audio/audio_manager/index.html)
- [Basic Audio Manager in Godot 4 — GoTut](https://www.gotut.net/basic-audio-manager-in-godot-4/)
- [Persistent Background Music — GDQuest](https://www.gdquest.com/tutorial/godot/audio/background-music/)
- [Crossfade Background Music — GDQuest](https://www.gdquest.com/tutorial/godot/audio/background-music-transition/)
- [The New Music Features in Godot 4.3 — Blips.fm](https://blog.blips.fm/articles/the-new-music-features-in-godot-43-explained)
- [AdaptiSound — GitHub](https://github.com/MrWalkmanDev/AdaptiSound)
- [AMP (Adaptive Music Player) — Godot Asset Library](https://godotengine.org/asset-library/asset/1998)
- [AudioEffectReverb — Godot Engine Docs](https://docs.godotengine.org/en/stable/classes/class_audioeffectreverb.html)
- [Area3D Reverb Bus — Godot Forum](https://forum.godotengine.org/t/how-to-correctly-use-the-reverb-bus-feature-of-area3d-nodes/59105)
