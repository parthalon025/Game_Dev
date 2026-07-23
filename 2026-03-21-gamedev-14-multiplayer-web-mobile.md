# Game Dev Research: Multiplayer, Web & Mobile

**Agent:** multiplayer-web-mobile-research
**Date:** 2026-03-21
**Scope:** Multiplayer architecture, netcode, server solutions, browser games, mobile dev, cross-platform
**Series:** Game Dev Research #14

---

## Table of Contents

1. [Multiplayer Architecture](#multiplayer-architecture)
2. [Netcode Patterns](#netcode-patterns)
3. [Networking Technologies](#networking-technologies)
4. [Game Server Solutions](#game-server-solutions)
5. [Serverless for Lightweight Games](#serverless-for-lightweight-games)
6. [Web/Browser Games](#webbrowser-games)
7. [WebGPU — Next-Gen Browser Graphics](#webgpu--next-gen-browser-graphics)
8. [PWA for Installable Web Games](#pwa-for-installable-web-games)
9. [Browser Game Distribution](#browser-game-distribution)
10. [Mobile Game Development](#mobile-game-development)
11. [Mobile Monetization](#mobile-monetization)
12. [Mobile Performance and Optimization](#mobile-performance-and-optimization)
13. [Cross-Platform Input Abstraction](#cross-platform-input-abstraction)
14. [Console Submission Process](#console-submission-process)
15. [Platform Decision Guide](#platform-decision-guide)
16. [Networking Stack Recommendations](#networking-stack-recommendations)

---

## Multiplayer Architecture

### Client-Server vs Peer-to-Peer

**Client-server** is used by virtually all competitive multiplayer games. A central server acts as the authoritative source of truth, validates player inputs, simulates game logic, detects cheating, and distributes synchronized state to all connected clients.

**Peer-to-peer** eliminates the central server — clients communicate directly to synchronize game state. Works well for small-scale cooperative games with trusted players, but provides no cheat protection and scales poorly.

**Server types:**
- **Dedicated servers** run as standalone processes separate from any player's client, providing consistent performance and authoritative control. They continue running even if individual players disconnect
- **Listen servers** run on one player's machine while that player participates, reducing infrastructure costs. Suitable for cooperative games but introduces host advantage and NAT traversal issues

### Authoritative Server Model

Core principle: **never trust the player**. The server is the one and only authority on what happens in the game world. Clients are "privileged spectators" — they send inputs (key presses, commands), the server runs the game, and results are sent back.

This architecture stops most cheats, but a naive implementation creates unresponsive gameplay because input must travel to the server and back before the player sees results. The solution is client-side prediction.

### Client-Side Prediction and Server Reconciliation

Instead of waiting for the server, the client sends input and immediately renders the predicted outcome while waiting for the server's "true" game state. This eliminates perceived delay between player actions and on-screen results, while the server remains authoritative.

**How it works:**
1. Client captures input (e.g., "move left")
2. Client sends input to server with a sequence number
3. Client immediately predicts the outcome locally (move the character left)
4. Server receives input, simulates it authoritatively, sends back confirmed state
5. Client receives server state. If it matches prediction, no correction needed
6. If it conflicts, client reconciles by rewinding to the server's confirmed state and replaying all unacknowledged inputs on top of it

This is the gold standard for responsive networked gameplay. Nearly every competitive online game uses some form of this.

### Entity Interpolation and Extrapolation

**Interpolation** uses only real entity data from the server, showing other entities slightly delayed in time (typically 100ms via `cl_interp 0.1`). The player sees themselves in the present but other entities in the past. This produces smooth, accurate rendering but at a constant visual lag.

**How interpolation works:**
1. Client buffers the last 2+ snapshots from the server
2. Renders remote entities at a position between two known states
3. Result: smooth movement, but always slightly behind real time
4. Typical delay: one update interval (e.g., at 20 updates/sec = 50ms interpolation buffer)

**Extrapolation** simulates other players forward from their last known position, direction, and velocity. Problem: it is impossible to accurately predict the future. Players may change speed and direction at random, causing "warping" as corrections arrive. Also creates hit detection problems since players may be rendered where they are not.

**Recommendation:** Interpolation is almost always preferred. The slight delay is invisible to players but the smoothness is immediately apparent. Extrapolation should be reserved for brief network hiccups as a fallback.

### Lag Compensation

The server keeps a history of all recent player positions (typically one second). When a user command executes, the server estimates when it was created:

```
Command Execution Time = Current Server Time - Packet Latency - Client View Interpolation
```

Then it rewinds all other players to where they were at that moment. This normalizes the world state for each player at the instant they performed their action.

**Result:** A player with 100ms ping who shoots an enemy on their screen will hit, even though the enemy has moved server-side by the time the input arrives. The server validates the shot against where the enemy was when the player saw them.

**Trade-off:** Occasionally a player gets hit after they thought they were behind cover (because on the shooter's delayed view, they were still exposed). This is the fundamental tension of lag compensation — it benefits the shooter at the cost of the target.

### Lockstep vs Snapshot-Based Sync

**Deterministic lockstep** sends only inputs, not state. Each player sends their input to everyone else, then advances simulation once all inputs are received.

- Bandwidth is proportional to input size, not object count — you can network a million objects with the same bandwidth as one
- **Critical requirement:** bitwise determinism across all machines (same floating point results, same random seeds, same execution order)
- Recommended for 2-4 players maximum because the slowest player gates everyone
- Best for: RTS games with many units, turn-based games

**Snapshot interpolation** is the opposite: instead of running identical simulations, it captures snapshots of all state and transmits them, then reconstructs a visual approximation on clients.

- No determinism requirement
- Scales to high player counts (no waiting for slowest player)
- Greatly increased bandwidth because snapshots contain entire visual state
- Delta compression (sending only changes) mitigates bandwidth cost

**Tradeoff:** Strategy games with many units favor lockstep (bandwidth). High player counts favor snapshot (no synchronization barrier).

### Tick Rate and Update Frequency

**Tick rate** = frequency the server updates game state. Common values:
- 20-30Hz: casual, turn-based, or low-action games
- 60-64Hz: standard for most online games (15.6ms per tick)
- 128Hz: competitive FPS (7.8ms per tick)
- 256Hz: ultra-competitive scenarios

**Tick rate is not update rate.** Tick rate is internal server calculation frequency; update rate is how often clients receive those updates. Client update rate cannot exceed server tick rate.

Higher tick rates produce more responsive gameplay (shots land more accurately, movement feels better) at the cost of increased server load. When tick rates drop, gaps between updates mean actions between ticks may go unregistered.

**Practical guidance for indie devs:** Start at 20-30Hz for development, increase to 60Hz for release. Only go higher if your genre demands it (competitive FPS, fighting games).

---

## Netcode Patterns

### Rollback Netcode (GGPO)

Rollback networking uses **input prediction and speculative execution**. Instead of waiting for remote input, the game predicts what other players will do (usually: repeat their last input) and simulates the next frame immediately. When the actual input arrives, if the prediction was wrong, the game rolls back to the correct state and resimulates forward.

**How it differs from delay-based netcode:** Traditional techniques add delay to player input to account for network transmission time, resulting in sluggish gameplay. Rollback preserves the offline timing, reactions, and muscle memory.

**GGPO** (Good Game Peace Out) was created by Tony Cannon (co-founder of Shoryuken and the Evolution Championship Series). It is now free to use without licensing fees (since 2019). Used by most competitive fighting games today and increasingly adopted across other genres.

**Requirements for rollback:**
- Game state must be serializable (save/load entire state quickly)
- Simulation must be deterministic given the same inputs
- Rendering must be decoupled from simulation (need to re-simulate multiple frames in one render frame)
- State snapshots must be cheap to store (keep N frames of history)

**Applicability beyond fighting games:** The technique works for any game where input-to-visual responsiveness matters and game state can be saved/restored efficiently. Used in Rocket League, Rivals of Aether, and many action games.

### Delta Compression

Send only changes from an object's last known state rather than full state every update. Popularized by John Carmack in Quake 3's networking code. Significantly reduces packet size for objects that change incrementally.

**Implementation approach:**
1. Server tracks "last acknowledged state" per client
2. On each update, diff current state against acknowledged state
3. Send only changed fields
4. Client applies diff to reconstruct current state
5. Client acknowledges received state

**Compression can be extreme:** A 100-byte entity with only position changed sends ~12 bytes (3 floats) instead of 100 bytes. For a world with 1000 entities where 50 change per tick, you send 50 deltas instead of 1000 full snapshots.

### Network Culling / Area of Interest

The most effective bandwidth optimization: replicate fewer objects by only sending state relevant to what a player currently sees.

**Methods:**
- **Distance-based:** Only send entities within N units of the player
- **Grid/sector-based:** Divide the world into cells, only replicate cells near the player
- **Occlusion-based:** Don't send entities behind walls or terrain (complex but effective)
- **Game logic-based:** Don't send enemy positions if the player shouldn't know them (fog of war)

Extensively researched in MMO contexts where thousands of entities exist but each player sees dozens.

### Additional Optimization Techniques

- **Binary serialization** — faster, smaller than text-based formats (JSON/XML). Use FlatBuffers, MessagePack, or Protocol Buffers
- **Bit packing** — use exact bit counts for values (3 bits for weapon type with 8 options, 1 bit for booleans)
- **Quantization** — reduce float precision (position to 0.01 unit accuracy saves bytes)
- **Trimming unnecessary data** — don't send cosmetic state to distant players
- **Send rates** — critical entities (players) update at full tick rate; less important entities (distant NPCs) update less frequently

### Handling Disconnects and Reconnection

Robust disconnect handling separates playable multiplayer from frustrating multiplayer.

**Server-side:**
- **Persist player data** (position, health, inventory) in a database or in-memory store that survives server restarts
- **Keep player character in the game world** — flag as inactive rather than destroying (configurable timeout: 30s-5min depending on game)
- **Session persistence** — maintain sessions for short disconnections
- **Message buffering** — per-connection outbound buffer with TTL; replay buffered messages on reconnect

**Client-side:**
- **Exponential backoff** for reconnection attempts with maximum attempt limits
- **Clear UI notifications** when connection is lost
- **Local prediction continuation** — keep simulating locally during brief disconnects so the game doesn't freeze
- **State reconciliation on reconnect** — receive full snapshot from server, reconcile with local state
- **Manual reconnection option** as fallback for persistent failures

---

## Networking Technologies

### WebSocket (TCP-based)

- Full-duplex communication over a single TCP connection
- Reliable, ordered message delivery
- Easy to implement; wide library support (notably Socket.io for Node.js)
- Abundant cheap hosting options
- **Limitation for real-time games:** TCP's ordered delivery means if one packet is delayed, everything behind it blocks (head-of-line blocking)
- **Limitation:** Cannot drop or reorder packets — every byte must arrive in sequence
- Best for: turn-based games, chat, lobby systems, game state sync where reliability matters more than latency, card games, strategy games

### WebRTC (UDP-like for browsers)

- Data Channels use SCTP over UDP, configurable to behave like raw UDP (unreliable, unordered)
- Peer-to-peer capable with NAT traversal (ICE/STUN/TURN)
- Originated from voice/video; data channels were added later
- **Considerably more complex** to implement than WebSockets
- Requires signaling server for initial connection setup
- Best for: real-time browser multiplayer requiring low latency
- Used by browser-based action games, .io games with real-time movement

### Hybrid Approach (Recommended for Browser Games)

Use WebRTC for real-time gameplay (low latency, UDP-like behavior) and WebSockets for coordination (matchmaking, state sync, chat, anti-cheat). This combination handles both fast gameplay and reliable ancillary communication.

### Raw UDP (Native Games)

- Maximum performance — lowest possible latency
- No reliability, ordering, or congestion control — you build exactly what you need
- Only available for native applications (not browsers)
- Requires implementing your own reliability layer for important messages
- Best for: custom engines, AAA networking, maximum control

### ENet (Reliable UDP)

- Thin layer over UDP providing optional reliable, in-order delivery and fragmentation
- Lightweight and embeddable C library
- Provides multiple channels with independent reliability settings
- **Struggles above 1,500 clients** (designed for ~64 players)
- Omits authentication, encryption, lobbying
- Best for: small to medium multiplayer games on native platforms

### KCP (Fast Reliable UDP)

- First choice for real-time PvP games per benchmarks
- Lower latency than ENet at the cost of higher bandwidth usage
- Trades bandwidth for speed — sends more redundant data to ensure fast delivery
- Available in C with bindings for many languages

### QUIC (Modern Alternative)

- Stream-based protocol with unreliable datagram extension (RFC 9221)
- Built-in encryption (TLS 1.3) and congestion control
- Shares cryptographic context for security
- Originally web-oriented, being standardized for general-purpose transport
- Solves TCP head-of-line blocking with independent streams
- Still maturing for game networking use cases
- Best for: forward-looking projects that want built-in security

### Other Notable Libraries

- **RakNet** — mature, widely used (now open source, maintenance-only)
- **Steam Networking Sockets** — Valve's networking library, free, handles NAT traversal via Steam relay
- **LiteNetLib** — C# reliable UDP, popular in Unity
- **NetCode.io** — connection-oriented protocol over UDP with encryption

---

## Game Server Solutions

### Self-Hosted / Open Source

| Server | Language | Key Strengths | Notes |
|---|---|---|---|
| **Colyseus** | Node.js | Automatic state sync (binary delta serialization), rooms/matchmaking, authoritative by design | Any npm package works. Deploys anywhere Node.js runs. Scales to 10K+ CCU with Redis |
| **Nakama** | Go | Matchmaking, leaderboards, chat, tournaments, social features, real-time multiplayer | Open source. Extensible via Go, TypeScript, or Lua. Production-deployable on any cloud |
| **Mirror** | C# (Unity) | Unity-native networking, community-maintained | For Unity games specifically. Successor to UNet |
| **Fishnet** | C# (Unity) | Modern Unity networking, active development | Growing alternative to Mirror |

**Colyseus Deep Dive**
- State synchronization is automatic — define a schema, modify state on server, clients receive patches
- Room-based architecture: each game instance is a "room" with its own state
- Built-in matchmaking with custom logic support
- WebSocket transport (TCP) by default, WebRTC transport available via community plugin
- Monitoring dashboard for production debugging
- Deploy: Docker, Heroku, AWS, any VPS

**Nakama Deep Dive**
- Full-featured game backend, not just networking
- Realtime multiplayer, matchmaking, leaderboards, tournaments, in-app purchases, notifications
- Storage engine for player data and game state
- Extensible server runtime (write custom logic in Go, TypeScript, or Lua)
- Docker-based deployment with Helm charts for Kubernetes
- Used by: Sega, Paradox Interactive, Wildcard Games

### Managed / BaaS

| Service | Focus | Pricing | Key Feature |
|---|---|---|---|
| **Photon** (PUN/Fusion/Quantum) | Unity ecosystem | Free 100 CCU, $0.50/CCU beyond 2K | Client-side prediction + snapshot interpolation. Fusion is the current recommended product (PUN is legacy) |
| **PlayFab** (Microsoft/Azure) | Player data, LiveOps, analytics | Free tier available | Authentication, analytics, economy management, matchmaking |
| **Firebase** (Google) | General-purpose BaaS | Generous free tier | Real-time database, auth, cloud functions. Good for turn-based or casual multiplayer |
| **Supabase** | Open-source Postgres BaaS | Free tier, self-hostable | Instant APIs, realtime subscriptions, auth/RLS, edge functions. Best open-source PlayFab alternative |
| **GameFuse** | Indie-friendly game backend | Free tier | Alternative to PlayFab/Firebase with game-specific features |

**Photon Ecosystem Breakdown**
- **PUN (Photon Unity Networking):** Legacy, simple room-based networking. Still works but deprecated in favor of Fusion
- **Fusion:** Modern authoritative networking with client-side prediction, snapshot interpolation. Supports both shared (P2P-like) and dedicated server modes
- **Quantum:** Deterministic lockstep engine for competitive games. Fixed-point math for cross-platform determinism. Best for fighting games, sports games
- **Bolt:** Deprecated, merged into Fusion

### Dedicated Server Hosting

| Provider | Status (2026) | Key Metrics |
|---|---|---|
| **Edgegap** | Active, growing | 615+ global locations, proven to 14M CCU, 58% latency reduction vs public cloud. $0.00115/min per vCPU, $0.10/GB egress. No commitment required. 1,600+ studios |
| **Hathora** | **Shutting down** May 5, 2026 | Was US-centric (5/14 locations in USA). Required paid engineering support |
| **Unity Multiplay** | **Shutting down** March 31, 2026 | Migration needed to alternatives |

**Critical finding:** Both Hathora and Unity Multiplay are ceasing game server hosting in 2026, making Edgegap the primary remaining indie-friendly dedicated hosting option. Self-hosted solutions (Colyseus, Nakama) and cloud VPS remain viable alternatives.

---

## Serverless for Lightweight Games

### AWS GameLift + Lambda

- Game clients get temporary credentials, request sessions through API Gateway invoking Lambda functions
- Lambda handles game features as separate microservices
- DynamoDB for player data
- FlexMatch for matchmaking
- Pay only when functions run
- Best for: turn-based games, async multiplayer, lightweight session management

### Cloudflare Workers + Durable Objects

- Stateful serverless at the edge with WebSockets and embedded SQLite
- Each Durable Object is a single-threaded "room" with persistent state
- Used for multiplayer worlds (e.g., Unity WebGL client + Workers coordination layer)
- Low latency from edge deployment (runs in 300+ locations)
- Demonstrated with projects like multiplayer Doom and "Durable World"
- Best for: room-based multiplayer, .io games, casual real-time, turn-based

### When Serverless Makes Sense

- Turn-based or async games (pay per request, not per hour)
- Games with variable player counts (auto-scale to zero when nobody plays)
- Prototyping — fast to deploy, no server management
- Games where latency tolerance is >50ms

### When Serverless Does Not Work

- High-frequency real-time games (tick rate >30Hz needs persistent process)
- Games requiring custom UDP networking
- Latency-critical competitive games
- Games with heavy server-side physics simulation

---

## Web/Browser Games

### Frameworks and Engines

| Framework | Type | Stars | Best For | Notes |
|---|---|---|---|---|
| **Phaser 3** | 2D game framework | 37.8K | 2D browser games, game jams, rapid prototyping | Canvas + WebGL. Built-in physics (Arcade, Matter.js), scene management, input, audio, tweens. Phaser 4 (TypeScript rewrite, WebGPU) in beta |
| **PixiJS** | 2D rendering engine | — | Performance-critical 2D, custom engines | 3x smaller than Phaser (450KB vs 1.2MB), 2x faster for pure rendering. No game-specific features — BYO everything |
| **Three.js** | 3D rendering library | — | 3D web graphics, visualization | WebGPU support in production. Migration requires changing ~2 lines of code |
| **Babylon.js** | 3D game engine | 24K | Complex 3D games, VR/AR, simulations | Full engine with physics, audio, animation. Snapshot Rendering with WebGPU Render Bundles is ~10x faster |
| **PlayCanvas** | 3D engine | — | Games, playable ads, VR/AR | Built on WebGL/WebGPU/glTF. Full cloud editor. Business model around editor/hosting |
| **melonJS** | 2D engine | — | 2D games | Lightweight, dependency-free, tree-shakeable. Good for those who want minimal framework |
| **Kaboom.js / Kaplay** | 2D framework | — | Beginners, game jams | Extremely simple API, fun to use, great for learning. Kaplay is the maintained fork |
| **Excalibur.js** | 2D engine | — | TypeScript-first 2D games | Built in TypeScript, strong type support, ECS-based |

### Choosing a Web Framework

**For 2D games:**
- **Beginner/jam:** Phaser 3 (most tutorials, biggest community) or Kaplay (simplest API)
- **Performance-critical:** PixiJS as renderer + custom game logic
- **TypeScript-first:** Excalibur.js

**For 3D games:**
- **Rendering only:** Three.js (you build the game engine)
- **Full engine:** Babylon.js (batteries included)
- **Cloud editor:** PlayCanvas

### Browser Limitations

- No filesystem access (use IndexedDB, localStorage, or cloud saves)
- Audio autoplay restrictions (require user interaction to start AudioContext)
- Mobile browser quirks (viewport sizing, touch event handling, performance variability)
- No raw UDP networking (WebSocket TCP or WebRTC only)
- Memory constraints (browsers limit per-tab memory, varies by device)
- No background execution (tab backgrounding pauses requestAnimationFrame)
- Gamepad API support varies across browsers and devices

---

## WebGPU -- Next-Gen Browser Graphics

**Major milestone:** WebGPU became officially supported across Chrome, Firefox, Safari, and Edge on **November 25, 2025**. Now at 70% browser support.

### Performance Gains

- 15-30x performance over WebGL in benchmarks
- Babylon.js Snapshot Rendering ~10x faster with WebGPU Render Bundles
- 150x particle improvements demonstrated
- 50% better power consumption (3 hours vs 2 hours on same phone battery workload)
- Compute shaders enable physics, simulation, and ML directly on GPU from JavaScript/WebAssembly

### What WebGPU Enables That WebGL Could Not

- **Compute shaders:** GPU-accelerated particle systems, physics, pathfinding, procedural generation
- **Better draw call batching:** Indirect draw commands reduce CPU overhead
- **Explicit GPU memory management:** More control, less overhead
- **Multi-threaded rendering preparation:** Offload render command building
- **Modern shader language (WGSL):** Replaces GLSL with a safer, more ergonomic language

### Adoption Timeline

- 2026: Professional motion graphics and 2D video tools expected to migrate
- 2027: Full-scale AAA games and advanced 3D creation tools
- 65% of new apps already adopting WebGPU

### Migration Path

For existing WebGL projects:
- Three.js: Change 2 lines (renderer creation) to switch to WebGPU backend
- Babylon.js: Set engine to WebGPU mode; API remains identical
- PixiJS v8: WebGPU renderer available
- Phaser 4: Built on WebGPU from the ground up

---

## PWA for Installable Web Games

Progressive Web Apps provide installability (home screen icon, fullscreen, no browser chrome), offline capabilities via service workers, and multi-platform reach from a single codebase.

### Why PWA for Games

- **Installability** is the most important PWA feature for games — increases engagement and provides immersive fullscreen experience
- No app store review delays
- No 15-30% platform commission
- Update instantly by deploying to your server
- Single codebase for all platforms
- **HTTPS required** (or localhost for dev)

### Requirements

- Web app manifest (`manifest.json`) with name, icons, display mode
- Service worker for offline capability (optional for installation as of 2024)
- HTTPS hosting
- Responsive design for multiple screen sizes

### Distribution

- **Direct:** Share a URL. Users install from browser
- **PWABuilder:** Packages PWAs for Google Play Store, Microsoft Store, Meta Quest Store, and iOS App Store
- **TWA (Trusted Web Activity):** Wrap PWA as Android app for Play Store listing

### Limitations

- iOS Safari has limited PWA support (no push notifications until iOS 16.4, no background sync)
- Storage quotas vary by browser and platform
- No access to native APIs (Bluetooth, NFC, USB) in most browsers
- Performance ceiling below native apps

---

## Browser Game Distribution

| Platform | Scale | Revenue Model | Notes |
|---|---|---|---|
| **Poki** | 100M monthly players, 1B plays/month (June 2025), 600+ studios | Ad revenue share | Top developers went from $50K/yr to $1M/yr over 5 years. More selective on acceptance |
| **CrazyGames** | 20M players | Ad revenue share | HTML5/WebGL games. Less selective than Poki |
| **itch.io** | Largest indie platform | Dev chooses revenue share (default 90% to dev) | Creator Day: 0% platform fee for 24 hours. 15K+ projects participated Nov 2025 |
| **Newgrounds** | Legacy platform, still active | Ad revenue share | Strong community, especially for animation/game crossover |
| **Kongregate** | Declining | — | Much smaller than its peak, but still receives traffic |
| **GameJolt** | Growing indie platform | Tips + ad revenue | Good community features |
| **Arkadium** | Casual games | 75% revenue share | Focus on casual/puzzle audiences |
| **Gameflare** | Smaller platform | 50% cut | Less selective |

**Market size:** Global educational HTML5 game market projected at $8.7B by 2026 (28.3% CAGR from 2023).

**Submission Strategy for Maximum Revenue:**
1. **itch.io first** — validate gameplay, get feedback, no gatekeeping
2. **CrazyGames second** — broader acceptance, start earning ad revenue
3. **Poki third** — most selective but highest earning potential. Apply with polished game + metrics

---

## Mobile Game Development

### Cross-Platform Engines

| Engine | Strengths | Mobile-Specific Notes |
|---|---|---|
| **Unity** | Swiss army knife, deep plugin ecosystem, mature iOS/Android paths | Fee model revoked; returned to subscriptions with announced price increases in 2026. Largest mobile game engine market share |
| **Godot** | Free, open-source, lightweight, 2D+3D | Rapidly evolved post-Unity controversy. Good for 2D and moderate 3D. Mobile export stable |
| **Unreal Engine** | Robust networking, Epic Online Services, highest fidelity | Best for high-fidelity 3D games. Steeper learning curve. Heavier on mobile resources |
| **Flutter/Flame** | Top 3 cross-platform framework | Viable for hyper-casual, 2D platformers, puzzle games. Not suitable for performance-intensive 3D. Shares codebase with app UI |
| **Defold** | Lightweight, free, King-backed | Focused on 2D mobile. Small engine size, fast builds. Used in many mobile titles |

**GDC 2026 trend:** AI was the dominant theme — code generation, quality assurance, and on-device inference are the three dimensions entering mobile development workflows.

### Touch Input Design

**Core principles:**
- Minimum touch target: 44x44pt (Apple HIG) or 48x48dp (Material Design)
- Account for finger occlusion — don't put critical info under where the player touches
- Support both portrait and landscape (or choose one deliberately)
- Provide visual feedback for all touches (highlight, animation, haptic)
- Avoid simultaneous multi-finger gestures that conflict (e.g., pinch-to-zoom near a joystick)

**Common input patterns:**
| Pattern | Best For | Implementation |
|---|---|---|
| Virtual joystick | Movement in action games | Floating (appears where thumb touches) preferred over fixed |
| Tap-to-move | Strategy, RPG, point-and-click | Pathfinding required; show path preview |
| Swipe gestures | Casual, puzzle, card games | Set minimum swipe distance to avoid false triggers |
| Tilt/accelerometer | Racing, balance games | Always provide joystick alternative for accessibility |
| Drag and drop | Inventory, building, puzzle | Need clear visual affordance that items are draggable |

### Screen Scaling

- Design for a reference resolution (e.g., 1920x1080) and scale
- Use a "safe area" that fits all aspect ratios (16:9, 18:9, 19.5:9, 20:9)
- Account for notches and camera cutouts using platform safe area APIs
- Test on multiple real devices — emulators don't catch all scaling issues
- Consider landscape vs portrait early — changing later is expensive

### App Store Submission

**Apple App Store (iOS)**
- Requires $99/year Apple Developer account
- Review process: 24-48 hours average, can take up to a week
- Common rejection reasons: crashes, placeholder content, incomplete features, privacy violations
- Required: App Privacy details, age rating, screenshots for required device sizes
- In-app purchases require implementing StoreKit and server-side receipt validation

**Google Play Store (Android)**
- Requires $25 one-time Google Play Developer account
- Review process: hours to days
- Required: content rating questionnaire, data safety form, target API level compliance
- App Bundles (AAB) required (not APK) since August 2021
- Google Play Asset Delivery for large games (>150MB)

---

## Mobile Monetization

### Hybrid Monetization (Dominant Strategy)

Combining IAPs and ads together is the most effective approach in 2025-2026.

**Rewarded video ads:**
- Drive engagement rates 2-3x higher than interstitials
- Can boost IAP purchases by up to 6x (ironSource data)
- Best placed when players need help or are emotionally invested
- AI-driven rewards in 2025: different rewards based on player behavior, progression, churn risk
- Player perception: generally positive — players choose to watch

**Interstitial ads:**
- Full-screen ads between natural breaks (level complete, game over)
- Higher CPM than banners but can frustrate players
- Never show during gameplay or mid-action
- Frequency cap: 1 per 3-5 minutes maximum

**Banner ads:**
- Lowest CPM, lowest user disruption
- Constant screen real estate cost
- Best for: casual games with low per-user revenue expectations

### IAP Design Principles

- Design progression systems, difficulty curves, and reward pacing first
- Then insert IAPs where they feel natural
- Designing the store before gameplay is a common mistake
- Most revenue comes from "whales" (top 2-5% of spenders) — but ethical design serves all players
- Consumables (coins, lives) vs Non-consumables (characters, skins) vs Subscriptions (battle pass, VIP)

### Fair Play Movement

Players actively reward games with ethical monetization and punish predatory practices via Reddit, Discord, and social media. Key principles:
- No pay-to-win in competitive modes
- All gameplay content accessible without purchase (cosmetics-only IAP)
- Transparent odds for gacha/lootbox mechanics (legally required in many jurisdictions)
- No artificial difficulty spikes designed to push purchases

---

## Mobile Performance and Optimization

### Battery and Thermal Management

- **Thermal monitoring is critical:** GPU/CPU heat causes frequency throttling, which degrades both performance and battery drain
- **Dynamic resolution scaling:** Reduce resolution when thermal throttling approaches, maintaining frame rate
- **Adaptive frame rates:** Menus don't need 60Hz (drop to 10Hz for idle moments). No benefit running above target frame rate — only wastes power
- **Aggressive LOD systems:** Minimize overdraw, use simplified shaders on mobile
- **Platform APIs:** Android Game Mode API and Game State API enable prioritizing performance or battery life based on user settings

### Mobile-Specific Optimization Techniques

**Rendering:**
- Use texture compression formats (ASTC for modern, ETC2 for broad support)
- Minimize draw calls — batching and atlasing are critical on mobile GPUs
- Avoid transparency overdraw (mobile GPUs use tile-based rendering, transparency is expensive)
- Use simplified shaders — mobile GPUs have limited ALU

**Memory:**
- Mobile devices have 2-6GB RAM shared between OS and apps
- Budget for 500MB-1.5GB maximum game memory usage
- Unload unused assets aggressively (scene transitions, background loading)
- Texture streaming for open-world games

**CPU:**
- Mobile CPUs throttle aggressively under sustained load
- Profile on actual devices, not desktop
- Avoid GC pressure — object pooling for frequently created/destroyed objects
- Use fixed timestep with interpolation (not variable timestep)

**Storage:**
- Initial download should be <150MB (Google Play limit without Play Asset Delivery)
- Use on-demand asset downloading for additional content
- Compressed audio (OGG) and textures (ASTC/ETC2) to minimize APK/IPA size

---

## Cross-Platform Input Abstraction

### Design Pattern

Define abstract actions (Jump, Shoot, Pause, MenuUp, MenuDown, Confirm, Cancel) and map each input type to these actions. This avoids hardcoding device-specific inputs and enables:

- Seamless input switching mid-game (player plugs in controller)
- Key remapping for all input types
- Dynamic button prompt switching (show keyboard icons vs controller icons)
- Consistent behavior across platforms

### Input-Specific Considerations

**Keyboard/Mouse:**
- Normalize keydown, keyup, mousedown, pointer events across browsers
- Handle focus loss (tab switch, alt-tab) gracefully — pause or release all keys
- Support WASD and arrow keys by default
- Mouse sensitivity settings for camera control

**Touch:**
- Map multi-touch gestures (swipe, pinch) to actions
- Always provide on-screen button alternatives for gestures
- Floating virtual joystick (appears where thumb touches) is preferred over fixed position
- Dead zones for virtual joysticks (prevent jitter near center)

**Gamepad:**
- Poll via Gamepad API (browser) or engine-native API
- Support dead zones for analog sticks (0.15-0.25 typical)
- Support multiple controllers for local multiplayer
- Handle connect/disconnect events gracefully

**UI Adaptation:**
- Switch button prompts dynamically based on detected input type
- Use input buffering and debouncing to prevent missed presses under load
- Allow remapping for all input types
- Store remapping per-device-type (keyboard bindings independent of controller bindings)

### Libraries

- **Gainput** (C++) — cross-platform input library
- **universal-game-controller** (JS) — browser gamepad abstraction
- Most game engines (Unity, Godot, Unreal) have built-in input action mapping systems

---

## Console Submission Process

### Registration

**Nintendo:**
- Apply to Nintendo Developer Portal
- May require company name/website and project description
- Access SDKs and order dev kits after approval
- Switch 2 dev kits accessible but Nintendo may reject games to prevent shovelware
- Most selective of the three platform holders

**PlayStation:**
- Register via PlayStation Partner Program
- Access SDKs, dev kits, platform tools
- More accessible than Nintendo, less than Xbox

**Xbox:**
- Join ID@Xbox program for indies
- Most accessible program — actively courts indie developers
- Dev kit functionality available on retail Xbox consoles (Dev Mode)

### Certification Requirements

Each platform has Technical Requirement Checklists (TRCs):
- Save system compliance (auto-save behavior, cloud saves)
- Controller disconnect handling
- Suspend/resume behavior
- Achievement/trophy implementation
- Network error handling
- Content rating (ESRB, PEGI, CERO)
- Accessibility features (increasingly required)

### Timeline and Costs

- **Dev kits:** $500-5,000+ depending on platform
- **Certification cycles:** 1-4 weeks per submission
- **Failure/resubmission:** Fix issues and resubmit (additional 1-4 weeks each time)
- **Store assets:** Screenshots, trailers, descriptions, age ratings (prepare early)
- **Updates require re-certification** — factor this into patch cadence

### Practical Advice for Indies

- Xbox first (ID@Xbox, lowest barrier)
- Steam as primary revenue (no certification, fastest iteration)
- Nintendo/PlayStation only after proven market fit
- Budget 2-3 months for certification process per platform
- Hire a compliance consultant if budget allows — saves failed submissions

---

## Platform Decision Guide

### When to Target Web/Browser

**Choose web when:**
- Maximum reach matters (no app store, no install friction, link-shareable)
- 2D or moderate-complexity 3D (WebGPU closes the 3D gap but is not AAA-level yet)
- Rapid iteration and deployment (push updates instantly, no store review)
- Ad-based or hybrid monetization (CrazyGames, Poki, itch.io distribution)
- Prototyping or game jams (Phaser 3 for 2D, Babylon.js for 3D)

**Tradeoffs:**
- No raw UDP networking (WebSocket TCP or WebRTC only)
- No filesystem access; limited offline capabilities
- Audio autoplay restrictions
- Mobile browser performance varies significantly
- Gamepad support inconsistent

**Distribution:** itch.io (flexible revenue share), Poki (curated, high traffic), CrazyGames (broad acceptance), PWA (installable, app store via PWABuilder)

### When to Target Native Mobile

**Choose native when:**
- Performance-critical 3D or physics-heavy gameplay
- Platform-specific features needed (push notifications, achievements, cloud saves, haptics)
- IAP-centric monetization requiring App Store/Google Play
- Offline-first gameplay requirement
- Target audience expects "app" experience

**Tradeoffs:**
- App store review delays (days to weeks)
- 15-30% platform commission on IAP
- Must handle two codebases or use cross-platform engine (Unity/Godot)
- Battery and thermal management is a first-class concern

**Engine choice:** Unity (broadest ecosystem, but pricing changes), Godot (free, open-source, good for 2D and moderate 3D), Flutter/Flame (casual/puzzle only)

### When to Target Console

**Choose console when:**
- Premium game experience justified by console audience expectations
- Publisher relationship or established indie track record
- Budget for dev kits ($500-5,000+) and certification cycles (1-4 weeks per submission)

**Tradeoffs:**
- Dev kit acquisition and NDA requirements
- Certification is strict (platform TRCs)
- Updates require re-certification
- Xbox (ID@Xbox) is most accessible for indies; Nintendo is most selective

### When to Target Desktop (Steam)

**Choose Steam when:**
- Premium pricing model ($10-60 games)
- Complex gameplay that benefits from keyboard/mouse or controller
- Modding community potential (Steam Workshop)
- Fastest iteration cycle (no certification, instant updates)
- Established discovery mechanism (wishlists, sales events, curator system)

**Tradeoffs:**
- 30% revenue share (25% after $10M, 20% after $50M)
- Crowded marketplace — visibility requires marketing
- Refund policy (under 2 hours playtime)
- Linux/macOS support expectations

### Cross-Platform Strategy

For maximum reach with manageable complexity:

1. **Start web** — validate gameplay with zero-friction distribution, use Phaser 3 (2D) or Babylon.js (3D)
2. **Add PWA** — gain installability and home screen presence without app store overhead
3. **Add Steam** — if game has depth for premium pricing, port to desktop
4. **Port to mobile** — if metrics justify, use engine with web export (Godot has web export, Unity WebGL)
5. **Console last** — only after proven market fit and revenue

---

## Networking Stack Recommendations

### By Game Type

| Game Type | Transport | Server | Architecture |
|---|---|---|---|
| **Turn-based (chess, cards)** | WebSocket | Lambda/Workers or Colyseus | Simple state sync, no prediction needed |
| **Casual real-time (browser .io)** | WebSocket or WebRTC | Colyseus or Durable Objects | Basic interpolation, client-authoritative OK for casual |
| **Competitive real-time (FPS, MOBA)** | UDP/ENet or WebRTC | Dedicated server (Edgegap/self-hosted) | Authoritative server + prediction + reconciliation + lag compensation |
| **Fighting/action (latency-critical)** | UDP (GGPO) or WebRTC | P2P with relay fallback | Rollback netcode, deterministic simulation |
| **MMO/large world** | TCP + UDP hybrid | Custom dedicated server | Area of interest management, snapshot + delta compression |
| **Co-op PvE** | WebSocket or ENet | Colyseus/Nakama or listen server | Relaxed authority OK, host migration desirable |
| **Mobile casual** | WebSocket | Firebase/Supabase | Async-friendly, low infrastructure cost |
| **Battle royale** | UDP/ENet | Dedicated (Edgegap) | Heavy network culling, snapshot interpolation, high tick rate |

### Solo Dev Quickstart Path

1. **Prototype:** Colyseus (Node.js) + WebSocket. Fastest from zero to multiplayer. Works in browser
2. **Add features:** Nakama if you need leaderboards, matchmaking, player accounts, social
3. **Scale:** Edgegap for dedicated hosting when self-hosted VPS hits limits
4. **Optimize:** Add delta compression, client prediction, area of interest management as needed

### Cost Estimation for Small Indie Games

| Scale | Infrastructure | Monthly Cost |
|---|---|---|
| Prototype (10 CCU) | Free tier (Colyseus on free VPS, or Photon free 100 CCU) | $0 |
| Early access (100 CCU) | Small VPS (2 vCPU, 4GB RAM) | $20-40 |
| Launch (1,000 CCU) | Medium VPS or Edgegap | $100-300 |
| Growing (10,000 CCU) | Multiple servers + load balancer | $500-2,000 |
| Success (100K+ CCU) | Cloud auto-scaling or Edgegap enterprise | $5,000+ |

---

## Key Takeaways

- **Authoritative server with client-side prediction is the gold standard** for competitive multiplayer. Rollback netcode (GGPO) extends this further by providing near-lagless online play, originally for fighting games but broadly applicable. Both techniques are well-documented with free, open-source implementations available

- **WebGPU is production-ready as of Nov 2025** with 70% browser support and 15-30x performance gains over WebGL. This substantially narrows the capability gap between browser games and native, especially for 3D. Three.js and Babylon.js already support it with trivial migration paths

- **The dedicated game server hosting landscape is consolidating** — both Hathora and Unity Multiplay shut down in 2026, leaving Edgegap as the primary indie option. Self-hosted solutions (Colyseus for Node.js, Nakama for Go) remain strong open-source alternatives. Cloudflare Durable Objects offer a compelling serverless edge option for lighter-weight multiplayer

- **Web game distribution is a viable, growing market** — Poki serves 1 billion plays/month, top developers earn $1M/year, and the educational HTML5 game market is projected at $8.7B by 2026. Combined with PWA installability and WebGPU, browser games are increasingly competitive with native mobile

- **Mobile monetization has shifted to hybrid models** with ethical design expectations. Rewarded video ads (2-3x engagement vs interstitials, up to 6x IAP boost) are the bridge between ad revenue and purchase revenue. Players actively punish predatory monetization

- **Start simple, scale up.** Colyseus + WebSocket gets you to multiplayer in a day. Add prediction, compression, and dedicated hosting only when scale demands it. Over-engineering networking before you have players is the classic indie trap

---

## References

- Gabriel Gambetta — [Client-Server Game Architecture](https://www.gabrielgambetta.com/client-server-game-architecture.html) (prediction, reconciliation, interpolation, lag compensation)
- Glenn Fiedler — [Gaffer on Games](https://gafferongames.com/) (lockstep, snapshot interpolation, networking physics)
- Valve Developer Community — [Source Multiplayer Networking](https://developer.valvesoftware.com/wiki/Source_Multiplayer_Networking) (tick rate, interpolation, lag compensation)
- GGPO — [ggpo.net](https://www.ggpo.net) (rollback netcode)
- Colyseus — [docs.colyseus.io](https://docs.colyseus.io/)
- Heroic Labs / Nakama — [heroiclabs.com/nakama](https://heroiclabs.com/nakama/)
- Edgegap — [edgegap.com](https://edgegap.com/)
- Photon Engine — [photonengine.com](https://www.photonengine.com/)
- WebGPU — [web.dev/blog/webgpu-supported-major-browsers](https://web.dev/blog/webgpu-supported-major-browsers)
- Poki — [developers.poki.com](https://developers.poki.com/)

---

*Sources: 25+ web searches across multiplayer architecture, netcode patterns, server solutions, browser game frameworks, mobile development, monetization, WebGPU adoption, and platform submission processes. Expanded with implementation details, cost modeling, and practitioner-level guidance.*
