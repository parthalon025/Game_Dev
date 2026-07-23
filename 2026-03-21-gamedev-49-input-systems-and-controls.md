# Game Input Systems and Controls — Deep Research

**Date:** 2026-03-21
**Research ID:** gamedev-49
**Scope:** Input handling architecture, control schemes, buffering/forgiveness, accessibility, platform support, camera systems
**Confidence:** HIGH — synthesized from engine documentation, GDC talks, practitioner posts, academic research, and shipped game analyses

---

## Table of Contents

1. [Input System Architecture](#input-system-architecture)
2. [Input Buffering and Forgiveness](#input-buffering-and-forgiveness)
3. [Control Schemes by Genre](#control-schemes-by-genre)
4. [Gamepad Support](#gamepad-support)
5. [Keyboard and Mouse](#keyboard-and-mouse)
6. [Input Remapping](#input-remapping)
7. [Accessibility](#accessibility)
8. [Godot 4 Input System](#godot-4-input-system)
9. [Input Feel and Responsiveness](#input-feel-and-responsiveness)
10. [Camera as Input](#camera-as-input)
11. [Touch Input and Mobile](#touch-input-and-mobile)
12. [Sources](#sources)

---

## Input System Architecture

### The Three-Layer Pipeline

Every well-designed game input system follows a three-layer pipeline that decouples hardware from game logic:

**Layer 1 — Raw Input Gathering**
- Reads hardware state from the OS/platform API (keyboard scancodes, mouse deltas, gamepad axis values, touch coordinates)
- Normalizes ranged inputs (e.g., analog stick values to -1.0..1.0 range)
- Timestamps every input event for frame-accurate processing
- Platform-specific code lives here and nowhere else

**Layer 2 — Mapping / Context Layer**
- Examines active game contexts (menus, gameplay, cutscene, inventory) to determine which mappings apply
- Maps raw inputs to high-level semantic types:
  - **Actions** — single-fire events (cast spell, open door, jump). Pressing and holding should fire only once
  - **States** — continuous activities (running, shooting, crouching). True while held
  - **Ranges** — analog values (steering angle, throttle amount, camera orbit speed)
- Uses data-driven configuration (JSON, config files) so mappings can change without recompilation
- Handles input combination detection (Shift+Click, chord inputs)

**Layer 3 — Callback / Dispatch Layer**
- Packages actions, states, and ranges into an input event structure
- Dispatches to registered handlers via callback system or observer pattern
- Supports priority ordering so UI can consume events before gameplay
- Event consumption: once handled, an event stops propagating (prevents a menu click from also firing a weapon)

### Input Polling vs Event-Driven (Why Games Use Both)

Games universally use **both** models because each excels at different things:

**Polling (check every frame)**
- Best for continuous state queries: "Is the player holding the run button right now?"
- Simple to implement: `if Input.is_action_pressed("move_right")` in `_process()`
- Guarantees state is checked at a known point in the frame
- Risk: can miss very short inputs (a 20ms button press on a 33ms frame could be missed entirely)

**Event-driven (callback on change)**
- Best for discrete actions: "The player just pressed jump"
- Never misses inputs — events are queued between frames and processed in order
- More efficient — code only runs when input actually occurs
- Natural separation of concerns (subscribe to "jump_pressed" from any system)

**Practical pattern:** Use event-driven for actions (jump, attack, interact, menu select). Use polling for states (movement direction, aim angle, sprint held). Buffer events between frames so nothing is lost, then process them at a fixed point in the game loop.

**Frame timing consideration:** For fixed-timestep games, timestamp input events when they occur. During each game logic update, consume only the events that occurred up to the current logical time. This prevents input drift when the game loop runs at a different rate than the render loop.

### Input Abstraction Layer

The abstraction layer isolates game logic from platform-specific input APIs. This is what makes a game portable across PC, console, and mobile without rewriting gameplay code.

**Architecture pattern:**
```
[Hardware] → [Platform Input API] → [Abstraction Layer] → [Action Map] → [Game Systems]

Example:
  Xbox RT trigger (0.0-1.0)  ─┐
  PS5 R2 trigger (0.0-1.0)   ─┤→ "accelerate" (range: 0.0-1.0) → Vehicle.SetThrottle()
  Keyboard W (0 or 1)         ─┤
  Touch gas pedal (0.0-1.0)   ─┘
```

**Implementation strategies:**
1. **Build-system selection** — different source files per platform, selected at compile time. Simpler, but only one implementation available at runtime
2. **Factory pattern** — abstract interface with platform-specific implementations. All implementations available at runtime, switchable via settings. Better for hot-swapping between controller and keyboard

**Key design goals:**
- Performance: input processing must be fast enough to avoid contributing to input lag
- Extensibility: new input devices (VR controllers, flight sticks) plug in without modifying game code
- Data-driven: context maps and bindings loaded from config files, not hardcoded
- Debuggable: raw input values visible in debug overlays for tuning

### Frame-Accurate Input Capture

Where in the game loop input is sampled determines responsiveness:

```
[Gather Input] → [Update Game Logic] → [Render] → [Present to Display]
```

- **Sample input as late as possible** before the game logic update to minimize the time between physical input and game response
- **Never sample during rendering** — the frame being rendered is already "decided"
- In engines with separate `_process()` (render frame) and `_physics_process()` (fixed timestep), movement input in `_physics_process()` ensures deterministic behavior, while UI/camera input in `_process()` ensures visual smoothness
- Store input state in a snapshot that the game logic reads atomically — prevents tearing where half the systems see old input and half see new

### Input Priority and Conflict Resolution

When multiple inputs arrive simultaneously or target conflicting actions:

**SOCD (Simultaneous Opposite Cardinal Direction) resolution:**
- **Neutral** — Left + Right = no input (Tekken 7 approach)
- **Last input priority** — most recent direction wins, previous is suppressed (common in fighting games on HitBox controllers)
- **First input priority** — first pressed wins until released
- **Absolute priority** — one direction always wins (e.g., UNIST: Left always beats Right)

**Action priority systems:**
- UI input > gameplay input (clicking a menu button should not fire a weapon)
- Modal contexts: only the active context's bindings are processed
- When two gameplay actions share a button, assign explicit priority or use modifiers to disambiguate
- Simultaneous button detection: add a small buffer window (1-3 frames). If a second button arrives within the window, treat as simultaneous. If not, treat as single press

---

## Input Buffering and Forgiveness

These systems are what separate "responsive" controls from "janky" controls. They work by widening timing and positioning windows so that near-misses count in the player's favor.

### Input Buffering (Pre-Input)

**Concept:** Accept an input slightly before it would normally be valid, then execute it at the first valid moment.

**Jump buffer example:**
- Player presses Jump while still airborne, 6-10 frames before landing
- System stores the jump request with a timer
- When the character lands (grounded = true), the stored jump fires immediately
- Result: the player doesn't need frame-perfect timing to chain jumps on landing

**Implementation pattern:**
```
var jump_buffer_time = 0.1  # seconds (roughly 6 frames at 60fps)
var jump_buffer_timer = 0.0

func _process(delta):
    if Input.is_action_just_pressed("jump"):
        jump_buffer_timer = jump_buffer_time

    if jump_buffer_timer > 0:
        jump_buffer_timer -= delta
        if is_on_floor():
            perform_jump()
            jump_buffer_timer = 0.0
```

**Typical buffer windows:**
- Platformer jump: 6-10 frames (100-167ms at 60fps)
- Fighting game combo links: 3-8 frames (50-133ms)
- Action game attack chains: 8-15 frames (133-250ms)

### Coyote Time (Post-Input / Edge Forgiveness)

**Concept:** Allow an action for a short grace period after it would normally become invalid.

**Coyote time example:**
- Player runs off a platform edge
- For 3-8 frames after leaving the edge, the game still considers them "grounded"
- If they press Jump during this window, the jump executes
- Prevents the common frustration of "I pressed jump but nothing happened"

**Implementation pattern:**
```
var coyote_time = 0.08  # seconds (~5 frames at 60fps)
var coyote_timer = 0.0

func _physics_process(delta):
    if is_on_floor():
        coyote_timer = coyote_time
    else:
        coyote_timer -= delta

    if Input.is_action_just_pressed("jump") and coyote_timer > 0:
        perform_jump()
        coyote_timer = 0.0  # consume the coyote time
```

**Celeste's values (Maddy Thorson, gold standard):**
- Coyote time: 5 frames
- Jump buffer: active while button held before landing
- Corner correction: if player bonks head on a corner, game nudges them sideways around it
- Half-gravity at jump peak: when holding jump, gravity halves at the apex for better air control
- Lift momentum storage: jumping off a fast platform carries that platform's momentum for a few frames after the platform stops

### Fighting Game Command Buffers

Fighting game input systems are the most sophisticated command-matching systems in gaming.

**Numpad notation system:**
```
7 8 9       ↖ ↑ ↗
4 5 6   =   ← N →      (assumes character faces right)
1 2 3       ↙ ↓ ↘

Quarter Circle Forward + Punch = 236P (↓ ↘ → + P)
Dragon Punch / Shoryuken = 623P (→ ↓ ↘ + P)
Half Circle Back = 63214 (→ ↘ ↓ ↙ ←)
Charge move = [4]6P (hold ← then → + P)
```

**Command buffer architecture:**
- A circular buffer stores the last N frames of directional input (typically 30-60 frames)
- When a button is pressed, the system searches backward through the buffer for a matching motion pattern
- **Leniency:** non-matching intermediate inputs are ignored. If the buffer contains `2 2 3 5 6`, the system can still match `236` (quarter circle forward) by skipping the extra `2` and the neutral `5`
- **Priority:** longer/more complex commands match first. `236236P` (super) beats `236P` (special) when both patterns are present
- **Direction buffer windows:** each step in a motion has a time limit. If too many frames elapse between `2` and `3`, the motion resets
- Charge inputs track hold duration separately — the character must hold back (4) for a minimum number of frames (typically 30-60) before the forward+button (6+P) input completes the move

**Input leniency in practice:**
- Street Fighter allows generous windows (~8-12 frame gaps between directions)
- A "sloppy" quarter circle (2, 3, 6 with some 5s mixed in) still registers
- This is deliberate — without leniency, motions would be nearly impossible on digital pads

### Why Buffering Matters

Without these forgiveness systems:
- Players perceive controls as "broken" or "unresponsive" even when the system is technically correct
- Difficulty spikes from timing precision rather than from game design
- Speedrunners and competitive players are punished by hardware latency rather than skill
- The game feels "janky" compared to competitors that implement these systems

**Rule of thumb:** If the player's intent is clear (they obviously wanted to jump, they obviously tried that combo), the game should honor it. The forgiveness window should be invisible to the player — they should never notice the assist, only notice its absence.

---

## Control Schemes by Genre

### Platformer

**Core inputs:**
- Move (horizontal, potentially analog for speed zones)
- Jump (with variable height: short press = short hop, hold = full jump)
- Action/Attack (melee, projectile, or context-dependent)
- Dash/Dodge (directional air dash in modern platformers)

**Analog vs digital movement:**
- **Digital** (keyboard/d-pad): binary run/stop. Speed modulation via walk toggle or acceleration curves
- **Analog** (stick): gradual speed control. Common breakpoints: 0-20% = walk, 20-80% = jog, 80-100% = run
- Many games use analog input but snap to digital speed zones (Celeste snaps to walk or run with no in-between)

**Advanced input windows:**
- **Wall jump:** requires being pressed into wall + jump within a detection window. Some games require the player to push away from the wall simultaneously; others auto-push
- **Double jump:** consumes a "jump charge" in midair. Must track whether the first jump was ground-based or coyote-time-based to prevent triple jumps
- **Air dash:** typically one per airborne sequence, refreshed on landing. Direction either matches stick input or movement direction

**Speedrunning considerations:**
- Frame-perfect inputs must be achievable — if a trick requires 1-frame precision, the input system must reliably capture single-frame presses
- Input buffering helps but must not override intended "late" inputs
- Consistent frame timing (fixed timestep) is critical — variable frame rates create variable input windows

### Top-Down

**Twin-stick (move + aim independently):**
- Left stick: 360-degree movement
- Right stick: 360-degree aim/fire direction
- Fire on stick deflection (auto-fire) or right trigger (manual fire)
- Stick-to-direction conversion: `atan2(stick_y, stick_x)` after dead zone processing
- Movement and aiming are fully independent — player can strafe while aiming in any direction
- On keyboard/mouse: WASD movement + mouse aim (natural twin-stick equivalent)

**Point-and-click:**
- Mouse position = target, click = move/interact
- Pathfinding handles movement, not direct input
- Right-click for secondary actions (examine, use item)
- Camera is typically fixed or slowly panning

**8-directional vs free-angle:**
- **8-directional:** input snapped to cardinal and diagonal directions. Common in retro-style games. Keyboard-native
- **Free-angle:** full 360-degree movement from analog sticks. Requires dead zone processing to prevent drift

### Fighting Games

**Input notation (detailed):**
| Notation | Meaning | Common Move |
|----------|---------|-------------|
| 236 | Quarter Circle Forward (QCF) | Hadouken / Fireball |
| 214 | Quarter Circle Back (QCB) | Reverse special |
| 623 | Forward, Down, Down-Forward | Shoryuken / Dragon Punch |
| 63214 | Half Circle Back | Command grab |
| 41236 | Half Circle Forward | Some supers |
| 236236 | Double QCF | Super/Ultra |
| [4]6 | Charge Back, then Forward | Sonic Boom |
| [2]8 | Charge Down, then Up | Flash Kick |
| 360 | Full circle (63214789 or similar) | Zangief SPD |
| A+B | Simultaneous button press | Burst, Roman Cancel |

**Button combinations:**
- Light/Medium/Heavy + Punch/Kick in 6-button systems (Street Fighter)
- Light/Medium/Heavy/Special in 4-button systems (Guilty Gear)
- Unique attack buttons per character (Tekken: LP, RP, LK, RK)

**Input priority in fighting games:**
- More complex motions take priority over simpler ones sharing the same final input
- Negative edge: releasing a button can also trigger a move (advanced technique)
- Kara canceling: the startup frames of one move are canceled into another

### Strategy / RTS

**Mouse-driven selection and command:**
- Left-click: select unit. Shift+click: add to selection. Drag: box select
- Right-click: context-sensitive command (move, attack, gather, interact)
- Double-click: select all units of same type on screen

**Hotkey systems:**
- **Standard layout:** keys mapped to specific abilities/buildings, scattered across keyboard
- **Grid layout:** abilities mapped to a QWERTY grid pattern (Q/W/E/R, A/S/D/F, Z/X/C/V). Same position = same grid slot regardless of unit. Reduces memorization burden
- **TheCore:** optimized layout placing most-used commands on home row

**Control groups:**
- Ctrl+1-9: assign selected units to group
- 1-9: select group
- Double-tap number: select and center camera on group
- Tab: cycle through unit types within a group

**Camera controls:**
- **Pan:** arrow keys, WASD, edge scrolling (mouse at screen edge), middle-click drag
- **Zoom:** scroll wheel (continuous) or preset zoom levels
- **Rotate:** middle-click + drag, or Q/E keys
- **Minimap:** click to jump camera. Drag to pan
- **Camera bookmarks:** Ctrl+F1-F4 to save camera positions, F1-F4 to recall

### FPS (First Person Shooter)

**Mouse look:**
- Mouse delta → camera rotation. Horizontal = yaw, vertical = pitch
- **Raw input preferred** — bypasses OS mouse acceleration for 1:1 physical-to-screen mapping
- Sensitivity measured in cm/360 (distance to rotate 360 degrees). Competitive FPS: 20-50cm/360
- No mouse acceleration unless explicitly chosen by player
- Pitch clamping: prevent looking beyond straight up (+90) or straight down (-90)

**Aim assist types (controller/console):**
1. **Aim slowdown / sticky aim:** camera rotation speed reduces when crosshair passes over a valid target. Subtlest form
2. **Assisted tracking / rotational aim assist:** crosshair subtly follows target movement. Player still controls direction, but tracking is smoothed
3. **ADS snap / target snapping:** when aiming down sights, crosshair snaps to nearest enemy center mass. Most aggressive form
4. **Bullet magnetism:** shots that pass near a target are redirected to hit. Used in Halo. The crosshair doesn't move — the projectile does

**ADS (Aim Down Sights):**
- Toggle vs Hold is a mandatory player option
- ADS typically reduces sensitivity by 30-50% for precision
- Zoom level affects sensitivity scaling (higher zoom = lower effective sensitivity)

---

## Gamepad Support

### Controller Layouts

**Xbox (industry standard for PC):**
- A/B/X/Y face buttons, LB/RB bumpers, LT/RT triggers (analog 0.0-1.0)
- Left stick + click (L3), Right stick + click (R3)
- D-pad, Start/Menu, Back/View, Guide button
- Most PC games default to Xbox layout for gamepad prompts

**PlayStation differences:**
- Cross/Circle/Square/Triangle (cultural difference: Circle = confirm in Japan, Cross = confirm in West)
- L1/R1, L2/R2 (adaptive triggers on DualSense — programmable resistance)
- Touchpad (additional input surface — swipe gestures, clickable in zones)
- DualSense haptics: voice-coil actuators deliver precise vibration. Audio-based (channels 3-4 of controller's quad-channel audio device). Only works wired on PC, not Bluetooth
- Motion sensors (gyroscope + accelerometer) for gyro aiming

**Nintendo differences:**
- A/B reversed compared to Xbox (A is right, B is bottom)
- Joy-Con gyro controls (Splatoon's gyro aiming is considered gold standard)
- HD Rumble: linear resonant actuators with frequency/amplitude control
- Games must handle the mental model swap when showing button prompts

### Analog Stick Handling

**Dead zones — types and values:**

| Type | Description | Typical Range |
|------|-------------|---------------|
| **Axial** | Independent per-axis. Creates a cross-shaped dead zone. Simple but can feel weird diagonally | 0.1-0.25 |
| **Radial** | Circular dead zone based on distance from center. More natural feel, industry standard | 0.1-0.2 |
| **Scaled radial** | After dead zone, remap remaining range to 0.0-1.0 so the first detectable motion starts at 0, not at the dead zone threshold | 0.1-0.15 |

**Why scaled radial matters:** Without scaling, the first 15% of physical stick travel produces no output, then output jumps from 0 to 0.15. With scaling, the first output after the dead zone starts at 0.0 and ramps smoothly to 1.0, giving full speed range and smooth low-speed control.

```
# Scaled radial dead zone pseudocode
raw = Vector2(stick_x, stick_y)
magnitude = raw.length()
if magnitude < dead_zone:
    output = Vector2.ZERO
else:
    normalized = raw / magnitude
    scaled_magnitude = (magnitude - dead_zone) / (1.0 - dead_zone)
    output = normalized * scaled_magnitude
```

**Response curves:**

| Curve | Formula | Use Case |
|-------|---------|----------|
| **Linear** | `output = input` | 1:1 response. Good for menus, simple movement |
| **Quadratic** | `output = input^2` | More precision at low speeds, faster at extremes. Good for camera control |
| **Cubic** | `output = input^3` | Even more low-speed precision. Good for precise aiming |
| **S-curve** | Custom sigmoid | Slow start, fast middle, slow top. Racing games |
| **Custom** | Lookup table or bezier | Per-game tuning. Many competitive FPS games expose this |

**Outer dead zone:** Values above 0.95-0.98 are clamped to 1.0 to ensure the player can always reach full speed even with slight stick calibration imperfections.

### Trigger Handling

- Analog range: 0.0 (released) to 1.0 (fully depressed)
- Common threshold for "pressed": 0.3-0.5 (avoids accidental activations from resting finger weight)
- DualSense adaptive triggers can programmatically set resistance profiles: free, rigid, vibration zones, stepped resistance
- Racing games: trigger = throttle/brake with full analog range
- Shooters: trigger typically treated as binary (pressed/not pressed) with a low activation threshold for fast response

### Vibration and Haptics

**Traditional rumble (Xbox, older PS):**
- Two motors: large (low frequency) and small (high frequency)
- Control: motor speed (0.0-1.0) and duration
- Common patterns: constant rumble (driving), pulse (damage), escalating (charging), impact (explosion)

**DualSense haptics:**
- Voice-coil actuators in grips + smaller motors in triggers
- Can simulate textures: gravel, ice, metal, water
- Audio-driven: game sends audio waveform to haptic channel for precise tactile feedback
- Adaptive triggers: per-trigger resistance zones, trigger vibration
- Limitation: full haptics require USB connection on PC (Bluetooth falls back to basic rumble)

**HD Rumble (Nintendo Switch):**
- Linear resonant actuators with amplitude + frequency control
- Can simulate distinct sensations: ice cubes in a glass, ball rolling in a box
- Subtle enough for "silent" feedback in stealth gameplay

### Hot-Swapping and Device Detection

**What "hot-swap" means:** Player plugs in a controller mid-game, or unplugs one, and the game adapts without restarting.

**Implementation requirements:**
- Poll for connected devices each frame or subscribe to OS device-change events
- Track device IDs — a controller unplugged and re-plugged may get a new ID. Don't assume persistence
- Maintain last-used input type (keyboard, gamepad, touch) and switch UI prompts accordingly
- Grace period: when switching from gamepad to keyboard, wait a few frames to confirm intent before switching prompts (prevents flicker from accidental bumps)

**Common issues:**
- Some engines (older Unity) only detect controllers present at startup
- Reconnected controllers may be assigned different player indices
- Wireless controllers entering sleep mode trigger "disconnected" events

### Dynamic Button Prompt Switching

**Pattern:** Track the last input device that produced an event. When the device type changes (keyboard → gamepad, Xbox → PlayStation), update all on-screen prompts.

**Implementation:**
1. Maintain a `current_input_device` enum (Keyboard, Xbox, PlayStation, Nintendo, Touch)
2. On any input event, check the source device type
3. If it differs from `current_input_device`, emit a signal/event
4. All UI elements displaying button prompts subscribe to this signal and swap their icon sprites
5. Icon sets: at minimum, Xbox (ABXY), PlayStation (shapes), Keyboard (key labels). Nintendo if supporting Switch

**Assets:** Free icon packs available on OpenGameArt.org and itch.io covering 500-700+ icons across all major controller types, keyboard, and mouse. Typical resolution: 16x16 to 64x64 pixels.

---

## Keyboard and Mouse

### WASD + Mouse Standard

The de facto standard for PC gaming since Quake (1996):
- **W/A/S/D:** forward/left/back/right movement
- **Mouse:** look/aim direction
- **Left mouse button:** primary action (fire, interact)
- **Right mouse button:** secondary action (ADS, alt-fire, block)
- **Space:** jump
- **Shift:** sprint (hold or toggle)
- **Ctrl:** crouch (hold or toggle)
- **E/F:** interact
- **R:** reload
- **1-5 / scroll wheel:** weapon/item switching
- **Tab:** scoreboard/map
- **Escape:** menu/pause

### Key Rollover and Ghosting

**Ghosting:** When pressing multiple keys simultaneously, the keyboard's matrix wiring can cause phantom key registrations. This happens when three keys forming a rectangle on the circuit matrix are pressed — the fourth corner appears pressed even though it isn't.

**Rollover levels:**
- **2KRO:** Only 2 simultaneous keys reliably detected. Cheap keyboards
- **6KRO:** 6 simultaneous keys. USB HID standard. Adequate for most gaming
- **NKRO (N-Key Rollover):** Every key independently detected regardless of how many are pressed. Requires per-key scanning hardware. Standard on mechanical gaming keyboards

**Impact on game design:**
- Assume worst-case 6KRO when designing keyboard controls
- Avoid requiring 4+ simultaneous key presses for essential actions
- If the game requires complex simultaneous inputs (WASD + Shift + Space + E), ensure these specific key combinations don't ghost on common keyboard matrices
- Movement keys (WASD) + modifier (Shift) + action (Space) = 4 keys. This is safe on 6KRO

### Mouse Input

**Raw input vs OS-processed:**
- **OS-processed:** Mouse delta goes through OS pointer acceleration, pointer speed settings, and enhanced pointer precision. The same physical mouse movement produces different cursor distances depending on speed
- **Raw input:** Bypasses all OS processing. Same physical distance = same in-game rotation, every time. Essential for building consistent muscle memory
- Games should default to raw input and provide an option to disable it
- Windows API: `RAWINPUT` or `WM_INPUT` messages. Most engines abstract this

**Sensitivity and DPI:**
- DPI (dots per inch): hardware resolution of the mouse sensor. Higher DPI = more data points per inch of movement
- In-game sensitivity: multiplier applied to mouse delta. Combined with DPI, determines actual camera rotation speed
- Competitive standard: aim for cm/360 (centimeters of mouse movement for a full 360-degree turn)
- Professional FPS players typically use 800-1600 DPI with low in-game sensitivity (25-50cm/360)

**Scroll wheel:**
- Discrete notches: weapon switching, zoom levels, menu scrolling
- Smooth scroll (some mice): can be mapped to analog values (zoom speed)
- Click (middle mouse button): often used for special actions (ping, free-look toggle)

**Modifier keys:**
- Shift, Ctrl, Alt expand the effective keybind space without additional keys
- Modifier + click = secondary actions (Shift+click to queue commands in RTS)
- Avoid Alt as a primary modifier — Alt+Tab and Alt+F4 are OS-level shortcuts
- Consider allowing rebinding of modifiers themselves

---

## Input Remapping

### Why It's Mandatory

- **Accessibility:** Players with motor impairments need to move controls to positions they can reach
- **Preference:** Left-handed players, non-QWERTY keyboard users, players who learned on different default layouts
- **Regional keyboards:** AZERTY (French), QWERTZ (German) layouts change the physical position of standard keys
- **Hardware variety:** different controller brands, fight sticks, racing wheels, adaptive controllers all have different physical layouts
- **Platform expectations:** Microsoft, Sony, and Nintendo all include remapping in their certification requirements for published games

### Implementation Patterns

**Data structure:**
```
# Action map: action name → list of bound inputs
{
  "jump": [
    {"device": "keyboard", "key": "Space"},
    {"device": "gamepad", "button": "A"}
  ],
  "move_right": [
    {"device": "keyboard", "key": "D"},
    {"device": "gamepad", "axis": "left_stick_x", "direction": "positive"}
  ]
}
```

**Godot InputMap pattern:**
```gdscript
# Rebind at runtime
InputMap.action_erase_events("jump")
var new_event = InputEventKey.new()
new_event.keycode = KEY_W
InputMap.action_add_event("jump", new_event)
```

**Unity Input System pattern:**
```csharp
// Perform interactive rebind
var rebindOp = action.PerformInteractiveRebinding()
    .WithControlsExcluding("Mouse")
    .OnComplete(op => { op.Dispose(); SaveBindings(); })
    .Start();
```

### Conflict Detection

When the player binds an action to a key already used by another action:
1. **Warn and confirm:** "This key is already bound to Sprint. Replace?" with option to cancel
2. **Swap:** automatically move the displaced action to the key that was just freed
3. **Allow duplicates:** some games allow two actions on the same key (context-dependent actions)
4. **Block:** prevent the bind and display the conflict

### Persistence

- Save custom bindings to a local file (JSON, INI, or engine-specific format)
- Load on startup and apply before the first frame
- Provide "Reset to Defaults" option
- Store bindings per-profile if the game supports multiple user profiles
- Unity 1.1.0+ provides `SaveBindingOverridesAsJson()` / `LoadBindingOverridesFromJson()`

### UI Display

- Always show the current binding, not the default
- Use device-appropriate icons (keyboard key cap graphic vs gamepad button icon)
- Group by action category (Movement, Combat, UI, Vehicle)
- Show primary and alternate bindings for each action
- "Press any key..." prompt with timeout and cancel option

---

## Accessibility

### One-Handed Control Schemes

**Hardware solutions:**
- **Xbox Adaptive Controller (XAC):** large programmable buttons, 19 3.5mm jacks for external switches. Compatible with Xbox and PC. Microsoft's "Controller Assist" mode pairs XAC with a standard controller
- **PlayStation Access Controller:** circular modular design, swappable buttons and stick caps, 30 saveable profiles, per-button toggle/hold configuration
- **ByoWave Proteus Controller:** fully modular snap-and-play system, modules rearrange physically to fit any hand configuration, 100M+ possible combinations
- **Xbox Adaptive Joystick (2024):** one-handed joystick that works alongside XAC or standard gamepads

**Software solutions:**
- Map all essential controls to one side of the controller/keyboard
- Allow stick clicks (L3/R3) to be rebound to face buttons (clicking sticks requires grip strength)
- Auto-run / auto-sprint option
- Simplified control modes that reduce required simultaneous inputs

### Toggle vs Hold Options

Holding a button continuously requires greater motor ability than a single press. Games must offer separate toggle/hold options for:

| Action | Why Toggle Matters |
|--------|-------------------|
| Sprint | Holding L3 (stick click) while moving causes hand strain |
| Crouch | Holding Ctrl/B causes finger fatigue in long sessions |
| ADS (Aim Down Sights) | Right-click hold vs toggle is personal preference |
| Block/Shield | Extended hold during combat encounters |
| Grab/Carry | Object manipulation while navigating |

**Implementation:** Each action gets an independent "Toggle" / "Hold" setting in the options menu. Default should match genre conventions but must be changeable.

### Adjustable Timing Windows

- Expose input buffer duration as a slider (e.g., "Input Timing Forgiveness: Tight / Normal / Generous")
- Adjustable QTE timing windows
- Slow motion / time dilation options for reaction-heavy sequences
- Adjustable combo timing for fighting games

### Aim Assist Options

- Multiple levels (Off, Low, Medium, High, Auto-Aim)
- Separate toggles for Aim Slowdown and Target Snapping
- Adjustable aim assist strength slider
- Option to limit aim assist to single-player only

### Reduced Input Complexity Modes

- "Simple Controls" mode that maps complex combos to single buttons
- Auto-combo systems (press attack repeatedly for full combo chain)
- One-button special moves (direction + single button = special, no motion input required)
- Assist modes that automate secondary actions (auto-block, auto-dodge)

### Switch Scanning Input

**What it is:** A system that automatically cycles through available actions, highlighting each one. The player activates a single switch (button, sip-and-puff, blink sensor) when the desired action is highlighted.

**Scanning modes:**
- **Automatic scanning:** actions highlight sequentially on a timer. Player activates switch to select
- **Step scanning:** each switch activation advances to the next option. Second activation confirms
- **Group scanning:** actions grouped into categories. First select group, then individual action within group

**Switch types for gaming:**
- Push-button switches (hand, foot, head)
- Sip-and-puff (breath controlled)
- Proximity sensors (muscle twitch, eyebrow raise)
- Eye blink detection
- Pillow/cushion switches (body part pressure)

**Design considerations:**
- Scanning speed must be adjustable
- Frequently used actions should appear early in the scan order
- Visual highlighting must be high-contrast and large
- Audio cues for each scan position (for vision-impaired players)
- Allow customizing which actions appear in the scan set

### Eye Tracking Input

**Technology:** Cameras and infrared sensors track pupil position to determine gaze direction, translating it to screen coordinates.

**Gaming applications:**
- Gaze-to-aim: look at a target to aim, switch/button to fire
- Gaze-to-interact: look at objects to highlight, then confirm with any input
- Camera control: camera follows gaze direction for peripheral awareness
- Menu navigation: look at menu items to select

**Hybrid controls preferred:** Research shows players perform better with gaze + button input rather than pure gaze control. Gaze handles coarse targeting (aim/select), physical input handles confirmation (fire/interact).

**Hardware:** Tobii Eye Tracker (PC peripheral), PlayStation VR2 (built-in), Meta Quest Pro (built-in). Affordable consumer-grade trackers now available under $200.

### Voice Input

**Implementation approaches:**
- **OS-level:** Windows Speech Recognition, macOS Voice Control — maps voice commands to keyboard/mouse events. Works with any game
- **Third-party tools:** VoiceAttack, VoiceBot — user-configurable voice-to-action mapping with per-game profiles
- **Native integration:** game-built speech recognition for immersive commands (Skyrim's FUS RO DAH, Tom Clancy series squad commands)
- **Platform APIs:** Windows.Gaming.Input.Preview, Google Speech API, Azure Speech Services

**Challenges:**
- Latency: speech recognition processing adds 100-500ms delay. Not suitable for twitch reactions
- Accuracy: accents, background noise, similar-sounding commands reduce reliability
- Not a replacement for other input — best used for non-time-critical commands (inventory management, squad orders, accessibility navigation)

---

## Godot 4 Input System

### InputMap and Action Definitions

**Project Settings approach:**
- Project → Project Settings → Input Map tab
- Define action names (strings): "move_left", "jump", "attack"
- Assign one or more input events to each action (keyboard keys, mouse buttons, gamepad buttons/axes)
- Built-in dead zone configuration per action

**Runtime InputMap API:**
```gdscript
# Check if action exists
if not InputMap.has_action("special_attack"):
    # Add new action
    InputMap.add_action("special_attack")

    # Bind a key
    var key_event = InputEventKey.new()
    key_event.keycode = KEY_Q
    InputMap.action_add_event("special_attack", key_event)

    # Bind a gamepad button
    var joy_event = InputEventJoypadButton.new()
    joy_event.button_index = JOY_BUTTON_X
    InputMap.action_add_event("special_attack", joy_event)

# Remove specific binding
InputMap.action_erase_event("special_attack", key_event)

# Remove all bindings for an action
InputMap.action_erase_events("special_attack")
```

### Input Detection Methods

**`_input(event)` — First in priority chain:**
- Called for every input event
- First opportunity to handle and consume the event
- Use for: UI input, hotkeys that should work regardless of game state
- Call `get_viewport().set_input_as_handled()` to prevent further propagation

**`_unhandled_input(event)` — After UI processing:**
- Called only if the event was not consumed by `_input()` or by any Control node
- **Recommended for gameplay input** — ensures UI buttons don't also trigger game actions
- Use for: movement, combat, interaction

**`_unhandled_key_input(event)` — Keyboard-only unhandled:**
- Same as `_unhandled_input` but only receives keyboard events
- Use for: keyboard shortcuts that should not trigger during text input

**Processing order:**
```
Input event arrives
  → _input() on all nodes (tree order, UI nodes first)
  → If not handled: Control nodes process it (buttons, text fields)
  → If not handled: _unhandled_key_input() (keyboard events only)
  → If not handled: _unhandled_input() on all nodes
  → If not handled and Camera assigned: physics raycast for 3D picking
```

### Polling vs Event Methods

```gdscript
# Polling — check state each frame. Use for continuous state.
func _process(delta):
    if Input.is_action_pressed("move_right"):  # Held down?
        velocity.x = speed
    var aim_strength = Input.get_action_strength("aim")  # Analog value 0.0-1.0

# Event — fires once per state change. Use for discrete actions.
func _unhandled_input(event):
    if event.is_action_pressed("jump"):  # Just pressed this frame?
        jump()
    if event.is_action_released("attack"):  # Just released?
        release_charge_attack()
```

### `_process()` vs `_physics_process()` for Input

| Method | Timing | Use For |
|--------|--------|---------|
| `_process(delta)` | Every render frame (variable rate) | Camera movement, UI responsiveness, visual effects from input |
| `_physics_process(delta)` | Fixed timestep (default 60 Hz) | Player movement, physics-based input, collision-dependent actions |

**Critical rule:** Movement that interacts with physics (CharacterBody3D.move_and_slide()) must be in `_physics_process()`. Camera rotation can be in `_process()` for smoother visual response.

### Mouse and Cursor Management

```gdscript
# Capture mouse for FPS-style look
Input.set_mouse_mode(Input.MOUSE_MODE_CAPTURED)

# Show cursor for menus
Input.set_mouse_mode(Input.MOUSE_MODE_VISIBLE)

# Confined to window but visible
Input.set_mouse_mode(Input.MOUSE_MODE_CONFINED)

# Handle mouse motion
func _input(event):
    if event is InputEventMouseMotion:
        rotation.y -= event.relative.x * mouse_sensitivity
        rotation.x -= event.relative.y * mouse_sensitivity
        rotation.x = clamp(rotation.x, -PI/2, PI/2)
```

### Joypad Detection

```gdscript
# Get connected joypads
var joypads = Input.get_connected_joypads()

# React to connection changes
func _ready():
    Input.joy_connection_changed.connect(_on_joy_connection_changed)

func _on_joy_connection_changed(device_id: int, connected: bool):
    if connected:
        print("Controller %d connected: %s" % [device_id, Input.get_joy_name(device_id)])
    else:
        print("Controller %d disconnected" % device_id)
```

---

## Input Feel and Responsiveness

### The Input Latency Budget

Total latency from button press to visible response on screen:

```
[Input Device]  →  [USB/Wireless]  →  [OS Processing]  →  [Game Engine]  →  [Render]  →  [Display]
   1-8ms             1-8ms             0-15ms             0-16ms           0-16ms        1-10ms

Typical total: 20-80ms
Target for competitive games: <50ms total
Perceptible threshold: ~100ms (players notice above this)
```

**Breakdown by component:**
- **Input device:** USB polling rate. 1000Hz = 1ms. 125Hz (USB default) = 8ms. Gaming mice: 1000-8000Hz
- **Wireless overhead:** Bluetooth: 5-15ms. 2.4GHz wireless gaming: 1-4ms. Wired: 0ms
- **OS processing:** Mouse acceleration calculation, event queue processing. Raw input bypasses most of this
- **Game engine:** Input sampling to game logic completion. At 60fps, up to 16.7ms if input arrives just after the frame starts
- **Render pipeline:** GPU processes the frame. Pre-rendered frames add 1 frame of latency each (16.7ms at 60fps)
- **Display:** Panel processing time. Gaming monitors: 1-5ms. TVs: 5-50ms (use Game Mode to minimize)

### VSync and Its Impact

**The problem:** VSync synchronizes frame presentation with monitor refresh. If a frame is rendered too late for the current refresh cycle, it waits for the next one — adding up to 16.7ms latency at 60Hz.

**Pre-rendered frames (flip queue):**
- GPU drivers buffer 1-3 frames ahead for smooth pacing
- Each buffered frame adds one full frame of latency
- Default is often 3 frames = 50ms of latency at 60fps
- Setting max pre-rendered frames to 1 reduces this to ~17ms but may cause micro-stutter

**Solutions (best to worst):**
1. **NVIDIA Reflex / AMD Anti-Lag:** synchronizes game engine with GPU to minimize the render queue. Best-case: <10ms added latency
2. **Frame rate cap at (refresh - 3fps):** e.g., cap at 57fps on a 60Hz monitor. Prevents the GPU from ever submitting late, so VSync never adds a wait cycle. Combined with VSync ON, eliminates both tearing and the worst-case latency
3. **Variable Refresh Rate (G-Sync/FreeSync):** display adapts to the game's frame rate. Near-zero latency cost, no tearing
4. **VSync OFF:** lowest latency but causes screen tearing
5. **Triple buffering:** reduces worst-case VSync stall but adds 1 frame of latency on average

### Why 60fps Matters for Input

| Frame Rate | Frame Duration | Worst-Case Input Delay |
|------------|----------------|----------------------|
| 30 fps | 33.3ms | 33.3ms |
| 60 fps | 16.7ms | 16.7ms |
| 120 fps | 8.3ms | 8.3ms |
| 240 fps | 4.2ms | 4.2ms |

At 30fps, an input that arrives just after frame N's input sampling point won't be processed until frame N+1, which is 33ms later. At 120fps, that same worst case is only 8ms. This is why competitive players chase high frame rates even on 60Hz monitors — the *input sampling* rate matters, not just the visual smoothness.

### Frame-Perfect Techniques

For competitive and speedrunning contexts:
- **Fixed timestep** is mandatory — variable delta between input and processing creates inconsistent windows
- **Input recording/playback** (TAS tools) must capture inputs at the physics tick level, not the render frame level
- **Rollback netcode** (fighting games): the game predicts the opponent's input, renders immediately, then corrects if the prediction was wrong. This hides network latency from the local player's input experience
- **Input delay netcode** (alternative): both players' inputs are delayed by N frames so they arrive synchronized. Simpler but adds perceptible latency (3-5 frames typical)

---

## Camera as Input

The camera is not just a passive viewer — it is an input system. Camera behavior directly determines how responsive, comfortable, and readable the game feels.

### Third-Person Camera

**Orbit camera (manual control):**
- Right stick rotits camera around the player character
- Horizontal orbit: full 360 degrees
- Vertical orbit: clamped to prevent going underground or directly overhead (typically -30 to +60 degrees from horizontal)
- Distance: adjustable via zoom or fixed based on game state
- Spring arm: connects camera to character with a spring that smoothly adjusts length when obstructed

**Follow camera (automatic):**
- Camera follows behind the character's facing direction
- Smooth interpolation (lerp) prevents jarring snaps when the character turns
- Speed-dependent distance: camera pulls back at higher speeds for better visibility
- Combat lock-on: camera centers between player and target enemy

**Collision avoidance:**
- **Raycast method:** cast ray from character to desired camera position. If it hits geometry, place camera at the hit point (plus small offset toward character)
- **Spherecast method:** cast a sphere instead of a ray. More robust — prevents near-plane clipping against thin walls
- **Spring arm (Godot/Unity):** built-in collision detection that shortens the camera arm when obstructed. Smoothly extends back when clear
- **Transparency method:** when camera would be inside geometry, make the obstructing object transparent instead of moving the camera
- Never let the camera end up inside a wall — this causes visual artifacts and complete loss of spatial awareness

### First-Person Camera

**Mouse look:**
- Yaw (horizontal): unrestricted rotation
- Pitch (vertical): clamped to +-89 degrees (never quite 90 to avoid gimbal lock)
- Sensitivity must be player-adjustable (slider with numeric display)
- Separate horizontal and vertical sensitivity options for advanced users

**View effects driven by game state:**
- **Head bob:** sinusoidal camera oscillation while walking. Amplitude and frequency match movement speed. Must be toggleable (motion sickness)
- **View punch:** camera kicks upward when firing a weapon, then returns. Magnitude proportional to weapon recoil. Reticle follows or stays centered depending on design
- **Flinch:** camera briefly jolts in the direction of incoming damage
- **Landing impact:** camera dips briefly on landing. Intensity scales with fall distance

### 2D Camera Systems

**Dead zone follow:**
- Camera only moves when the player exits a rectangular dead zone in the center of the screen
- Inside the dead zone: camera is stationary, player moves freely
- Outside: camera follows to keep player at the dead zone edge
- Creates stable framing for small movements, smooth scrolling for large movements
- Dead zone size: typically 20-40% of screen width/height

**Look-ahead:**
- Camera shifts in the player's movement direction so they can see more of what's coming
- Implementation: offset camera target by `movement_direction * look_ahead_distance`
- Smooth the offset with lerp to prevent snapping on direction changes
- **Look-ahead on X only** for side-scrolling platformers (vertical look-ahead causes nausea during jumps)
- Sonic games: camera moves further ahead as speed increases, up to a maximum offset

**Axis-specific smoothing:**
- Horizontal smoothing: fast (0.15-0.25s) — players move horizontally continuously
- Vertical smoothing: slow (0.3-0.5s) — prevents camera jitter during jump/fall cycles
- Some games lock vertical camera during jumps entirely and only adjust on landing

**Screen shake:**
- Offset camera position by random or noise-based values
- **Trauma-based system:** accumulate "trauma" (0.0-1.0) from events. Shake intensity = trauma^2 (or trauma^3 for exponential falloff). Trauma decays over time
- **Perlin noise** for offset direction produces smoother, more cinematic shake than pure random
- **Directional shake:** camera kicks in the direction of the event (explosion pushes camera away, attack pushes camera in attack direction)
- **Accessibility:** always provide option to reduce or disable screen shake. Some players experience motion sickness or vestibular discomfort

### Camera Settings as Player Options

**Mandatory camera options:**
- Camera sensitivity (horizontal and vertical, or unified)
- Invert Y-axis (some players' muscle memory expects inverted)
- Invert X-axis (less common but should be available)
- Field of View slider (60-120 degrees for first-person). Higher FOV = more peripheral vision but more distortion
- Motion blur toggle (off by default for competitive play, optional for cinematic preference)
- Screen shake intensity (slider from Off to Full)
- Head bob toggle (first-person games)

**Why these matter:** Camera controls are the single most personal preference in gaming. A camera that feels perfect to one player feels nauseating to another. Every camera parameter that the developer can expose should be exposed.

---

## Touch Input and Mobile

### Virtual Joystick Design

**Fixed joystick:**
- Always visible in a fixed screen position (typically bottom-left for movement, bottom-right for aim/action)
- Player always knows where to place their thumb
- Best for: action games, platformers, twin-stick shooters
- Downside: fixed position may not match natural thumb rest for all hand sizes

**Dynamic (floating) joystick:**
- Base appears wherever the player first touches within a defined region
- Joystick follows the initial touch position
- Best for: casual games, adventure games, games prioritizing screen visibility
- Reduces "thumb hunting" — the joystick comes to the thumb, not the other way around
- Brawl Stars uses this approach and is widely considered best-in-class for mobile twin-stick

**Hybrid approach:**
- Fixed default position with the option to reposition by long-pressing
- Or: joystick has a "snap zone" but repositions if the initial touch is far from center

### Touch Input Best Practices

**Thumb ergonomics:**
- Place primary controls within the natural thumb arc at screen corners
- Avoid controls that require stretching to the center of the screen
- Account for different phone sizes (5" vs 7" screens create very different thumb reach)
- Test on actual devices, not just emulators

**Slide tolerance:**
- Keep a button pressed even if the thumb slides slightly outside the visual button area
- Allow changing joystick direction without lifting the thumb (continuous drag)
- Forgiveness radius: 10-20% beyond the visual button boundary

**Multi-touch handling:**
- Track each touch point independently by touch ID
- Common requirement: move + aim + fire simultaneously = 3 touch points
- Some games limit to 2 touch points for simpler control (move + tap-to-act)

**Virtual button design:**
- Semi-transparent so they don't obscure gameplay
- Large enough for comfortable tapping (minimum 44x44 points per Apple HIG, 48x48 dp per Material Design)
- Visual feedback on press (brightness change, slight scale, color shift)
- Adjustable size and position in settings
- Option to adjust opacity

**Auto-fire and gesture shortcuts:**
- Auto-fire option: aim stick deflection = fire (no separate fire button needed)
- Swipe gestures for secondary actions (swipe up to reload, swipe for special)
- Tap-to-interact for contextual actions (avoids button clutter)

---

## Sources

### Architecture and Systems Design
- [Designing a Robust Input Handling System for Games — GameDev.net](https://www.gamedev.net/blog/355/entry-2250186-designing-a-robust-input-handling-system-for-games/)
- [Game Engine Architecture: Systems Design & Patterns 2025](https://generalistprogrammer.com/game-engine-architecture)
- [Game Design Patterns: Complete Guide to Scalable Game Architecture](https://generalistprogrammer.com/game-design-patterns)
- [Input Abstraction Layer — GameDev.net Forums](https://www.gamedev.net/forums/topic/538913-abstraction-in-game-engines/538913/)
- [Input Polling — K-State CIS 580 Textbook](https://textbooks.cs.ksu.edu/cis580/02-player-input/02-input-polling/)
- [Polling or Event Driven for Input? — Godot Forum](https://ask.godotengine.org/60589/polling-or-event-driven-for-input)
- [Input: Polling vs Events — Ascension Game Dev](https://www.ascensiongamedev.com/topic/3009-input-polling-vs-events/)

### Input Buffering and Forgiveness
- [Celeste & Forgiveness — Maddy Thorson (Medium)](https://maddythorson.medium.com/celeste-forgiveness-31e4a40399f1)
- [Maddy Thorson Twitter Thread on Celeste Game-Feel](https://threadreaderapp.com/thread/1238338574220546049.html)
- [Coyote Time and Jump Buffer for Platformer Games — Roblox DevForum](https://devforum.roblox.com/t/coyote-time-and-jump-buffer-for-platformer-games/2809273)
- [Flynn: Advanced Jump Mechanics — GameMaker](https://gamemaker.io/en/blog/flynn-advanced-jump-mechanics)
- [Mastering Input Buffering: The Secret to Responsive Game Controls — Wayline](https://www.wayline.io/blog/mastering-input-buffering-responsive-game-controls)
- [Input Buffering, Coyote Time — Chapter 01 by Tooster](https://tooster.itch.io/chapter-01/devlog/560384/input-buffering-coyote-time)
- [Improve Jump Controls With Coyote Time and Jump Buffering — Ketra Games](https://www.ketra-games.com/2021/08/coyote-time-and-jump-buffering.html)

### Fighting Game Inputs
- [How to Code Fighting Game Motion Inputs — CritPoints](https://critpoints.net/2025/02/05/how-to-code-fighting-game-motion-inputs/)
- [Fighting Game Input Systems — Pangaea](https://pangaea.neocities.org/post/fighting-game-input-systems/)
- [Implementation of Input Buffer for Fighting Games](https://seung-cha.github.io/coding/2024/01/26/fighting-game-input-buffer.html)
- [QCF+Punch: Implementing Street Fighter-style Input — Game Dev Without a Cause](https://gamedevwithoutacause.com/?p=266)
- [Notation — Dustloop Wiki](https://www.dustloop.com/w/Notation)
- [SOCD Introduction — Hit Box Arcade](https://www.hitboxarcade.com/blogs/support/what-is-socd)
- [SOCDs and Cross Inputs in Fighting Games — Hit Box Arcade](https://www.hitboxarcade.com/blogs/support/socds-and-cross-inputs-in-fighting-games)
- [Input Buffering — Smash Wiki](https://supersmashbros.fandom.com/wiki/Input_Buffering)

### Controller and Analog Input
- [Controller Deadzone Guide: The 2026 Precision Zeroing Manual](https://gamepadtest.app/guides/dead-zone-fix)
- [Interpreting Analog Sticks — Hypersect](http://blog.hypersect.com/interpreting-analog-sticks/)
- [Thumbstick Deadzones Techniques — GitHub (Minimuino)](https://github.com/Minimuino/thumbstick-deadzones)
- [Controller Deadzone — DS4Windows](https://ds4-windows.com/controller-deadzone/)
- [Mouse Acceleration vs Raw Input: Gaming Performance Impact](https://attackshark.com/blogs/news/mouse-acceleration-vs-raw-input-gaming)
- [NKRO Guide — The Keyboard Company](https://www.thekeyboardco.com/blog/index.php/2016/03/what-is-nkro-our-guide-to-rollover-anti-ghosting-and-choosing-the-right-keyboard/)
- [N-Key Rollover: Stop Key Ghosting — MambaSnake](https://mambasnake.com/blogs/news/gaming-keyboard-n-key-rollover-guide)

### Haptics and Vibration
- [PS5 Controller: What Haptic Feedback Does & How It Works — ScreenRant](https://screenrant.com/ps5-controller-what-haptic-feedback-actually-does/)
- [DualSense Haptic Feedback in Games — TechStomper](https://techstomper.com/dualsense-how-are-developers-using-haptic-feedback-in-the-ps5-controller/)
- [DualSense — PCGamingWiki](https://www.pcgamingwiki.com/wiki/Controller:DualSense)
- [DualSense Adaptive Triggers Support — Godot Proposal](https://github.com/godotengine/godot-proposals/issues/12087)

### Aim Assist
- [Aim Assist Types for First Person Shooters on Consoles — Harvey Yang](https://medium.com/@hyang0451/aim-assist-types-6c5993d47a10)
- [Techniques for Building Aim Assist in Console Shooters — GDC Vault](https://www.gdcvault.com/play/1017942/Techniques-for-Building-Aim-Assist)
- [Aim Assist — Wikipedia](https://en.wikipedia.org/wiki/Aim_assist)
- [Understanding Aim Assist in Call of Duty](https://callof.monster/understanding-aim-assist-in-call-of-duty-a-comprehensive-guide/)

### Latency and Responsiveness
- [How To Reduce Lag: System Latency Optimization Guide — NVIDIA](https://www.nvidia.com/en-us/geforce/guides/gfecnt/202010/system-latency-optimization-guide/)
- [How to Fix Input Lag — Intel](https://www.intel.com/content/www/us/en/gaming/resources/how-to-fix-input-lag.html)
- [HOWTO: Low-Lag VSYNC ON — Blur Busters](https://blurbusters.com/howto-low-lag-vsync-on/)
- [VSYNC with Low Input Lag — Petros Douvantzis](https://petrakeas.medium.com/vsync-with-low-input-lag-50ms-lower-2437118bfa5)
- [How to Mitigate Latency: Input Delay vs Rollback — Edgegap](https://edgegap.com/blog/how-to-mitigate-latency-in-multiplayer-games-input-delay-vs-rollback)

### Godot 4
- [Input Examples — Godot Engine Documentation](https://docs.godotengine.org/en/stable/tutorials/inputs/input_examples.html)
- [Using InputEvent — Godot Engine Documentation](https://docs.godotengine.org/en/stable/tutorials/inputs/inputevent.html)
- [InputMap — Godot Engine Documentation](https://docs.godotengine.org/en/stable/classes/class_inputmap.html)
- [Input System — Godot DeepWiki](https://deepwiki.com/godotengine/godot/3.6-input-system)
- [Handling User Input in Godot 4 — NightQuest Games](https://www.nightquestgames.com/handling-user-input-in-godot-4-learn-how-to-do-it-properly/)
- [Input Actions — Godot 4 Recipes](https://kidscancode.org/godot_recipes/4.x/input/input_actions/)
- [How to Remap Input Actions in Godot 4 — GameDev Artisan](https://gamedevartisan.com/tutorials/godot-fundamentals/input-remapping)

### Camera Systems
- [Character, Controls, Camera: The 3Cs of Game Development — Pluralsight](https://www.pluralsight.com/resources/blog/software-development/character-controls-camera-3cs-game-development)
- [How to Make a Good 2D Camera — Mark Brown (GMTK)](https://gmtk.substack.com/p/how-to-make-a-good-2d-camera)
- [Camera Logic in a 2D Platformer — Game Developer](https://www.gamedeveloper.com/design/camera-logic-in-a-2d-platformer)
- [Third Person Follow — Cinemachine Documentation](https://docs.unity3d.com/Packages/com.unity.cinemachine@3.0/manual/CinemachineThirdPersonFollow.html)
- [Third Person Follow — Phantom Camera](https://phantom-camera.dev/follow-modes/third-person)
- [Godot Orbit Camera with Obstacle Avoidance — GitHub](https://github.com/Tobalation/Godot-orbit-camera)
- [Analysis of Screenshake Types — Dave Tech](http://www.davetech.co.uk/gamedevscreenshake)
- [Juice It Good: Adding Camera Shake — Medium](https://gt3000.medium.com/juice-it-adding-camera-shake-to-your-game-e63e1a16f0a6)

### Accessibility
- [Allow Controls to Be Remapped/Reconfigured — Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/allow-controls-to-be-remapped-reconfigured/)
- [Avoid Requiring Buttons to Be Held Down — Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/avoid-provide-alternatives-to-requiring-buttons-to-be-held-down/)
- [Gaming with One-Hand — AbleGamers](https://ablegamers.org/knowledge-base/gaming-with-one-hand/)
- [Accessible Control Schemes — Filament Games](https://www.filamentgames.com/blog/accessible-control-schemes-moving-beyond-remappable-buttons/)
- [Xbox Adaptive Controller — Abilities Expo](https://www.abilities.com/product/xbox)
- [PlayStation Access Controller](https://www.playstation.com/en-us/accessories/access-controller/)
- [ByoWave Proteus Controller](https://byowave.com/)
- [Switch Access — Wikipedia](https://en.wikipedia.org/wiki/Switch_access)
- [Gaze-Controlled Games — COGAIN](https://wiki.cogain.org/index.php/Gaze-Controlled_Games)
- [Voice Control for Gaming — SpecialEffect](https://gameaccess.info/voice-control-series-a-beginners-guide-to-using-voice-controls-for-gaming/)

### Mobile and Touch
- [Virtual Joystick Control Sensitivity in Mobile Games — ACM](https://dl.acm.org/doi/10.1145/3623264.3624461)
- [Virtual Joystick for Mobile UI — Coherent Labs](https://coherent-labs.com/blog/uitutorials/virtual-joystick/)
- [Everything I Learned About Dual-Stick Shooter Controls — Game Developer](https://www.gamedeveloper.com/design/everything-i-learned-about-dual-stick-shooter-controls)
- [A Guide To iOS Twin Stick Shooter Usability — Game Developer](https://www.gamedeveloper.com/design/a-guide-to-ios-twin-stick-shooter-usability)
- [Virtual Joystick for Godot — GitHub](https://github.com/MarcoFazioRandom/Virtual-Joystick-Godot)
- [Godot Touch Controls for Mobile — INAIRSPACE](https://inairspace.com/blogs/learn-with-inair/godot-touch-controls-for-mobile-a-complete-practical-guide-1)

### Remapping and UI
- [InputSystemActionPrompts — GitHub (Unity)](https://github.com/simonoliver/InputSystemActionPrompts)
- [Remapping — PCGamingWiki](https://www.pcgamingwiki.com/wiki/Glossary:Remapping)
- [Unity Input System: Persistent Input Rebinds](https://dastmo.com/tutorials/unity-input-system-persistent-rebinds/)
- [RTS Camera Implementation — Babylon.js Forum](https://forum.babylonjs.com/t/rts-camera-wasd-move-eq-rotate-mousewheel-zoom-edge-scroll/29289)
- [Hotkeys and Control Groups — TerranCraft](https://terrancraft.com/2017/09/28/es-hotkeys-and-control-groups/)

### Twin-Stick and Genre Controls
- [Twin-Stick Shooter — Wikipedia](https://en.wikipedia.org/wiki/Twin-stick_shooter)
- [Mouse and Keyboard Vs. Controller in PC Gaming — Intel](https://www.intel.com/content/www/us/en/gaming/resources/keyboard-controller.html)
- [Controller vs Keyboard & Mouse — Apex Gaming PCs](https://apexgamingpcs.com/blogs/apex-support/controller-vs-keyboard-mouse)
