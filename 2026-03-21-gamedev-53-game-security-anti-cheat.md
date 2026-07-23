# Game Security and Anti-Cheat for Indie Developers

**Date:** 2026-03-21
**Type:** Deep Research
**Domain:** Game Development — Security
**Confidence:** High (synthesized from academic review, industry sources, and practitioner guides)

---

## BLUF

Game security is a defense-in-depth problem with no silver bullet. For indie developers, the cost-effective approach is: (1) never trust the client — make the server authoritative for anything competitive, (2) use layered obfuscation and checksums for single-player save data, (3) adopt free/low-cost anti-cheat solutions (EasyAntiCheat via Epic Online Services is free) only when your player base justifies the integration cost, and (4) accept that determined cheaters will always win on the client — your goal is raising the effort-to-reward ratio until most attackers move on.

---

## Table of Contents

1. [Threat Model — What Are You Defending Against?](#1-threat-model)
2. [Save File Tampering Prevention](#2-save-file-tampering-prevention)
3. [Memory Editing Defense (Cheat Engine et al.)](#3-memory-editing-defense)
4. [Speed Hack Prevention](#4-speed-hack-prevention)
5. [Client-Side vs. Server-Side Validation](#5-client-side-vs-server-side-validation)
6. [Code Obfuscation and Anti-Reverse-Engineering](#6-code-obfuscation-and-anti-reverse-engineering)
7. [Anti-Cheat Solutions Comparison](#7-anti-cheat-solutions-comparison)
8. [DRM Considerations](#8-drm-considerations)
9. [Leaderboard Security](#9-leaderboard-security)
10. [Multiplayer Cheat Prevention](#10-multiplayer-cheat-prevention)
11. [Indie-Appropriate Security Levels](#11-indie-appropriate-security-levels)
12. [Implementation Checklist](#12-implementation-checklist)
13. [Sources](#13-sources)

---

## 1. Threat Model

Before writing any security code, classify your game and threats.

### Game Type Matrix

| Game Type | Primary Threats | Required Investment |
|-----------|----------------|-------------------|
| Single-player (no leaderboards) | Save editing, piracy, achievement cheating | Low — cosmetic protections only |
| Single-player with leaderboards | Score manipulation, replay fabrication | Medium — server-validated scores |
| Co-op multiplayer | Item duplication, progression hacking | Medium — server authority on economy |
| Competitive multiplayer | Aimbots, wallhacks, speed hacks, ESP | High — full anti-cheat stack |
| Free-to-play with economy | Currency exploits, bot farming, fraud | High — server authority + behavioral ML |

### Attacker Tiers

1. **Casual cheaters** (~80% of cheating population) — download pre-made trainers, use Cheat Engine with tutorials. Defeated by basic obfuscation.
2. **Intermediate cheaters** (~15%) — modify save files, use packet editors, apply known exploits. Defeated by checksums + server validation.
3. **Advanced cheaters** (~4%) — reverse-engineer binaries, write custom cheats, bypass memory protection. Requires professional anti-cheat.
4. **Expert/commercial cheat developers** (~1%) — kernel-level exploits, DMA hardware, create cheats-as-a-service. Only defeated by kernel-level anti-cheat + behavioral ML + legal action.

### Economics of Cheating Prevention

The principle is economic, not absolute. Every layer of defense increases the cost (time, skill, money) for attackers. When cost exceeds perceived benefit, most attackers stop. Perfect security is impossible on any client the user controls — the goal is raising the bar high enough for your threat model.

---

## 2. Save File Tampering Prevention

### 2.1 The Fundamental Problem

Any data stored on the user's machine is ultimately accessible to the user. Encryption keys, salts, and algorithms must also reside on the client, meaning a determined reverse-engineer can always extract them. The goal is making tampering difficult enough that most players will not bother.

### 2.2 Layered Defense for Save Files

#### Layer 1: Binary Serialization (Minimal — Stops Notepad Editing)

Store saves in binary format rather than plaintext JSON/XML. This stops the 80% of casual users who would open a save file in a text editor.

```
# Instead of: {"health": 100, "gold": 5000}
# Serialize to binary with struct packing
import struct
data = struct.pack('<ii', health, gold)
```

**Limitations:** Trivially defeated by hex editors or Cheat Engine file scanning.

#### Layer 2: Checksums / HMAC (Medium — Detects Tampering)

Append a cryptographic hash of the save data to detect modifications.

**Algorithm choices:**
- **CRC32** — Fast, small (4 bytes), but easily reverse-engineered. Suitable only as a corruption check, not a security measure.
- **SHA-256** — Cryptographically strong hash. Detects any modification. But if the attacker knows you use SHA-256 and can find the hash location, they can recompute it after editing.
- **HMAC-SHA256** — Keyed hash. The attacker must know the secret key to recompute the hash after modification. The key must be embedded in the binary (obfuscated) or derived from hardware IDs.

**Implementation pattern:**
```
import hmac, hashlib, json

SECRET_KEY = b'obfuscated-key-derived-at-runtime'

def save_game(data: dict, filepath: str):
    payload = json.dumps(data, sort_keys=True).encode()
    signature = hmac.new(SECRET_KEY, payload, hashlib.sha256).hexdigest()
    with open(filepath, 'wb') as f:
        f.write(payload)
        f.write(b'\n---SIG---\n')
        f.write(signature.encode())

def load_game(filepath: str) -> dict:
    with open(filepath, 'rb') as f:
        content = f.read()
    payload, _, stored_sig = content.partition(b'\n---SIG---\n')
    expected_sig = hmac.new(SECRET_KEY, payload, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(stored_sig.decode(), expected_sig):
        raise TamperingDetectedError("Save file integrity check failed")
    return json.loads(payload)
```

**Key management options:**
- Derive key from a combination of machine-specific values (hardware ID, install path hash, Steam user ID)
- Scatter key bytes across multiple source files/data structures
- Use XOR obfuscation on the key in memory
- Rotate keys between game versions

#### Layer 3: Encryption (Strong — Stops Hex Editing)

Encrypt the entire save payload before writing to disk.

**Recommended algorithms:**
- **AES-256-GCM** — Authenticated encryption. Provides both confidentiality and integrity in one pass. The GCM tag replaces the need for a separate HMAC.
- **AES-256-CBC + HMAC** — Classic encrypt-then-MAC pattern. Slightly more implementation complexity.
- **ChaCha20-Poly1305** — Modern alternative to AES, often faster in software (no hardware AES instructions needed). Good for mobile/indie targets.

**What to avoid:**
- XOR "encryption" with a fixed key — trivially broken by known-plaintext attack
- ECB mode AES — reveals patterns in structured data
- Home-rolled ciphers — always use established libraries (libsodium, BouncyCastle, Python's `cryptography`)

#### Layer 4: Server-Side Validation (Maximum — Authoritative Truth)

For competitive or economy-critical games, store canonical save state on the server. Client saves become caches that the server validates on load.

**Implementation:**
- Client uploads save data + hash on each checkpoint
- Server validates progression is consistent (can't jump from level 5 to level 50 in 30 seconds)
- Server stores authoritative copy; client copy is a convenience cache
- On load, server copy takes precedence over any local modifications

**Trade-offs:** Requires always-online or periodic-online model. Adds server infrastructure cost. Consider hybrid: validate only competitive-relevant data server-side (leaderboard scores, PvP stats) while allowing offline single-player saves.

### 2.3 Response to Detected Tampering

Options when tampering is detected, ordered by severity:

1. **Silent revert** — Load last known-good save. Player may not even notice.
2. **Warning message** — "Save file corruption detected. Loading backup." Ambiguous enough to cover legitimate corruption.
3. **Disable achievements/leaderboards** — Allow play but strip competitive features.
4. **Refuse to load** — Hard stop. Risk: false positives from legitimate corruption lose player goodwill.
5. **Flag account** — For online games, mark for review without immediate action.

**Recommendation for indie devs:** Silent revert or warning message. Hard stops and bans are appropriate only for competitive multiplayer with server-validated state.

---

## 3. Memory Editing Defense (Cheat Engine et al.)

### 3.1 How Memory Editors Work

Cheat Engine and similar tools (ArtMoney, GameGuardian on mobile) exploit a simple process:

1. **Initial scan** — Search the game's process memory for a known value (e.g., current health = 100)
2. **Narrow down** — Change the value in-game (take damage: health = 87), rescan for values that changed from 100 to 87
3. **Isolate** — Repeat until only one memory address remains
4. **Modify** — Write a new value (health = 999) or freeze the address

This works because most games store gameplay values as plain integers or floats at predictable memory locations.

### 3.2 Defense Techniques

#### Technique 1: Value Obfuscation (XOR / Offset Storage)

Never store the real value directly in memory. Apply a reversible transformation.

```csharp
// Instead of: public int health = 100;
// Store as XOR'd value with a random key

private int _healthStored;
private int _healthKey;

public int Health {
    get => _healthStored ^ _healthKey;
    set {
        _healthKey = Random.Range(int.MinValue, int.MaxValue);
        _healthStored = value ^ _healthKey;
    }
}
```

**Why it works:** Cheat Engine searches for the value `100`, but memory contains `_healthStored` which is `100 ^ randomKey` — a different number each time the value is set. The attacker's scan returns zero matches.

**Variations:**
- **Additive offset:** Store `value + randomOffset`, subtract on read
- **Multiplicative:** Store `value * prime`, divide on read
- **Split storage:** Store value across two variables (`a + b = real_value`), randomize the split on each write
- **Floating-point noise:** For float values, add negligible noise (1e-7) that doesn't affect gameplay but changes the stored bits

#### Technique 2: Integrity Checksums (Honey Values)

Maintain a shadow copy or checksum of critical values. Detect modification between your own writes.

```csharp
private int _health;
private int _healthChecksum;

public int Health {
    get {
        if (_health != (_healthChecksum ^ CHECKSUM_KEY))
            OnCheatDetected();
        return _health;
    }
    set {
        _health = value;
        _healthChecksum = value ^ CHECKSUM_KEY;
    }
}
```

**Enhancement:** Use a "honeypot" variable — store the obvious value (plain `int health`) but don't use it for game logic. Monitor it for changes. If it changes without a corresponding game event, a memory editor is active.

#### Technique 3: Memory Layout Randomization

Insert dummy variables between real gameplay fields to break Cheat Engine's "scan nearby addresses" feature.

```csharp
class PlayerStats {
    private int _dummy1;
    public int Health { get; set; }
    private float _dummy2;
    private int _dummy3;
    public int Mana { get; set; }
    private byte[] _padding = new byte[Random.Range(4, 32)];
    public int Gold { get; set; }
}
```

Periodically reallocate and copy stats to new memory locations (more aggressive, higher performance cost).

#### Technique 4: Anti-Debugging / Process Detection

Detect known memory editors running alongside the game.

```csharp
// Check for known cheat tool processes
string[] cheatProcesses = {
    "cheatengine", "artmoney", "gameguardian",
    "tsearch", "memoryeditor", "ollydbg"
};

foreach (var proc in Process.GetProcesses()) {
    if (cheatProcesses.Any(c => proc.ProcessName.ToLower().Contains(c)))
        OnCheatToolDetected();
}
```

**Limitations:**
- Easily bypassed by renaming the executable
- False positives on legitimate debugging tools
- Not effective against custom or renamed tools
- Linux/macOS have weaker process isolation for this check

**Recommendation:** Use as one signal among many, never as the sole detection method.

#### Technique 5: Encrypted Memory Regions

For critical data structures, maintain an encrypted region in memory that is decrypted only during computation and re-encrypted immediately after.

**Performance cost:** High. Suitable only for infrequently accessed critical values (currency totals, unlock flags), not for per-frame data (position, velocity).

### 3.3 Unity-Specific: Secured Types Libraries

**Unity Game Shield** (open source, free):
- Drop-in replacement types: `SecuredInt`, `SecuredFloat`, `SecuredString`
- AES-encrypted game saves
- SpeedHack detector (compares game tick vs CPU tick)
- Wallhack detector (physics simulation verification)
- Teleport detector (velocity threshold monitoring)
- Injection scanner (library hash verification)
- GitHub: [DevsDaddy/GameShield](https://github.com/DevsDaddy/GameShield)
- Requires Unity 2019+

**Anti-Cheat Toolkit (ACTk)** (paid, Unity Asset Store ~$65):
- Industry-standard secured types for Unity
- Save file encryption
- Code injection detection
- Wallhack detection
- More mature and battle-tested than Game Shield

**Obfuscator Pro** (paid, Unity Asset Store):
- Symbol renaming
- String encryption
- Control flow obfuscation
- IL2CPP compatible

### 3.4 Godot-Specific Considerations

Godot's GDScript variables are dynamically typed and stored in `Variant` containers, which makes direct memory scanning slightly harder than C# or C++ but still possible. Defenses:

- Use GDExtension (C++) for critical gameplay logic
- Store sensitive values in encrypted dictionaries
- Implement value verification in the game's autoload scripts
- Export with `--export-release` (strips debug symbols)

---

## 4. Speed Hack Prevention

### 4.1 How Speed Hacks Work

Speed hacks manipulate the game's perception of time through several vectors:

1. **System clock manipulation** — Tools like Cheat Engine's speedhack intercept `QueryPerformanceCounter`, `GetTickCount`, or `timeGetTime` API calls, returning accelerated values
2. **Delta-time injection** — Modifying the `deltaTime` value the game engine uses for physics and movement calculations
3. **Tick rate manipulation** — Forcing the game loop to run faster than intended
4. **Process scheduling** — Using OS-level tools to give the game process disproportionate CPU time

### 4.2 Client-Side Detection

#### Wall Clock Comparison

Compare game-elapsed time against an independent time source.

```csharp
private float _gameTimeAccumulator = 0f;
private System.Diagnostics.Stopwatch _wallClock = System.Diagnostics.Stopwatch.StartNew();

void Update() {
    _gameTimeAccumulator += Time.unscaledDeltaTime;

    float wallSeconds = (float)_wallClock.Elapsed.TotalSeconds;
    float ratio = _gameTimeAccumulator / wallSeconds;

    // Allow 5% tolerance for frame timing variance
    if (ratio > 1.05f || ratio < 0.95f)
        OnSpeedHackDetected(ratio);
}
```

**Limitation:** Cheat Engine's speedhack hooks low-level Windows timing APIs, so both `Time.unscaledDeltaTime` and `Stopwatch` may return manipulated values. Mitigation: use hardware performance counters or network time (NTP) as a third reference.

#### Frame Count Validation

Track frames-per-second against expected maximums. If a game targeting 60fps suddenly reports 300fps worth of movement, something is wrong.

#### Network Time Synchronization

Query an external NTP server periodically and compare against local elapsed time. Expensive (network call) but hard to spoof without a MITM proxy.

### 4.3 Server-Side Detection (Authoritative)

The only reliable speed hack prevention for multiplayer games:

```
Server tracks:
- Timestamp of each client input packet
- Client's claimed position vs. maximum possible movement since last packet
- Server-side physics simulation of client inputs

If client_distance / time_delta > max_speed * tolerance:
    reject_movement()
    snap_to_last_valid_position()
    log_violation()
```

**Tolerance factor:** Allow 10-15% above theoretical maximum to account for network jitter, lag compensation, and legitimate burst movement (dashes, knockbacks).

**Implementation patterns:**
- **Authoritative movement:** Server calculates all positions. Highest security, highest latency.
- **Client prediction + server reconciliation:** Client predicts locally, server validates and corrects. Good balance for most games.
- **Trust-but-verify:** Client moves freely but server audits trajectories asynchronously. Lower latency, slightly lower security.

---

## 5. Client-Side vs. Server-Side Validation

### 5.1 The Golden Rule

**"Never trust the client."** — This is the single most important principle in game security. Any computation or decision that affects gameplay fairness, competitive outcomes, or economic value must be validated (or computed entirely) on the server.

### 5.2 What Must Be Server-Authoritative

| Data | Reason |
|------|--------|
| Player position/movement | Prevents teleportation, speed hacks |
| Health/damage calculations | Prevents god mode, one-hit kills |
| Inventory/currency | Prevents item duplication, gold hacks |
| Cooldowns/ability timers | Prevents ability spam |
| Score/XP calculations | Prevents progression exploits |
| Matchmaking/rankings | Prevents rank manipulation |
| Loot drops/RNG | Prevents seed manipulation |
| Purchase transactions | Prevents economy exploits |

### 5.3 What Can Be Client-Side

| Data | Reason |
|------|--------|
| Visual effects/particles | No competitive advantage |
| UI state | Local concern only |
| Audio settings | No competitive advantage |
| Camera position (with caveats) | Performance requirement |
| Input prediction | Latency mitigation |
| Animation blending | Visual fidelity |
| Local physics (decorative) | Non-gameplay objects |

### 5.4 Hybrid Architecture Patterns

#### Pattern 1: Authoritative Server with Client Prediction

```
Client:                              Server:
1. Read input
2. Predict locally (immediate)  -->  3. Receive input
                                     4. Simulate authoritatively
                                <--  5. Send authoritative state
6. Reconcile prediction
   with server state
```

Used by: Most competitive FPS games (Overwatch, Valorant, CS2)

#### Pattern 2: Input-Only Client

Client sends raw inputs (key presses, mouse deltas). Server computes everything. Client receives full game state to render.

**Pros:** Maximum security. Cheats can only affect what the player sees, not what happens.
**Cons:** Highest latency. Requires powerful server infrastructure. Unsuitable for fast-paced action without aggressive prediction.

#### Pattern 3: Lockstep Simulation

All clients simulate deterministically from the same inputs. Any divergence indicates tampering.

Used by: RTS games (StarCraft, Age of Empires), fighting games. Requires deterministic math (fixed-point arithmetic, identical execution order).

#### Pattern 4: Partial Authority

Different systems have different authority models within the same game:
- Movement: client-predicted, server-validated
- Combat: server-authoritative
- Cosmetics: client-authoritative
- Economy: server-authoritative

**Recommendation for indie multiplayer:** Start with Pattern 4. Full server authority (Pattern 2) is expensive to implement and operate. Partial authority lets you protect what matters most while keeping development costs manageable.

### 5.5 Server Cost Considerations for Indies

| Approach | Monthly Cost Estimate (100 CCU) | Security Level |
|----------|-------------------------------|----------------|
| Peer-to-peer (no server) | $0 | Minimal |
| Relay server only | $20-50 | Low |
| Authoritative (lightweight) | $50-150 | Medium |
| Authoritative (full physics) | $150-500 | High |
| Dedicated game servers | $200-1000+ | Highest |

Services like Hathora, Edgegap, and Photon offer pay-per-use pricing that scales with indie budgets. Unity's Netcode for GameObjects and Mirror Networking provide free open-source networking with server authority support.

---

## 6. Code Obfuscation and Anti-Reverse-Engineering

### 6.1 Why Obfuscation Matters

All client-side security measures ultimately depend on attackers not understanding the code. Obfuscation raises the cost of reverse engineering from "a few minutes with dnSpy" to "hours or days with IDA Pro."

### 6.2 Engine-Specific Approaches

#### Unity (C# / IL2CPP)

**Mono builds** (default in older Unity versions) compile to .NET IL bytecode. This is trivially decompiled with tools like dnSpy, ILSpy, or dotPeek — producing near-source-quality C# code within seconds.

**IL2CPP** (recommended) converts IL bytecode to C++ source, then compiles to native machine code. This dramatically increases reverse-engineering difficulty:
- No readable method/class names in the binary (though `global-metadata.dat` contains string mappings)
- Standard C++ reverse-engineering tools (IDA Pro, Ghidra) required instead of trivial .NET decompilers
- Tools like Il2CppDumper can still recover type information from metadata, but full logic recovery requires significant manual analysis

**Additional Unity obfuscation:**
- **Obfuscator Pro** — Symbol renaming, string encryption, control flow obfuscation. Works with IL2CPP.
- **Beebyte Obfuscator** — Similar feature set, lower cost
- **ByteHide Shield** — Cloud-based .NET obfuscation with Unity integration
- Asset encryption (AssetBundles with custom encryption) to prevent texture/model extraction

#### Unreal Engine (C++)

Unreal compiles to native code by default, providing baseline obfuscation. Additional measures:
- **Shipping builds** strip debug symbols and assertions
- **Pak file encryption** protects assets (built-in UE feature)
- **Custom serialization** for gameplay data
- **Anti-debugging:** `IsDebuggerPresent()`, timing checks, NtQueryInformationProcess

#### Godot

- **Export templates** strip debug information
- **GDScript:** Not compiled to native code — can be decompiled from `.pck` files
- **GDExtension (C++):** Compiles to native shared libraries, harder to reverse-engineer
- **Custom PCK encryption:** Godot supports encrypting PCK files with a user-supplied key

### 6.3 General Obfuscation Techniques

| Technique | Effectiveness | Performance Cost | Implementation Cost |
|-----------|--------------|-----------------|-------------------|
| Symbol renaming | Low-Medium | None | Low (automated) |
| String encryption | Medium | Negligible | Low (automated) |
| Control flow flattening | Medium-High | 5-15% | Medium (tooling) |
| Dead code insertion | Low-Medium | 2-5% | Low (automated) |
| Opaque predicates | Medium | 3-8% | Medium |
| VM-based obfuscation (Themida, VMProtect) | High | 10-30% | High |
| Native compilation (IL2CPP) | Medium-High | Varies | Low (build setting) |
| Anti-tamper (code self-checking) | Medium | 1-3% | Medium |

### 6.4 Anti-Debugging Techniques

```csharp
// Timing-based debugger detection
var sw = Stopwatch.StartNew();
Thread.Sleep(100);
sw.Stop();
if (sw.ElapsedMilliseconds > 200) // Debugger stepping inflates time
    OnDebuggerDetected();

// Process parent check (Windows)
var parent = ParentProcessUtilities.GetParentProcess();
if (parent?.ProcessName != "explorer" && parent?.ProcessName != "steam")
    OnSuspiciousParentProcess();
```

**Caution:** Anti-debugging techniques trigger false positives for:
- Players running OBS or streaming software
- System monitoring tools (Task Manager, Process Explorer)
- Accessibility software
- VMs used for legitimate purposes

**Recommendation:** Log detections for analysis but avoid hard-blocking without server-side confirmation.

### 6.5 Obfuscation Is Not Security

Obfuscation is a speed bump, not a wall. Given enough time and motivation, any client-side protection will be defeated. Its value is in:
- Raising the skill/time barrier for cheat developers
- Forcing cheat developers to update their tools with each game patch
- Buying time during launch window (when most sales occur)

---

## 7. Anti-Cheat Solutions Comparison

### 7.1 Major Commercial Solutions

#### Easy Anti-Cheat (EAC)

- **Owner:** Epic Games (acquired 2018)
- **Cost:** Free via Epic Online Services since 2021
- **Platforms:** Windows, macOS, Linux (via Wine/Proton), consoles
- **Detection:** Client-side scanning + server-side validation, machine learning for new cheat detection
- **Kernel-level:** Yes (Windows driver)
- **Integration:** SDKs for Unity, Unreal Engine; documentation-heavy but manageable
- **Notable games:** Fortnite, Apex Legends, Rust, Dead by Daylight, Elden Ring
- **Indie relevance:** **Best option for most indies** — free, well-documented, widely supported
- **Linux:** Works via Proton with developer opt-in (many games now support this)
- **Limitations:** Requires Epic Online Services account; some player pushback on kernel-level access

#### BattlEye

- **Owner:** Independent (BattlEye Innovations)
- **Cost:** Licensed (per-title negotiation, generally more expensive than EAC)
- **Platforms:** Windows, Linux, consoles
- **Detection:** Heuristic + signature-based, continuous memory scanning, behavior analysis
- **Kernel-level:** Yes
- **Integration:** Modular design, can be complex for small teams
- **Notable games:** PUBG, Rainbow Six Siege, Escape from Tarkov, DayZ, Arma series
- **Indie relevance:** Proven indie track record (Soldat, Warsow) but licensing cost is a barrier
- **Strengths:** Fastest response time to new cheats, aggressive detection updates

#### Valve Anti-Cheat (VAC)

- **Owner:** Valve Corporation
- **Cost:** Free (Steam-exclusive)
- **Platforms:** Windows, macOS, Linux
- **Detection:** Signature scanning, behavioral heuristics. **Not kernel-level.**
- **Kernel-level:** No (user-mode only)
- **Integration:** Automatic for Steamworks games, minimal developer effort
- **Notable games:** CS2, Dota 2, Team Fortress 2, all Source engine games
- **Indie relevance:** Easiest integration if already on Steam. Limited detection power compared to kernel-level solutions.
- **VACNet:** ML-based system processing hundreds of thousands of matches daily for CS2
- **Limitations:** Delayed bans (days to weeks), no real-time prevention, user-mode limitations

#### Riot Vanguard

- **Owner:** Riot Games (proprietary, not licensed to third parties)
- **Platforms:** Windows only
- **Detection:** Kernel-level driver that runs at boot (before cheats can load)
- **Notable:** Most aggressive kernel-level approach; runs persistently, not just during gameplay
- **Indie relevance:** Not available for licensing. Mentioned for reference only.

#### Ricochet (Activision)

- **Owner:** Activision (proprietary, not licensed)
- **Detection:** Kernel-level driver + ML-based behavioral analysis
- **Notable:** Server-side "damage shield" — confirmed cheaters' bullets do zero damage, creating natural punishment without immediate ban
- **Indie relevance:** Not available for licensing. The "damage shield" concept is worth studying for custom implementations.

### 7.2 Indie-Accessible Solutions

| Solution | Cost | Platforms | Type | Best For |
|----------|------|-----------|------|----------|
| EasyAntiCheat (EOS) | Free | Win/Mac/Linux/Console | Kernel client + server | Competitive multiplayer |
| VAC (Steamworks) | Free | Win/Mac/Linux | User-mode client | Steam-exclusive games |
| Unity Game Shield | Free (OSS) | Unity platforms | Client-side library | Single-player / light MP |
| Mirror GUARD | Free (OSS) | Unity (Mirror) | Source-code level | Mirror-based multiplayer |
| ACTk (Anti-Cheat Toolkit) | ~$65 one-time | Unity | Client-side library | Unity games (any type) |
| Getgud.io | Freemium | Any | Server-side analytics | Server-side behavioral |
| Custom implementation | Dev time | Any | Varies | Full control |

### 7.3 Open-Source Anti-Cheat Projects

- **UltimateAntiCheat** — C++ usermode anti-cheat for Windows. Detects memory editing, injection, debugging. [GitHub: AlSch092/UltimateAntiCheat](https://github.com/AlSch092/UltimateAntiCheat)
- **Unity Game Shield** — Modular Unity toolkit with secured types, save encryption, speed/wallhack detection. [GitHub: DevsDaddy/GameShield](https://github.com/DevsDaddy/GameShield)
- **Mirror GUARD** — Source-code-level silent detection for Mirror Networking multiplayer. [Edgegap integration](https://edgegap.com/blog/source-code-level-anticheat-software-with-mirror-networking-s-guard)
- **Little Anti-Cheat** — Anti-cheat plugin for Source Engine games. [GitHub: J-Tanzanite/Little-Anti-Cheat](https://github.com/J-Tanzanite/Little-Anti-Cheat)

### 7.4 When to Implement Anti-Cheat

**Do not implement anti-cheat prematurely.** Most indie games never reach the player count where cheating becomes a meaningful problem.

**Decision framework:**
1. **Pre-launch / < 100 CCU:** No dedicated anti-cheat. Focus on server authority for competitive features. Basic client-side obfuscation.
2. **100-1,000 CCU:** Integrate EAC (free) or VAC (if Steam-only) if cheating reports emerge. Add basic behavioral logging.
3. **1,000-10,000 CCU:** Full anti-cheat integration. Server-side behavioral analytics. Dedicated moderation.
4. **10,000+ CCU:** Professional anti-cheat with ML-based detection. Legal action against commercial cheat providers. Hardware bans.

---

## 8. DRM Considerations

### 8.1 DRM Options for Indie Developers

#### Steam DRM (Steamworks)

- **Cost:** Free with Steam distribution
- **Protection level:** Basic — wraps executable, prevents running without Steam. Cracked within hours for popular titles.
- **Implementation:** Single checkbox in Steamworks settings
- **Recommendation:** Enable it (zero effort), but don't rely on it

#### Denuvo

- **Cost:** Licensed per-title, pricing not public but reported as $100,000+ for AAA titles. Scaled pricing for smaller titles exists but is still significant.
- **Protection level:** Highest commercial DRM. Average crack time measured in weeks to months.
- **Performance impact:** Debated. Studies show measurable impact on load times; frame rate impact is typically minimal but game-dependent.
- **Revenue impact:** A 2025 study (Volckmann II, Entertainment Computing 52) found up to 20% revenue loss if a game is cracked in its first week. Denuvo's value is protecting the launch window.
- **Trend:** Many publishers now remove Denuvo 6-12 months post-launch (Square Enix, Capcom, others). The protection is most valuable during the initial sales surge.
- **Indie relevance:** Generally not cost-effective for indie games. The licensing fee may exceed the revenue protected.

#### DRM-Free

- **Platforms:** GOG, itch.io, direct sales
- **Philosophy:** Trust players, build goodwill. Many successful indie games ship DRM-free (Celeste, Hollow Knight, Hades).
- **Reality:** For single-player indie games, the goodwill from DRM-free distribution often exceeds the revenue lost to piracy. Many players who pirate were never going to buy. Some pirate-then-buy after enjoying the game.

### 8.2 Recommendation for Indies

**Ship with Steam's basic DRM (free, zero effort) and don't overthink it.** Denuvo is not cost-effective at indie scale. For single-player games, the piracy conversation is largely separate from the cheating conversation — focus security effort on competitive/multiplayer features where cheating actually damages your business (player retention, community health).

If you ship on GOG or itch.io, go DRM-free and focus marketing on the goodwill it generates.

---

## 9. Leaderboard Security

### 9.1 The Core Problem

Leaderboards are high-value targets because they provide visible, public proof of achievement. A single hacked #1 score undermines the entire leaderboard's credibility and demoralizes legitimate players.

### 9.2 Client-Submitted Scores Are Insecure

**Steam Leaderboards** and similar client-side submission systems have no built-in server-side validation. The client tells the server "my score is X" and the server stores it. This is trivially exploitable.

Attack vectors:
- Memory editing to set score before submission
- Packet interception and modification (change the score in transit)
- API replay with modified values
- Save file editing (if score persists locally before upload)

### 9.3 Server-Side Score Validation Techniques

#### Technique 1: Replay Verification

Require the client to submit a replay (input log) alongside the score. The server re-simulates the game from the inputs and independently calculates the score.

```
Client submits:
  - Final score: 15,230
  - Input replay: [frame1: jump, frame2: move_right, ...]
  - Game seed: 0xA3F2 (for procedural content)

Server:
  - Replays inputs in headless simulation
  - Calculates score independently
  - Accepts only if server_score == client_score (within tolerance)
```

**Requirements:** Deterministic game simulation. Fixed-point math recommended over floating-point to avoid cross-platform divergence.

**Cost:** Server compute for replay simulation. Can be done asynchronously (validate overnight, publish leaderboard daily).

#### Technique 2: Statistical Outlier Detection

Flag scores that are statistically impossible or implausible.

```python
def validate_score(score, game_mode, play_time_seconds):
    max_theoretical = calculate_max_score(game_mode, play_time_seconds)
    if score > max_theoretical * 1.05:  # 5% tolerance
        return False  # Impossible score

    # Z-score analysis against population
    mean, std = get_score_distribution(game_mode)
    z_score = (score - mean) / std
    if z_score > 4.0:  # Beyond 4 standard deviations
        flag_for_review(score)

    return True
```

#### Technique 3: Cryptographic Score Tokens

Generate a signed token during gameplay that encodes score progression. The token is unforgeable without the server's private key.

```
During gameplay:
  - Each scoring event generates a signed checkpoint
  - checkpoint = HMAC(server_secret, f"{event_id}:{points}:{timestamp}")
  - Client accumulates checkpoints

On submission:
  - Client sends score + all checkpoints
  - Server verifies checkpoint chain integrity
  - Sum of checkpoint deltas must equal final score
```

**Limitation:** If game logic runs client-side, the client can fabricate scoring events. This works best with server-side event validation.

#### Technique 4: Rate Limiting and Heuristics

- Maximum one score submission per N minutes
- Score must be accompanied by valid session token
- Play duration must be plausible for the score achieved
- Account age and history factor into trust score
- New accounts with top-100 scores get automatic review

### 9.4 Leaderboard Maintenance

- **Periodic audits:** Review top 100 scores monthly. Remove obvious fakes.
- **Player reporting:** Allow players to flag suspicious scores. Review flagged entries.
- **Segmented leaderboards:** Friends-only, regional, and global tiers reduce the impact of hackers on most players' experience.
- **Decay/seasonal resets:** Time-limited leaderboards reduce the incentive for permanent score hacking.

---

## 10. Multiplayer Cheat Prevention

### 10.1 Cheat Categories in Multiplayer

#### Information Cheats (Seeing What You Shouldn't)

- **Wallhacks / ESP** — Render enemy positions through walls via modified shaders or memory reading
- **Radar hacks** — Display all player positions on a minimap overlay
- **Sound ESP** — Amplify or spatialize footstep audio beyond normal

**Server-side defense:** Interest management — only send entity data to clients who should be able to perceive it. If a player is behind a wall, don't transmit their position at all.

```
For each player P:
    visible_entities = []
    for entity E in game_world:
        if can_player_see(P, E):  # Raycast / PVS check
            visible_entities.append(E)
    send_state_update(P, visible_entities)  # Only visible entities
```

**Limitation:** Adds server CPU cost. Imperfect for fast-moving entities (popping into view late). Some games use "shadow" positions — send approximate, delayed positions for nearby-but-hidden entities to prevent pop-in, accepting a small information leak.

#### Manipulation Cheats (Doing What You Shouldn't)

- **Aimbots** — Automatically aim at enemies using position data from memory
- **Triggerbots** — Automatically fire when crosshair is over an enemy
- **No-recoil / no-spread** — Remove weapon randomness
- **Speed hacks** — Move faster than allowed
- **Fly hacks** — Ignore gravity
- **Teleportation** — Instantly change position
- **God mode** — Ignore damage

**Server-side defense:** Authoritative simulation. Server calculates all outcomes. Client inputs only.

#### Automation Cheats

- **Bots** — Automated play for farming resources, XP, or currency
- **Macros** — Input automation for complex combos or actions
- **Auto-farming** — AFK resource collection

**Server-side defense:** Behavioral analysis. Inhuman precision, 24/7 play patterns, perfectly repeated paths. Honeypot entities (invisible items that only bots interact with).

### 10.2 Network Security

#### Packet Encryption

Encrypt all game traffic to prevent packet sniffing and injection.

- **TLS/DTLS** — Standard encryption for TCP/UDP game traffic. Libraries: mbedTLS (lightweight), OpenSSL, libsodium
- **Custom encryption** — Some studios use proprietary packet encryption. Higher maintenance cost, potential for implementation bugs.
- **Protocol obfuscation** — Periodically rotate message opcodes so packet editors must be updated with each game patch

#### Packet Validation

```
Server-side checks for every packet:
  1. Valid session token / authentication
  2. Sequence number (prevent replay attacks)
  3. Timestamp within acceptable window
  4. Payload size within expected bounds
  5. Content passes game-rule validation
  6. Rate limiting (max packets per second)
```

#### Anti-Replay

Include a monotonically increasing sequence number and per-session nonce in each packet. Reject duplicates or out-of-sequence packets.

### 10.3 Peer-to-Peer vs. Client-Server

| Aspect | Peer-to-Peer | Client-Server (Dedicated) |
|--------|-------------|--------------------------|
| Cheat resistance | Very low — each peer is authoritative | High — server validates everything |
| Cost | Free (players host) | Server infrastructure required |
| Latency | Varies by peer connection | Consistent (data center hosted) |
| Scalability | Limited by worst peer | Scales with server capacity |
| IP exposure | Peers see each other's IPs | IPs hidden behind server |
| DDoS risk | Any player can DDoS others | Only server needs DDoS protection |

**Recommendation:** For any competitive multiplayer indie game, use client-server architecture. The security gap in P2P is too large. For cooperative-only games, P2P with a designated host is acceptable if you validate critical actions.

### 10.4 Ban Systems

#### Types of Bans

- **Account ban** — Cheapest to implement, easiest to circumvent (new account)
- **IP ban** — Blocks IP address. Circumvented by VPN. Can cause collateral damage (shared IPs).
- **Hardware ban (HWID)** — Bans based on CPU/GPU/disk serial numbers. Harder to circumvent but spoofable.
- **Phone number ban** — Require phone verification for competitive modes. Significant friction for cheaters.
- **Purchase ban** — For paid games, banning a purchased account costs the cheater real money.

#### Ban Timing Strategy

**Delayed bans** are more effective than instant bans:
- Immediate bans tell cheaters exactly which action triggered detection, enabling rapid iteration
- Banning in waves (weekly/monthly) makes it impossible to determine which cheat version was detected
- Activision's Ricochet uses "damage shield" — confirmed cheaters' attacks do zero damage, wasting their time without alerting them

#### Hardware ID Collection

```
Collect (hash, never store raw):
  - CPU serial (CPUID)
  - GPU device ID
  - Disk serial number
  - MAC address (less reliable, easily spoofed)
  - Motherboard serial
  - Windows product key hash
```

Combine multiple identifiers — banning on a single ID is easily circumvented. Require 3+ matching IDs for a hardware ban.

---

## 11. Indie-Appropriate Security Levels

### 11.1 Tier 0: Minimum Viable Security (All Games)

**Cost:** 1-2 days of development time
**Protects against:** Casual cheaters, Notepad editors

Checklist:
- [ ] Binary save format (not plaintext JSON/XML)
- [ ] HMAC checksum on save files
- [ ] IL2CPP compilation (Unity) or release build (Godot/Unreal)
- [ ] Strip debug symbols in release builds
- [ ] Basic value obfuscation for critical variables (health, currency)
- [ ] Steam DRM wrapper (if on Steam, one checkbox)

### 11.2 Tier 1: Standard Protection (Games with Leaderboards or Light Multiplayer)

**Cost:** 1-2 weeks of development time
**Protects against:** Cheat Engine users, save editors, basic exploiters

Everything in Tier 0, plus:
- [ ] AES-encrypted save files with machine-derived key
- [ ] Server-side score validation for leaderboards
- [ ] Secured types for critical gameplay variables
- [ ] Basic speed hack detection (wall clock comparison)
- [ ] Code obfuscation (symbol renaming, string encryption)
- [ ] Statistical outlier detection for submitted scores
- [ ] Anti-debugging checks (as telemetry, not hard blocks)

### 11.3 Tier 2: Competitive Protection (Multiplayer with Rankings)

**Cost:** 1-3 months of development time + ongoing server costs
**Protects against:** Most cheaters except professional cheat developers

Everything in Tier 1, plus:
- [ ] Server-authoritative game state for all competitive actions
- [ ] Integrate EasyAntiCheat (free via EOS) or VAC
- [ ] Interest management (don't send hidden entity positions)
- [ ] Encrypted network traffic (DTLS)
- [ ] Packet validation and anti-replay
- [ ] HWID collection for ban system
- [ ] Behavioral analytics and logging
- [ ] Player reporting system
- [ ] Delayed ban waves

### 11.4 Tier 3: Professional Protection (Competitive Esports / Large F2P)

**Cost:** Dedicated security team + significant infrastructure
**Protects against:** All but the most sophisticated attackers

Everything in Tier 2, plus:
- [ ] Kernel-level anti-cheat (EAC or BattlEye)
- [ ] ML-based behavioral analysis
- [ ] Replay verification system
- [ ] Legal action against commercial cheat providers
- [ ] Phone number verification for competitive modes
- [ ] Trusted execution environments (where hardware supports it)
- [ ] Red team / penetration testing
- [ ] Bug bounty program

### 11.5 Decision Matrix

```
Is your game competitive multiplayer?
├── No → Is it single-player with leaderboards?
│   ├── No → Tier 0 (minimum viable)
│   └── Yes → Tier 1 (standard)
└── Yes → Do you have > 1000 concurrent players?
    ├── No → Tier 2 (competitive) — but start with Tier 1 and add as needed
    └── Yes → Tier 2 minimum, Tier 3 if esports/F2P
```

---

## 12. Implementation Checklist

### Priority Order for Indie Developers

1. **Design server authority first** — before writing any game code, decide what is server-authoritative. Retrofitting server authority onto a client-authoritative game is extremely expensive.
2. **Use IL2CPP / release builds** — free, significant reverse-engineering barrier
3. **Obfuscate critical values in memory** — XOR encoding, secured types. Low effort, defeats Cheat Engine scans.
4. **Encrypt save files** — AES-GCM with machine-derived key. Defeats casual save editing.
5. **Validate scores server-side** — if you have leaderboards, never accept client-submitted scores at face value
6. **Integrate free anti-cheat** — EAC (free) or VAC (Steam) when cheating reports emerge
7. **Encrypt network traffic** — DTLS for UDP game traffic
8. **Implement behavioral logging** — even if you don't act on it immediately, collect data for future analysis
9. **Build a ban system** — account + HWID bans with delayed waves
10. **Monitor and iterate** — security is ongoing, not a one-time implementation

### Common Mistakes

- **Over-investing in client-side security** for single-player games that don't need it
- **Under-investing in server authority** for multiplayer games — the #1 mistake
- **Blocking legitimate players** with overly aggressive anti-debugging or DRM
- **Using security as a substitute for game design** — if your game incentivizes cheating (pay-to-win, extreme grind), security won't fix the root cause
- **Implementing anti-cheat too early** — premature optimization. Wait until you have players who cheat.
- **Rolling your own crypto** — use established libraries (libsodium, BouncyCastle, `cryptography` in Python)
- **Storing encryption keys in plaintext** in source code or config files
- **Hard-banning on first detection** — false positives destroy trust. Use progressive enforcement.
- **Ignoring Linux/Steam Deck** — kernel-level anti-cheat that doesn't support Proton loses ~5-10% of the Steam market

---

## 13. Sources

### Academic / Peer-Reviewed

- [A Systematic Review of Technical Defenses Against Software-Based Cheating in Online Multiplayer Games](https://arxiv.org/html/2512.21377v1) — Comprehensive 2024 survey covering server-side, client-side, kernel-level, and hardware-assisted defenses with detection effectiveness metrics
- [Anti-Cheat: Attacks and the Effectiveness of Client-Side Defences](https://tomchothia.gitlab.io/Papers/AntiCheat2024.pdf) — Birmingham 2024 paper on attack taxonomy and defense effectiveness
- [Addressing Network Packet-based Cheats in Multiplayer Games: A Secret Sharing Approach](https://arxiv.org/html/2501.10881v1) — 2025 paper on cryptographic approaches to packet-based cheating
- [Server-Side Verification of Client Behavior in Online Games](https://dl.acm.org/doi/abs/10.1145/2043628.2043633) — ACM TISSEC foundational paper on server-side verification
- [Trustworthy High-Performance Multiplayer Games with Trust-but-Verify Protocol](https://pmc.ncbi.nlm.nih.gov/articles/PMC11280899/) — 2024 PMC paper on hybrid trust models
- [Revenue effects of Denuvo digital rights management on PC video games](https://www.sciencedirect.com/science/article/abs/pii/S1875952124002532) — Volckmann II, Entertainment Computing 52 (2025), quantifying DRM revenue impact

### Industry / Technical

- [A History of Anti-Cheat Techniques in Video Games](https://blog.gistre.epita.fr/posts/lucas.demenais-2025-06-24-history_of_anticheat/) — EPITA/Gistre 2025 comprehensive history from server-side to kernel-level
- [Securing Game Code in 2025: Modern Anti-Cheat Techniques](https://medium.com/@lzysoul/securing-game-code-in-2025-modern-anti-cheat-techniques-and-best-practices-e2e0f6f14173) — Modern techniques overview
- [Game Development Security Trends in 2025](https://securitysenses.com/posts/game-development-security-trends-2025) — SecuritySenses threat landscape analysis
- [Never Trust the Client: Simple Techniques Against Cheating](https://www.gamedeveloper.com/business/never-trust-the-client-simple-techniques-against-cheating-in-multiplayer-and-spatialos) — Gamasutra/GDC practical multiplayer guide
- [Security in Online Games](https://www.gamedeveloper.com/disciplines/security-in-online-games) — Game Developer foundational article
- [BattleEye vs. Easy Anti-Cheat: Which Is Better?](https://www.getgud.io/blog/battleeye-vs-easy-anti-cheat-which-is-better/) — Getgud.io comparison analysis
- [BattlEye vs. Easy Anti-Cheat: A Deep Dive](https://www.oreateai.com/blog/battleye-vs-easy-anticheat-a-deep-dive-into-game-security-solutions/1170c24c33816e4614a87538a4027220) — Oreate AI comparison
- [Denuvo in 2025: Why Some Games Ship with DRM](https://techbullion.com/denuvo-in-2025-why-some-games-ship-with-the-drm-and-others-remove-it/) — TechBullion DRM landscape analysis
- [Every Game with Kernel-Level Anti-Cheat Software (2026)](https://levvvel.com/games-with-kernel-level-anti-cheat-software/) — Levvvel comprehensive list

### Practitioner Guides / Community

- [Mirror Networking: Cheats & Anticheats](https://mirror-networking.gitbook.io/docs/security/cheating) — Mirror multiplayer security guide with implementation patterns
- [How to Avoid Letting People Cheat or Hack Your Games](https://gist.github.com/gamedev44/28f2af7a8af042dfe64dfb8967cece30) — Comprehensive community guide
- [How to Protect Your Save Files in GameMaker](https://gamemaker.io/en/blog/protect-your-savefiles) — GameMaker save file security
- [Hashing and Checksums to Validate Game Save Integrity](https://gamedevfaqs.com/hashing-and-checksums-to-validate-game-save-integrity/) — GameDevFAQs technical guide
- [Protecting and Cracking Game Save Files](https://medium.com/@pantelis/protecting-game-saves-and-the-case-of-unworthy-e24c8fd68e16) — Attacker perspective on save file security
- [Source-Code Level Anticheat with Mirror Networking's GUARD](https://edgegap.com/blog/source-code-level-anticheat-software-with-mirror-networking-s-guard) — Edgegap integration guide
- [Game Networking Fundamentals: Complete Multiplayer Guide 2025](https://generalistprogrammer.com/tutorials/game-networking-fundamentals-complete-multiplayer-guide-2025) — Networking architecture overview
- [Countering the Ever-Evolving Scourge of Cheating in Games](https://www.i3d.net/countering-scourge-of-cheating-in-games/) — i3D infrastructure perspective
- [How Game Developers Detect and Stop Cheating in Real-Time](https://medium.com/@amol346bhalerao/how-game-developers-detect-and-stop-cheating-in-real-time-0aa4f1f52e0c) — Real-time detection techniques
- [Anti-Cheat in Gaming: A Cybersecurity Arms Race](https://medium.com/@iramjack8/anti-cheat-in-gaming-24fc18b7676b) — 2026 arms race analysis
- [Design and Safety Tips for Leaderboards](https://www.gamedeveloper.com/design/design-and-safety-tips-for-leaderboard) — Game Developer leaderboard guide
- [6 Ways to Slow Down Cheaters with Server Side Validation](https://3e8.io/2016/slowdown-cheaters-with-server-side-validation/) — 3e8 Development practical tips

### Tools & Libraries

- [Unity Game Shield (Open Source)](https://dev.to/devsdaddy/secure-your-game-with-unity-game-shield-an-open-source-anti-cheat-and-encryption-toolkit-45ab) — Free Unity anti-cheat toolkit
- [UltimateAntiCheat (Open Source)](https://github.com/AlSch092/UltimateAntiCheat) — C++ usermode anti-cheat for Windows
- [Easy Anti-Cheat (Epic Online Services)](https://dev.epicgames.com/docs/game-services/anti-cheat/using-anti-cheat) — Free anti-cheat integration guide
- [BattlEye Official](https://www.battleye.com/) — Commercial anti-cheat
- [Obfuscator Pro (Unity)](https://unityunreal.com/unity-assets-free-download-2/tools/4512-obfuscator-pro.html) — Unity code obfuscation
- [ByteHide Shield for Unity](https://www.bytehide.com/products/shield-for-unity) — Cloud-based .NET obfuscation
- [Multiplayer Networking Resources (Curated List)](https://github.com/0xFA11/MultiplayerNetworkingResources) — Comprehensive resource collection
