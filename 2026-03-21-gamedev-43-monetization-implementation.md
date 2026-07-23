# Game Monetization Implementation Patterns

**Date:** 2026-03-21
**Type:** Deep Research
**Domain:** Game Development — Monetization Engineering
**Confidence:** High (multiple official docs, SDKs, and peer-reviewed sources)
**Cynefin:** Complicated (known patterns, requires expertise to implement correctly)

---

## BLUF

Game monetization implementation spans six major technical domains: platform IAP integration (Godot/Unity/Steam), ad SDK mediation, server-side receipt validation, virtual economy systems, battle pass progression, and external funding platform integration. Each has well-established patterns, open-source tooling, and critical anti-fraud requirements. The biggest implementation risk is not the code — it is choosing the wrong monetization model for your game's genre and audience, then over-engineering the technical plumbing before validating player willingness to pay.

---

## Table of Contents

1. [In-App Purchase Implementation](#1-in-app-purchase-implementation)
   - 1.1 Godot Android (Google Play Billing)
   - 1.2 Godot iOS (StoreKit 2)
   - 1.3 Unity IAP (Cross-Platform)
   - 1.4 Steam DLC and Microtransactions
2. [Ad SDK Integration](#2-ad-sdk-integration)
   - 2.1 AdMob (Google)
   - 2.2 Unity Ads
   - 2.3 IronSource / LevelPlay Mediation
   - 2.4 Rewarded Video Patterns
3. [Receipt Validation and Anti-Fraud](#3-receipt-validation-and-anti-fraud)
   - 3.1 Apple StoreKit 2 — JWS Signed Transactions
   - 3.2 Google Play — RTDN and Server Validation
   - 3.3 Common Fraud Vectors
   - 3.4 Open-Source Validation Tools
4. [Virtual Currency and Economy Systems](#4-virtual-currency-and-economy-systems)
   - 4.1 Dual-Currency Architecture
   - 4.2 Sources and Sinks
   - 4.3 Inflation Control
   - 4.4 Player-Driven Economies
   - 4.5 Unity Economy Service
5. [Battle Pass and Season Pass Implementation](#5-battle-pass-and-season-pass-implementation)
   - 5.1 Core Architecture
   - 5.2 XP Progression Formulas
   - 5.3 Reward Track Design
   - 5.4 Seasonal Lifecycle
   - 5.5 Unity Cloud Code Implementation
6. [External Funding: Patreon, Ko-fi, itch.io](#6-external-funding-patreon-ko-fi-itchio)
   - 6.1 Patreon API Integration
   - 6.2 Ko-fi Integration
   - 6.3 itch.io Integration
7. [Ethical Monetization Patterns](#7-ethical-monetization-patterns)
   - 7.1 Regulatory Landscape (Loot Boxes)
   - 7.2 Ethical Design Principles
   - 7.3 Anti-Pattern Catalog
8. [Implementation Decision Matrix](#8-implementation-decision-matrix)
9. [Sources](#9-sources)

---

## 1. In-App Purchase Implementation

### 1.1 Godot Android (Google Play Billing)

**Plugin:** `GodotGooglePlayBilling` — official first-party plugin maintained by Godot SDK Integrations.
**Compatibility:** Godot 4.2+, Google Play Billing Library v7+.
**Repo:** [godot-sdk-integrations/godot-google-play-billing](https://github.com/godot-sdk-integrations/godot-google-play-billing)

**Setup Steps:**
1. Enable plugin: Project > Project Settings > Plugins > GodotGooglePlayBilling
2. Enable Custom Build: Project > Export > Android > gradle/use_gradle_build
3. Create products in Google Play Console (consumable, non-consumable, or subscription)
4. Query products via `querySkuDetails()` in GDScript
5. Launch purchase flow via `purchase(sku)`
6. Handle callbacks: `connected`, `disconnected`, `purchase_updated`, `purchase_error`

**Critical Requirement — Acknowledgment:**
All purchases MUST be acknowledged within 3 days or Google automatically refunds them. This is a Google Play Billing Library requirement, not optional. For consumables, call `consumePurchase(purchaseToken)`. For non-consumables, call `acknowledgePurchase(purchaseToken)`.

**GDScript Pattern:**
```gdscript
# Simplified flow — actual implementation needs full error handling
var billing = Engine.get_singleton("GodotGooglePlayBilling")

func _ready():
    billing.connect("connected", _on_connected)
    billing.connect("purchase_updated", _on_purchase_updated)
    billing.startConnection()

func _on_connected():
    billing.querySkuDetails(["coin_pack_100"], "inapp")

func _on_purchase_updated(purchases):
    for purchase in purchases:
        if purchase.purchase_state == 1:  # PURCHASED
            # Validate server-side, then:
            billing.consumePurchase(purchase.purchase_token)
```

**Alternative Plugin:** `Android Billing Godot Plugin` (Asset Library #3068) — community-maintained, wraps Billing Library v7.

**Recent Development (2026):** OpenIAP v1.3.11 adds official Godot Engine support with full GDScript type support, providing a cross-platform abstraction layer.

### 1.2 Godot iOS (StoreKit 2)

**Plugin Options (2026):**

| Plugin | StoreKit Version | Godot Compat | Language |
|--------|-----------------|--------------|----------|
| `godot-store-kit` (atlasapplications) | StoreKit 2 | 4.5.1 | Swift (SwiftGodot 0.74.0) |
| `godot_ios_plugin_iap` (hrk4649) | StoreKit 1 | 4.x | ObjC/Swift |
| `godot-ios-plugins/inappstore` | StoreKit 1 | 3.x–4.x | ObjC |
| OpenIAP | StoreKit 2 | 4.x | Cross-platform |

**Recommended:** `godot-store-kit` for new projects targeting iOS 17+, macOS 14+, visionOS 1.0+.

**Architecture:** The Swift extension converts native Swift StoreKit 2 classes into Godot Engine classes. GDScript and C# interact with these wrapped classes directly.

**API Pattern:**
- Call plugin singleton's `request(method_name, params_dict)` method
- Returns 0 on success, 1 on failure
- All async responses come back via a `response` signal
- Supports consumables, non-consumables, and auto-renewable subscriptions

**StoreKit 2 Advantages Over StoreKit 1:**
- Native async/await in Swift (no completion handler hell)
- JWS-signed transactions (server validation without receipt blobs)
- Transaction.updates stream for real-time purchase state monitoring
- Built-in revocation and refund detection

### 1.3 Unity IAP (Cross-Platform)

**Package:** `com.unity.purchasing` (Unity In-App Purchasing)
**Platforms:** iOS App Store, Google Play, Amazon Appstore, Mac App Store, Microsoft Store
**Status (2025):** At Unite 2025, Epic announced Unity's IAP SDK will extend to Unreal Engine developers — indicating the SDK's maturity and cross-engine ambition.

**Product Types:**
- **Consumable:** Can be purchased repeatedly (coins, gems, lives). App must track consumption.
- **Non-Consumable:** One-time purchase (ad removal, level packs). Store tracks ownership.
- **Subscription:** Recurring (VIP access, season pass). Store manages billing cycle.

**Implementation Architecture:**

```
[Unity Client]
    |
    v
[IStoreListener] -- OnInitialized() / OnInitializeFailed()
    |                ProcessPurchase() / OnPurchaseFailed()
    v
[StoreController] -- InitiatePurchase(productId)
    |
    v
[Platform Store SDK] -- Google Play / App Store / etc.
    |
    v
[Your Backend Server] -- Receipt validation (recommended)
```

**Code Pattern (C# — Unity 6+):**
```csharp
// Product definition
var catalog = new CatalogProvider();
catalog.AddProduct("100_gold_coins", ProductType.Consumable,
    new StoreSpecificIds() {
        {"100_gold_coins_google", GooglePlay.Name},
        {"100_gold_coins_apple", MacAppStore.Name}
    });

// Purchase handling
m_StoreController.OnPurchasePending += OnPurchasePending;
m_StoreController.OnPurchasesFetched += OnPurchasesFetched;
await m_StoreController.Connect();

// Entitlement check for non-consumables
private void OnPurchasesFetched(Orders orders) {
    foreach (var order in orders.ConfirmedOrders) {
        var product = order.CartOrdered.Items().FirstOrDefault()?.Product;
        if (product?.definition.type != ProductType.Consumable) {
            MarkAsEntitled(product);
        }
    }
}
```

**Codeless IAP:** Unity also provides a no-code IAP setup via the `IAP Button` component — useful for prototyping, not recommended for production due to limited control.

**Receipt Validation:** Unity provides both local validation (via `CrossPlatformValidator`) and server-side validation approaches. Server-side is strongly recommended for any game with meaningful revenue.

### 1.4 Steam DLC and Microtransactions

Steam offers two distinct monetization paths: DLC (downloadable content) and Microtransactions (in-game purchases).

#### DLC Implementation

**Creating DLC:**
1. Navigate to base game's "All Associated Packages, DLC, Demos And Tools"
2. Click "Add New DLC" — generates a new App ID
3. Configure in Steamworks Settings > General
4. Optionally check "Disable Steam automatically downloading this DLC"
5. Add DLC to appropriate packages (Store, Retail, Beta, Dev Comp)

**Two Distribution Methods:**

| Method | Use Case | API Check |
|--------|----------|-----------|
| **Content-gated** (files in base game depot) | All players see content, only owners use it (RTS units, MP skins) | `ISteamApps::BIsDlcInstalled(appId)` |
| **Separate depot** | Large content packs, only downloaded by owners | Automatic — Steam handles download |

**Overlay Store Integration:**
```cpp
// Show all DLC for your game
SteamFriends()->ActivateGameOverlayToStore(yourAppId, k_EOverlayToStoreFlag_None);

// Show specific DLC
SteamFriends()->ActivateGameOverlayToStore(dlcAppId, k_EOverlayToStoreFlag_None);
```

When a user purchases DLC, Steam automatically: downloads content, shows in-game notification, fires `DlcInstalled_t` callback to your game.

#### Microtransactions (In-Game Purchases)

**Architecture:** Server-to-server via `ISteamMicroTxn` Web API. Your game client never handles money directly.

**Transaction Flow:**
```
[Game Client] --(user wants to buy)--> [Your Purchase Server]
    |                                        |
    |                                        v
    |                               ISteamMicroTxn/InitTxn
    |                               (orderid, steamid, items[])
    |                                        |
    |                                        v
    |                               [Steam Overlay Prompt]
    |<--(user approves in overlay)----------/
    |                                        |
    v                                        v
[Game grants item]              ISteamMicroTxn/GetReport
                                (poll for settlement status)
```

**Key API Methods:**
- `InitTxn` — Creates a shopping cart with items, descriptions, and prices. You supply a unique 64-bit Order ID.
- `FinalizeTxn` — Completes the transaction after user authorization.
- `GetReport` — Reconciles settlement status. Must be called at least daily; can be called as often as every minute.
- `QueryTxn` — Query status of a specific transaction by Order ID.
- `RefundTxn` — Issue a refund for a completed transaction.

**Important:** `GetReport` returns ALL transactions for your appID, including subscription renewals and cancellations. It is the canonical source of truth for reconciliation.

**Open-Source Reference:** [jasielmacedo/steam-microtransaction-api](https://github.com/jasielmacedo/steam-microtransaction-api) — intermediate API server for handling Steam microtransactions, compatible with Unity, Unreal, and Godot.

---

## 2. Ad SDK Integration

### 2.1 AdMob (Google)

**Platforms:** Android, iOS
**Ad Formats:** Banner, Interstitial, Rewarded Video, Rewarded Interstitial, Native, App Open

**Integration with Godot:**
- **Plugin:** [poingstudios/godot-admob-plugin](https://github.com/poingstudios/godot-admob-plugin) — native AdMob integration for Godot (Android/iOS), supports GDScript and C#
- Setup: Import plugin, configure Ad Unit IDs, initialize SDK in `_ready()`
- GDScript: `$AdMob.load_rewarded_video()` then `$AdMob.show_rewarded_video()`

**Integration with Unity:**
- **Package:** Google Mobile Ads Unity Plugin (`com.google.ads.mobile`)
- Initialize once at app launch: `MobileAds.Initialize(initStatus => {})`
- Load rewarded ad: `RewardedAd.Load(adUnitId, adRequest, callback)`
- Show with reward callback: `rewardedAd.Show(reward => { GrantReward(reward.Amount); })`
- Server-Side Verification (SSV): Set `ServerSideVerificationOptions` before showing

**AdMob Best Practices for Games:**
- Place interstitials at natural breaks (between levels, after death screen) — never during gameplay flow
- Rewarded ads: offer clear value proposition ("Watch ad for 2x coins")
- Cap frequency: 3-5 interstitials per session max, unlimited rewarded (player-initiated)
- Test with test Ad Unit IDs during development (production IDs in test = account ban risk)

### 2.2 Unity Ads

**Integration:** Built into Unity Editor via Services window
**Advantage:** No external SDK needed for Unity projects; deep engine integration
**Formats:** Rewarded Video, Interstitial, Banner
**Revenue Model:** eCPM-based, fills well for gaming audiences

**Setup:**
1. Enable Unity Ads in Services window
2. Get Game ID from Unity Dashboard
3. Initialize: `UnityAds.Initialize(gameId, testMode, this)`
4. Load: `UnityAds.Load(placementId, this)`
5. Show: `UnityAds.Show(placementId, this)`
6. Handle reward in `OnUnityAdsShowComplete` callback

### 2.3 IronSource / LevelPlay Mediation

**What It Solves:** Single-SDK integration to access multiple ad networks simultaneously, maximizing fill rate and eCPM.

**Two Delivery Models:**

| Model | How It Works | Best For |
|-------|-------------|----------|
| **Waterfall** | Networks prioritized by historical eCPM; highest gets first fill opportunity | Predictable revenue, simpler setup |
| **In-App Bidding** | Networks bid in real-time per impression; highest bidder wins | Maximum revenue, dynamic pricing |

**Best Practice:** Never mix bidding and non-bidding for the same network in the same waterfall. Use multiple bidding networks for competition.

**Floor Price:** Set a minimum acceptable bid to control inventory quality. Any bid below floor is excluded from auction.

**Mediation Setup Steps:**
1. Register with IronSource / LevelPlay dashboard
2. Add ad network SDKs as mediation partners (AdMob, Meta Audience Network, Unity Ads, etc.)
3. Configure waterfall order OR enable bidding per network
4. Import IronSource SDK + adapter for each mediated network
5. Initialize mediation in app startup
6. A/B test configurations to find optimal setup

**Key Mediation Partners (2026):** AdMob, Meta Audience Network, Unity Ads, AppLovin, Vungle, Chartboost, Pangle, Mintegral, InMobi, Liftoff

### 2.4 Rewarded Video Implementation Patterns

Rewarded video is the highest-performing ad format for games — highest eCPM, highest user satisfaction, and lowest churn impact when implemented correctly.

**Design Patterns:**

| Pattern | Example | When to Use |
|---------|---------|-------------|
| **Currency Multiplier** | "Watch to double your coins" | After level completion |
| **Extra Life** | "Watch to continue" | After game over |
| **Time Skip** | "Watch to skip 4-hour timer" | Idle/builder games |
| **Premium Trial** | "Watch to try premium car for 24h" | Racing/vehicle games |
| **Loot Enhancement** | "Watch to open bonus chest" | RPG/loot games |
| **Narrative Depth** | "Watch to unlock side story" | Story-driven games |

**Implementation Rules:**
1. Always opt-in — never force a rewarded ad
2. Make the reward visible BEFORE the player commits to watching
3. Grant reward immediately after completion — no delay
4. Handle ad-not-available gracefully (fallback to a smaller free reward or hide the button)
5. Cap at 5-8 rewarded views per day to prevent burnout (varies by game)
6. Track reward-to-conversion: do rewarded ad viewers convert to IAP buyers? (Often yes — 2-3x higher IAP rate)

**Revenue Benchmarks (2025-2026):**
- Rewarded video eCPM: $10-30 (US, Tier 1), $2-8 (global average)
- Interstitial eCPM: $5-15 (US), $1-5 (global)
- Banner eCPM: $0.50-3 (US), $0.10-1 (global)
- Ad monetization can recoup 20-50% of development costs within 6 months if implemented correctly

---

## 3. Receipt Validation and Anti-Fraud

### 3.1 Apple StoreKit 2 — JWS Signed Transactions

**Architecture Shift:** StoreKit 2 replaced the legacy `verifyReceipt` endpoint with JWS (JSON Web Signature) signed transactions. This is a fundamental improvement.

**How JWS Validation Works:**

```
[iOS App] --(JWS Compact Serialization string)--> [Your Server]
    |                                                    |
    |                                                    v
    |                                        Extract x5c header (cert chain)
    |                                        Verify cert chain against Apple CA
    |                                        Verify JWS signature with leaf cert
    |                                        Decode payload (transaction data)
    |                                        Check bundleId, productId, env
    |                                                    |
    v                                                    v
[Grant entitlement]                          [Store transaction in DB]
```

**Validation Steps:**
1. Client sends `jwsRepresentation` (JWS Compact Serialization) to your server
2. Server extracts the `x5c` header — contains X.509 certificate chain
3. First certificate in chain contains the public key for signature verification
4. Validate certificate chain against Apple's root CA certificates (downloadable from apple.com/certificateauthority/)
5. Verify JWS signature using leaf certificate's public key
6. Decode JSON payload — contains `transactionId`, `productId`, `bundleId`, `purchaseDate`, `environment`
7. Validate `environment` matches production (not sandbox)
8. Store `transactionId` in your database to prevent replay attacks

**App Store Server API:** For additional validation, call:
- `GET /inApps/v1/transactions/{transactionId}` — get transaction details
- `GET /inApps/v2/subscriptions/{transactionId}` — subscription status
- Responses are also JWS-signed (`signedTransactionInfo` key)

**Server Libraries:** Apple provides official App Store Server Library for Python, Node.js, Java, and Swift to handle JWS verification automatically.

### 3.2 Google Play — RTDN and Server Validation

**Google Play Developer API Validation:**

```
[Android App] --(purchaseToken)--> [Your Server]
    |                                    |
    |                                    v
    |                      Call Purchases.products.get()
    |                      or Purchases.subscriptions.get()
    |                      (Google Play Developer API)
    |                                    |
    |                                    v
    |                      Verify: purchaseState, orderId,
    |                      packageName, productId, not consumed
    |                                    |
    v                                    v
[Grant entitlement]          [Acknowledge purchase via API]
```

**Real-Time Developer Notifications (RTDN):**
- Uses Google Cloud Pub/Sub for instant push notifications
- Fires on: purchase, renewal, cancellation, hold, pause, resume, revocation
- Your server subscribes to a Pub/Sub topic and processes messages
- RTDN tells you WHAT changed; you must call the Developer API to get the full state
- Call Developer API after every RTDN to reconcile

**RTDN Setup:**
1. Create Google Cloud Pub/Sub topic
2. Configure RTDN in Google Play Console (Settings > Account > Notifications)
3. Set up subscription (push to your webhook URL or pull via client library)
4. Implement message handler: parse notification type, call appropriate API endpoint, update your backend

**Critical:** RTDN alone is NOT sufficient for validation. It tells you a state changed but does not provide the complete purchase data. Always follow up with a Developer API call.

### 3.3 Common Fraud Vectors

| Attack | Description | Mitigation |
|--------|-------------|------------|
| **Fake Receipt** | Client sends fabricated purchase data | Server-side validation against store API |
| **Receipt Replay** | Valid receipt reused across accounts | Store `transactionId`/`orderId` in DB, reject duplicates |
| **Receipt Sharing** | One valid receipt distributed to many users | Bind receipt to user ID server-side |
| **Jailbreak/Root** | Modified client bypasses purchase flow | Server-side validation (client cannot be trusted) |
| **Refund Abuse** | Buy, receive item, then refund | Monitor RTDN/App Store notifications for refunds; revoke entitlement |
| **Proxy Manipulation** | MITM attack modifies purchase response | TLS pinning + server-side validation |
| **Subscription Fraud** | Manipulate subscription state locally | Only trust server-side subscription status |

**Golden Rule:** Never trust the client. All purchase decisions must be validated server-side before granting entitlements.

### 3.4 Open-Source Validation Tools

| Tool | Platform | Engine | Notes |
|------|----------|--------|-------|
| **Nakama** (Heroic Labs) | Apple, Google, Huawei | Any | Server-side validation with replay protection built-in |
| **Receipt Validator** (Unity Asset Store #217706) | Apple, Google | Unity | Secure server-side validation plugin |
| **Receipt Validator** (Godot Asset Library #2817) | Apple, Google | Godot | Server-side IAP validation for Godot |
| **RevenueCat** | Apple, Google, Amazon, Stripe | Any | SaaS — handles validation, entitlements, analytics |
| **Adapty** | Apple, Google | Any | SaaS — receipt validation + subscription analytics |
| **steam-microtransaction-api** | Steam | Any | Open-source intermediate API for Steam MTX |

**Recommendation:** For indie developers without backend expertise, RevenueCat or Adapty provide the fastest path to production-grade validation. For custom backends, Nakama is the strongest open-source option.

---

## 4. Virtual Currency and Economy Systems

### 4.1 Dual-Currency Architecture

The industry-standard pattern is a **dual-currency system**:

| Currency Type | Name Examples | Source | Purpose |
|--------------|---------------|--------|---------|
| **Soft Currency** | Gold, Coins, Silver | Gameplay (quests, kills, levels) | Basic progression, common purchases |
| **Hard Currency** | Gems, Diamonds, Crystals | Real money (IAP) | Premium items, time skips, cosmetics |

**Design Rules:**
- Soft currency: abundant, easy to earn, many sinks
- Hard currency: scarce, primarily purchased, high-value items only
- Conversion: allow hard-to-soft (gems buy gold), NEVER soft-to-hard (prevents devaluation)
- Display: always show both currencies in UI; never hide costs
- Odd pricing: sell gem packs at 500/1100/2500/5500 — items cost 450/1000/2400 to encourage "just one more pack"

**Anti-Pattern:** Single currency that serves both roles creates either inflation (too easy to earn) or paywall feeling (too hard to earn).

### 4.2 Sources and Sinks

**Sources (Currency Inflow):**
- Quest/mission completion
- Enemy drops
- Daily login rewards
- Achievement unlocks
- Ad watching (rewarded video)
- IAP purchase
- Event participation
- Idle/offline generation

**Sinks (Currency Outflow):**
- Item/equipment purchase
- Upgrade costs (exponential scaling)
- Repair/maintenance costs
- Crafting material consumption
- Gacha/loot box pulls
- Trading fees/taxes
- Consumable items (potions, boosts)
- Premium cosmetics
- Auction house listing fees
- Fast-travel or teleport costs
- Guild/clan contributions
- Respec/reset fees

**Balance Equation:**
```
Currency Health = Total Sinks per Session / Total Sources per Session

Target ratio: 0.8-1.2 (slight surplus keeps players feeling rewarded)
Below 0.6: inflation — prices feel meaningless
Above 1.5: deflation — players feel punished
```

### 4.3 Inflation Control

**The Problem:** In games with persistent economies, currency is created from nothing by every player action. With millions of players farming currency simultaneously, the money supply explodes and devalues everything.

**Control Mechanisms:**

| Mechanism | How It Works | Example |
|-----------|-------------|---------|
| **Exponential Upgrade Costs** | Each upgrade costs significantly more | Lvl 1: 100g, Lvl 2: 300g, Lvl 3: 900g |
| **Transaction Tax** | Flat or % tax on player-to-player trades | 5% auction house fee (WoW, FFXIV) |
| **Repair/Durability** | Equipment degrades, costs currency to fix | Death costs 10% of held gold |
| **Prestige Sinks** | Ultra-expensive vanity items | 5M gold mount (WoW Brutosaur) |
| **Time-Limited Offers** | Rotating shop with premium prices | Fortnite item shop |
| **Dynamic Pricing** | Server adjusts prices based on money supply | Automatic price inflation matching |
| **PVP Staking** | Players bet currency against each other | Winner takes losers' stake minus house cut |
| **Seasonal Resets** | Partial or full currency reset each season | Diablo seasons |

**Monitoring Pattern:**
```
Track daily:
  - Total currency created (all sources)
  - Total currency destroyed (all sinks)
  - Net currency change
  - Average player wallet size
  - Median vs. mean (Gini coefficient for wealth inequality)

Alert when:
  - Net creation > 120% of net destruction for 7 consecutive days
  - Top 1% holds > 50% of total currency
  - Median wallet doubles in < 30 days
```

### 4.4 Player-Driven Economies

For games with trading (MMOs, survival games, sandbox):

**Marketplace Architecture:**
```
[Seller] --> [List Item (set price)] --> [Marketplace DB]
                                              |
                                              v
                                     [Buyer searches/browses]
                                              |
                                              v
                                     [Purchase (price + tax)]
                                              |
                                     +--------+--------+
                                     |                 |
                                     v                 v
                              [Item to Buyer]   [Gold to Seller - tax]
                                                       |
                                                       v
                                                [Tax = currency sink]
```

**Key Design Decisions:**
- **Price Floors/Ceilings:** Prevent manipulation and grief-pricing
- **Listing Duration:** 24-48 hours prevents market clogging
- **Stack Size Limits:** Controls supply manipulation
- **Trade History:** Public or private? Transparency prevents manipulation but enables price-following
- **Bot Detection:** Unusual trade volumes, pattern detection, CAPTCHA for high-value trades

### 4.5 Unity Economy Service

Unity Gaming Services (UGS) provides a managed economy backend:

**Components:**
- **Currencies:** Define soft/hard currencies with configurable names, initial balances, and max caps
- **Inventory Items:** Define virtual goods with metadata, prices, and purchase conditions
- **Virtual Purchases:** Server-side purchase processing with currency deduction
- **Real Money Purchases:** Integrates with Unity IAP for store validation
- **Cloud Code:** Serverless functions for custom economy logic (seasonal sales, rewards, etc.)

**Game Overrides:**
- Personalize economy per player segment
- Seasonal sales with time-limited pricing
- `configAssignmentHash` ensures client and server use consistent config
- A/B test different price points

**Architecture:**
```
[Unity Client] --> [Unity IAP] --> [Store (Google/Apple)]
                                          |
                                          v
                                   [Receipt validated]
                                          |
                                          v
                              [Cloud Code triggers]
                                          |
                                          v
                              [Economy: grant currency/items]
                                          |
                                          v
                              [Cloud Save: persist state]
```

---

## 5. Battle Pass and Season Pass Implementation

### 5.1 Core Architecture

A battle pass is a tiered progression system where players earn rewards through gameplay, typically over a 6-12 week season.

**Technical Components:**

```
┌─────────────────────────────────────────────┐
│                 Battle Pass                  │
├─────────────────────────────────────────────┤
│ Season Definition                           │
│   - season_id, start_date, end_date         │
│   - total_tiers, xp_curve_formula           │
│   - free_track[], premium_track[]           │
│                                             │
│ Player Progress                             │
│   - player_id, season_id                    │
│   - current_tier, current_xp                │
│   - premium_purchased (bool)                │
│   - claimed_rewards[]                       │
│                                             │
│ Challenge System                            │
│   - daily_challenges[] (reset every 24h)    │
│   - weekly_challenges[] (reset every 7d)    │
│   - seasonal_challenges[] (persist)         │
│   - each: description, xp_reward, progress  │
│                                             │
│ Reward Definitions                          │
│   - tier_number, track (free/premium)       │
│   - reward_type, reward_data, quantity      │
└─────────────────────────────────────────────┘
```

### 5.2 XP Progression Formulas

**Linear Scaling (VALORANT model):**
```
XP_for_tier(n) = (n * 750) + 500

Examples:
  Tier 1:  1,250 XP
  Tier 10: 8,000 XP
  Tier 25: 19,250 XP
  Tier 50: 38,000 XP

Total XP for 55 tiers: ~1,162,500 XP
Epilogue tiers: 36,500 XP each (flat)
```

**Exponential Scaling (common in mobile):**
```
XP_for_tier(n) = base_xp * (growth_rate ^ (n - 1))

Example (base=1000, rate=1.08):
  Tier 1:  1,000 XP
  Tier 10: 2,159 XP
  Tier 25: 6,848 XP
  Tier 50: 46,902 XP
```

**Tiered Reset (Paladins model):**
```
Tiers grouped into chapters of 10 levels.
XP requirement resets to low value at levels 11, 21, 31, 41.
Creates "breather points" that maintain engagement.
```

**Design Guidance:**
- Target 80-100 hours of gameplay to complete free track
- Premium buyers should complete 20-30% faster (XP boost, challenge skips)
- 60-70% of engaged players should reach tier 50+ in a season
- If < 40% reach midpoint, XP curve is too steep — players disengage

### 5.3 Reward Track Design

**Two-Track System:**

| Track | Access | Reward Quality | Purpose |
|-------|--------|---------------|---------|
| **Free** | All players | Functional items, small currency amounts, basic cosmetics | Engagement, FOMO to upgrade |
| **Premium** | Purchased ($5-15) | Exclusive skins, emotes, significant currency, premium items | Revenue |

**Reward Distribution Rules:**
1. Every 3-5 tiers: a notable reward (keeps momentum)
2. Tier 1 premium: immediate "feel good" reward (justify purchase instantly)
3. Final tier: flagship reward (aspirational, visible to other players)
4. Sprinkle currency throughout (players feel like they're "earning back" the pass cost)
5. Premium track should return 100-150% of pass cost in virtual currency value (perceived ROI)

**Self-Funding Pattern:** Include enough hard currency in premium rewards that a diligent player can buy next season's pass without spending more real money. This creates a retention flywheel.

### 5.4 Seasonal Lifecycle

```
Week 0:    Season announced (teasers, trailer)
Week 1:    Season launches (pass available, new content)
Week 2-4:  Early engagement (daily/weekly challenges)
Week 5-8:  Mid-season event (bonus XP, new challenges)
Week 9-10: "Last chance" messaging (FOMO activation)
Week 11:   Season ends, rewards locked
Week 11-12: Off-season / teaser for next season
Week 12:   New season begins
```

**Technical Lifecycle:**
- Season config stored server-side (not in client build)
- Season change = config swap, not client update
- Archive old season data (analytics) but stop XP accrual
- Unclaimed rewards: grace period (48h) or permanent loss (stronger FOMO)

### 5.5 Unity Cloud Code Implementation

Unity provides a reference implementation using Cloud Code scripts:

**`BattlePass_GainSeasonXP.js`:**
1. Validates current season is active
2. Grants fixed XP amount to player
3. Checks if XP gain crosses tier threshold
4. If tier increase: updates reward track, marks new rewards as claimable
5. Persists progress to Cloud Save

**`BattlePass_ClaimReward.js`:**
1. Validates player has reached the claimed tier
2. Checks premium ownership for premium-track rewards
3. Grants reward (currency via Economy, items via Inventory)
4. Marks reward as claimed in Cloud Save

**Server-Side Enforcement:** All progression and claiming runs through Cloud Code — the client cannot cheat tier progress or claim unearned rewards.

---

## 6. External Funding: Patreon, Ko-fi, itch.io

### 6.1 Patreon API Integration

**Use Case:** Unlock in-game content for Patreon supporters. Player links their Patreon account via OAuth, your game checks their pledge tier, and grants corresponding in-game rewards.

**OAuth Flow:**
1. Register OAuth client at patreon.com/portal/registration/register-clients
2. Get `client_id` and `client_secret`
3. Redirect player to Patreon authorization URL
4. Player authorizes, Patreon redirects back with authorization code
5. Exchange code for access token
6. Use access token to query `/api/oauth2/v2/identity?include=memberships`
7. Check pledge amount/tier against your reward mapping
8. Grant in-game content

**Webhook Integration:**
- Create webhooks on campaigns to receive real-time updates
- Events: `members:create`, `members:update`, `members:delete`, `members:pledge:create`, `members:pledge:update`, `members:pledge:delete`
- Patreon sends HTTP POST with JSON payload + HMAC signature in headers
- Verify signature server-side before processing

**Client Libraries:**
- Python: [Patreon/patreon-python](https://github.com/Patreon/patreon-python)
- JavaScript: [Patreon/patreon-js](https://github.com/Patreon/patreon-js)
- Ruby, PHP, Go — community-maintained

**Reward Mapping Pattern:**
```python
TIER_REWARDS = {
    "Supporter ($5)":   ["exclusive_skin_1", "supporter_badge"],
    "Champion ($10)":   ["exclusive_skin_1", "supporter_badge", "champion_title", "early_access"],
    "Legend ($25)":     ["all_skins", "all_badges", "legend_title", "early_access", "name_in_credits"],
}

def get_rewards(pledge_amount_cents):
    if pledge_amount_cents >= 2500:
        return TIER_REWARDS["Legend ($25)"]
    elif pledge_amount_cents >= 1000:
        return TIER_REWARDS["Champion ($10)"]
    elif pledge_amount_cents >= 500:
        return TIER_REWARDS["Supporter ($5)"]
    return []
```

### 6.2 Ko-fi Integration

**Platform Comparison:**

| Feature | Ko-fi | Patreon |
|---------|-------|--------|
| **Fee** | 5% (Gold plan) or 0% (basic, tips only) | 8-12% |
| **One-time tips** | Yes (core feature) | No (recurring only) |
| **Membership tiers** | Yes (Gold plan) | Yes |
| **Shop** | Yes (sell digital goods) | Limited |
| **Commissions** | Yes | No |
| **Webhook/API** | Limited — Zapier integration | Full REST API + Webhooks |
| **Discord integration** | Yes | Yes |
| **itch.io integration** | Yes (as of 2025) | Yes (as of 2025) |

**Game Integration Options:**
- Use Ko-fi Gold membership tiers + Zapier to trigger reward distribution
- Sell unlock codes through Ko-fi Shop — player enters code in game
- Ko-fi webhook (via Zapier) → your server → grant entitlement

**When to Use Ko-fi vs. Patreon:**
- **Ko-fi:** Casual supporters, one-time donations, early-stage indie game with small audience
- **Patreon:** Committed community, recurring revenue, ongoing development updates, larger audience

### 6.3 itch.io Integration

As of 2025, itch.io supports both Ko-fi and Patreon integration directly:
- Creators can link Patreon and Ko-fi accounts to their itch.io profile
- Enables Patreon-gated downloads (supporters get access to builds, demo content)
- Ko-fi supporters can be acknowledged on itch.io page
- Useful for indie games distributed primarily through itch.io

---

## 7. Ethical Monetization Patterns

### 7.1 Regulatory Landscape (Loot Boxes)

**Current Status (2026):**

| Jurisdiction | Status | Details |
|-------------|--------|---------|
| **Belgium** | Banned | Loot boxes classified as illegal gambling since 2018; games must remove them or face prosecution |
| **Netherlands** | Partially banned | Banned when prizes have market value and can be traded/sold outside the game |
| **EU (proposed)** | Pending | Digital Fairness Act expected from European Commission; explicit ban not expected before late 2026 |
| **UK** | Self-regulation | No legislation, but Children's Code applies; age-gating required |
| **Australia** | Under review | Senate inquiry recommended classification as gambling; no legislation yet |
| **China** | Regulated | Must disclose drop rates; spending limits for minors |
| **Japan** | Self-regulated | Kompu gacha (combined gacha) banned; individual gacha permitted with rate disclosure |
| **US** | No federal law | FTC studying; some state-level proposals; ESRB labels "In-Game Purchases (Includes Random Items)" |

**Compliance Checklist:**
- Disclose all loot box / gacha drop rates publicly
- Do not sell loot boxes to players under 18 (or under local age threshold)
- Allow items to be earned through gameplay, not only purchase
- Provide "pity timer" or guaranteed reward after N pulls
- Never require loot box items for core progression
- Consider avoiding loot boxes entirely — regulatory trend is toward prohibition

### 7.2 Ethical Design Principles

**The Ethical Boundary Line:**

| Ethical | Problematic | Exploitative |
|---------|------------|--------------|
| Cosmetic IAP | Time-gated mechanics with skip purchases | Pay-to-win power items |
| One-time ad removal | Aggressive interstitial frequency | Unskippable ads every 30 seconds |
| Transparent battle pass | Random loot boxes (disclosed rates) | Undisclosed drop rates |
| Optional tip jar | Limited-time FOMO offers | Manipulative dark patterns |
| Skill-based progression | Soft pay-to-advance | Hard paywall blocking content |
| Premium DLC expansions | Subscription with content lockout | Subscription that disables owned content |

**Indie Developer Ethical Framework:**
1. **Transparency:** Price everything clearly. Never hide true costs behind currency abstraction designed to confuse.
2. **Respect time:** If a player pays, they should save time or get cosmetic value — never both mandatory.
3. **No regret purchases:** Design so that after buying, the player feels good about the purchase 30 days later.
4. **Accessible core:** The core game experience must be complete without spending. Monetization adds to it, not unlocks it.
5. **Age-appropriate:** If your game attracts minors, apply stricter monetization constraints than legally required.

### 7.3 Anti-Pattern Catalog

| Anti-Pattern | What It Looks Like | Why It's Harmful |
|-------------|-------------------|------------------|
| **Artificial Friction** | Make gameplay tedious, sell the fix | Punishes non-payers; erodes trust |
| **Dark Patterns in UI** | "Buy" button prominent, "No thanks" hidden | Manipulates player choice |
| **Variable Ratio Reinforcement** | Random rewards for spending (slot machine psychology) | Exploits addiction mechanisms |
| **Social Pressure** | "Your friend bought X!" notifications | Weaponizes social bonds |
| **Sunk Cost Exploitation** | Escalating costs that make quitting feel like losing investment | Traps vulnerable players |
| **Decoy Pricing** | Bad-value small packs to make large packs seem like deals | Manipulates value perception |
| **Expiring Currency** | Purchased premium currency that expires | Pressures spending on unwanted items |
| **Pay-to-Win Competitive** | Purchasable gameplay advantages in competitive modes | Destroys competitive integrity |

---

## 8. Implementation Decision Matrix

### By Game Type

| Game Type | Primary Model | Secondary Model | Avoid |
|-----------|--------------|-----------------|-------|
| **Premium (paid)** | Upfront price ($5-30) | Cosmetic DLC | Aggressive IAP, mandatory ads |
| **F2P Mobile (casual)** | Rewarded ads | Cosmetic IAP, ad removal | Pay-to-win, hard paywalls |
| **F2P Mobile (midcore)** | Hybrid (IAP + ads) | Battle pass, subscription | Undisclosed loot boxes |
| **F2P PC/Console** | Battle pass | Cosmetic shop, season pass | Loot boxes (regulatory risk) |
| **Live Service** | Battle pass + cosmetic shop | Seasonal subscription | Content lockout for non-payers |
| **Indie Early Access** | Upfront price | Patreon/Ko-fi | IAP in unfinished game |
| **Web/Browser** | Ad-supported (rewarded) | Ko-fi tips | Aggressive interstitials |

### By Development Stage

| Stage | Monetization Focus | Technical Priority |
|-------|-------------------|-------------------|
| **Prototype** | None — validate fun first | None |
| **Alpha** | Set up Patreon/Ko-fi for community funding | Basic account system |
| **Beta** | Test IAP flow with sandbox purchases | Server-side validation skeleton |
| **Soft Launch** | Enable real IAP + ads in limited market | Full receipt validation, analytics |
| **Global Launch** | Full monetization stack live | Mediation optimization, A/B testing |
| **Live Ops** | Battle pass, seasonal content, events | Economy monitoring, anti-fraud |

### Implementation Complexity Ranking

| Feature | Complexity | Time (Solo Dev) | Server Required? |
|---------|-----------|-----------------|-----------------|
| Ad integration (rewarded) | Low | 1-3 days | No (but SSV recommended) |
| Premium unlock IAP | Low | 2-4 days | Recommended |
| Consumable IAP | Medium | 3-5 days | Yes |
| Ko-fi/Patreon integration | Medium | 3-7 days | Yes (webhook handler) |
| Dual-currency economy | Medium | 1-2 weeks | Yes |
| Steam DLC | Medium | 3-5 days | No (Steam handles) |
| Steam Microtransactions | High | 1-2 weeks | Yes (Web API) |
| Battle pass system | High | 2-4 weeks | Yes |
| Full virtual economy (trading) | Very High | 4-8 weeks | Yes |
| Ad mediation optimization | High (ongoing) | 1-2 weeks + ongoing | No |

---

## 9. Sources

### Official Documentation
- [Godot Android In-App Purchases](https://docs.godotengine.org/en/stable/tutorials/platform/android/android_in_app_purchases.html)
- [Godot Google Play Billing Plugin](https://github.com/godot-sdk-integrations/godot-google-play-billing)
- [Godot StoreKit Plugin (iOS)](https://github.com/atlasapplications/godot-store-kit)
- [Godot iOS IAP Plugin](https://github.com/hrk4649/godot_ios_plugin_iap)
- [Unity In-App Purchasing](https://unity.com/products/iap)
- [Unity IAP Product Definition](https://docs.unity3d.com/Manual/UnityIAPDefiningProducts.html)
- [Unity IAP Purchase Processing](https://docs.unity3d.com/Manual/UnityIAPProcessingPurchases.html)
- [Unity IAP Receipt Validation](https://docs.unity.com/en-us/iap/receipt-validation)
- [Unity Economy Service](https://docs.unity.com/ugs/en-us/manual/economy/manual/game-overrides-CC)
- [Unity Cloud Code](https://docs.unity.com/en-us/cloud-code)
- [Unity Battle Pass Sample](https://docs.unity.com/ugs/en-us/solutions/manual/BattlePasses)
- [Steam DLC Documentation](https://partner.steamgames.com/doc/store/application/dlc)
- [Steam Microtransactions](https://partner.steamgames.com/doc/features/microtransactions)
- [Steam Microtransactions Implementation Guide](https://partner.steamgames.com/doc/features/microtransactions/implementation)
- [ISteamMicroTxn Web API](https://partner.steamgames.com/doc/webapi/ISteamMicroTxn)
- [Google Play Billing Backend Integration](https://developer.android.com/google/play/billing/backend)
- [Google Play RTDN Reference](https://developer.android.com/google/play/billing/rtdn-reference)
- [Google Play Purchase Lifecycle and RTDNs](https://developer.android.com/google/play/billing/lifecycle)
- [Apple StoreKit 2 JWS Representation](https://developer.apple.com/documentation/storekit/verificationresult/jwsrepresentation-21vgo)
- [Apple App Store Server API](https://developer.apple.com/documentation/StoreKit/generating-jws-to-sign-app-store-requests)
- [AdMob Rewarded Ads (Unity)](https://developers.google.com/admob/unity/rewarded)
- [IronSource Mediation Setup](https://developers.is.com/ironsource-mobile/air/mediation-management-3/)
- [IronSource Waterfall Best Practices](https://developers.is.com/ironsource-mobile/air/best-practices-waterfall-management-ironsource-mediation/)
- [Patreon API Documentation](https://docs.patreon.com/)
- [Patreon OAuth](https://www.patreon.com/portal/start/oauth-explained)

### Plugins and Tools
- [Godot AdMob Plugin](https://github.com/poingstudios/godot-admob-plugin)
- [OpenIAP for Godot](https://medium.com/dooboolab/building-in-app-purchases-for-godot-engine-the-openiap-journey-112c98c765fd)
- [Steam Microtransaction API (Open Source)](https://github.com/jasielmacedo/steam-microtransaction-api)
- [Nakama IAP Validation](https://heroiclabs.com/docs/nakama/concepts/iap-validation/)
- [Receipt Validator (Unity)](https://assetstore.unity.com/packages/add-ons/services/billing/receipt-validator-secure-server-side-iap-validation-217706)
- [Receipt Validator (Godot)](https://godotengine.org/asset-library/asset/2817)
- [Patreon Python Client](https://github.com/Patreon/patreon-python)
- [Patreon JS Client](https://github.com/Patreon/patreon-js)
- [Unity IAP Wrapper Script](https://gist.github.com/yasirkula/a709990882cb7376d4b2d8a06a5d70ca)
- [Unity Gaming Services Samples](https://github.com/Unity-Technologies/com.unity.services.samples.use-cases)
- [Machinations.io — Battle Pass Balancing](https://machinations.io/articles/battle-passes-and-how-to-balance-them)

### Industry Analysis and Guides
- [Wayline — Godot IAP Guide](https://www.wayline.io/blog/godot-iap-in-app-purchases-guide)
- [Wayline — Ethical Monetization Dilemmas](https://www.wayline.io/blog/ethical-dilemmas-monetization-indie-games)
- [Game Monetization in 2025 (Infatica)](https://infatica-sdk.io/blog/app-monetization/game-monetization-in-2025-top-strategies-for-developers/)
- [Mobile Game Ads 2026 Trends](https://medium.com/@expertappdevs/mobile-game-ads-2026-future-trends-developer-guide-80b56cea066a)
- [Mobile Game Monetization Models 2026 (StudioKrew)](https://studiokrew.com/blog/mobile-game-monetization-models-2026/)
- [Mobile Game Monetization 2026 (OpenForge)](https://openforge.io/mobile-game-monetization-strategies-2026/)
- [Mobile Game Monetization 2026 (TekRevol)](https://www.tekrevol.com/blogs/mobile-game-monetization/)
- [Mobile Game Monetization 2026 (Adapty)](https://adapty.io/blog/mobile-game-monetization/)
- [AdMob Game Monetization Guide (PolyCode)](https://www.polycode.tech/game-monetization-with-admob/)
- [Rewarded Video Ads ROI (Yango)](https://yango-ads.com/blog/rewarded-video-ads-for-mobile-apps)
- [Top Ad Networks 2026 (Game Marketer)](https://www.thegamemarketer.com/insight-posts/top-advertising-networks-for-mobile-gaming-apps)
- [Best Advertising SDKs 2025 (Capermint)](https://www.capermint.com/blog/15-profitable-advertising-sdks/)
- [Virtual Currency in Games (arXiv)](https://arxiv.org/pdf/2203.14253)
- [In-Game Economic Systems (ResearchGate)](https://www.researchgate.net/publication/389818173_Design_of_an_in-game_economic_system_based_on_virtual_currency_and_its_impact_on_player_behavior)
- [Video Game Economy Design (Kevuru)](https://kevurugames.com/blog/what-is-video-game-economy-design/)
- [Virtual Economy Sinks & Faucets (1kx)](https://medium.com/1kxnetwork/sinks-faucets-lessons-on-designing-effective-virtual-game-economies-c8daf6b88d05)
- [Game Economy Inflation (Machinations)](https://machinations.io/articles/what-is-game-economy-inflation-how-to-foresee-it-and-how-to-overcome-it-in-your-game-design)
- [Android Currency Sources/Sinks (Google)](https://android-developers.googleblog.com/2015/10/virtual-currency-sources-and-sinks.html)
- [Game Makers — Battle Pass Design Guide](https://www.gamemakers.com/p/understanding-battle-pass-game-design)
- [Deconstructor of Fun — Battle Pass Analysis](https://www.deconstructoroffun.com/blog/2022/6/4/battle-passes-analysis)
- [GameAnalytics — Battle Pass Design](https://www.gameanalytics.com/blog/designing-battle-passes-in-mobile-games-the-whats-whys-and-hows)
- [GameRefinery — 12 Battle Pass Innovations](https://www.gamerefinery.com/12-ways-to-take-battle-passes-to-the-next-level-in-mobile-games/)
- [StoreKit 2 Server-Side Validation (Medium)](https://medium.com/@ronaldmannak/how-to-validate-ios-and-macos-in-app-purchases-using-storekit-2-and-server-side-swift-98626641d3ea)
- [iOS IAP Server-Side Validation (Adapty)](https://adapty.io/blog/ios-in-app-purchase-server-side-validation/)
- [App Store Server API Guide (Qonversion)](https://qonversion.io/blog/app-store-server-api)
- [Google Play RTDN Verification (Canopas)](https://canopas.com/how-to-do-playstore-iap-verification-with-rtdn-real-time-developer-notification-e1e514f52baf)
- [Ko-fi vs Patreon (EzyCourse)](https://ezycourse.com/blog/kofi-vs-patreon)
- [Ko-fi vs Patreon (Crowdfundly)](https://crowdfundly.com/blog/ko-fi-vs-patreon)
- [Ko-fi — Patreon Alternative](https://more.ko-fi.com/patreon-alternative)
- [Meegle — Ethical Game Monetization](https://www.meegle.com/en_us/topics/game-monetization/ethical-game-monetization)
- [Meegle — Monetization in Indie Games](https://www.meegle.com/en_us/topics/game-monetization/monetization-in-indie-games)
- [Loot Box Regulation Global Analysis (Gofaizen & Sherle)](https://gofaizen-sherle.com/loot-boxes)
- [Belgium Loot Box Law (VGFB)](https://vgfb.be/loot-boxes-in-belgium/)
- [Netherlands Loot Box Compliance (Oxford Academic)](https://academic.oup.com/ijlit/article/doi/10.1093/ijlit/eaaf011/8196018)
- [Project Horseshoe — Ethical Monetization Report](https://www.projecthorseshoe.com/reports/featured/ph17r4.htm)
- [AI-Driven Game Monetization (GIANTY)](https://www.gianty.com/ai-driven-game-monetization/)
