# Game Marketing Content Creation — Deep Research

**Date:** 2026-03-21
**Domain:** Game Development — Marketing & Content Pipeline
**Confidence:** High (synthesized from 20+ sources, cross-validated across multiple industry guides)
**Cynefin:** Complicated (known best practices exist; execution quality determines outcomes)

---

## Table of Contents

1. [Trailer Creation](#1-trailer-creation)
2. [GIF Capture & Optimization](#2-gif-capture--optimization)
3. [Press Kit Creation](#3-press-kit-creation)
4. [Devlog Strategy](#4-devlog-strategy)
5. [Steam Capsule Art Specifications](#5-steam-capsule-art-specifications)
6. [Screenshot Composition](#6-screenshot-composition)
7. [Social Media Content Calendar](#7-social-media-content-calendar)
8. [Influencer Outreach](#8-influencer-outreach)
9. [Steam Event Participation](#9-steam-event-participation)
10. [Cross-Cutting Themes](#10-cross-cutting-themes)
11. [Sources](#11-sources)

---

## 1. Trailer Creation

### The 3-Second Rule

The single most critical factor in trailer success is the opening. You have 2-3 seconds before a viewer decides to click away. Every second of inaction at the start is lost audience.

**What works as a hook:**
- A striking visual — mysterious character, massive explosion, jaw-dropping landscape
- An intriguing question or quote that provokes curiosity
- An intense moment — action-packed fight, shocking plot twist, comedic beat
- Immediate gameplay that communicates what the game *is*

**What kills a hook:**
- Studio logos (skip entirely unless your studio is famous — nobody knows your studio)
- Fade-from-black transitions
- Slow title card reveals
- Any non-gameplay footage in the first 5 seconds

**Brand placement:** Ideal logo placement is at 1.7 seconds — early enough for brand recall, late enough to not waste the hook. Include the game's title in the first 3 seconds.

Sources: [Apptamin](https://www.apptamin.com/blog/create-a-successful-game-trailer-video-in-5-steps/), [Animost](https://animost.com/tutorials/how-to-structure-a-game-trailer/), [Picotion](https://picotion.com/blog/game-trailer-complete-guide/), [GameAnalytics](https://www.gameanalytics.com/blog/dos-and-donts-of-game-trailers)

### Trailer Structure

A well-structured trailer follows a rhythm tied to music beats:

1. **Hook (0-3s):** Most visually striking moment or gameplay sequence
2. **Setup (3-15s):** Establish genre, world, and core mechanic
3. **Escalation (15-40s):** Show variety — mechanics, environments, enemies, progression
4. **Climax (40-50s):** Peak intensity moment, biggest set piece or reveal
5. **Resolution (50-60s):** Title card, release date, platforms, wishlist CTA

**Target length:** Under 60 seconds for social media compatibility (Instagram, TikTok, Twitter all have limits). A 45-60 second reveal trailer is ideal. Longer trailers (90-120s) work for launch trailers with narrative context, but shorter always outperforms for discovery.

**Music drives everything:** Music sets the pace and drives emotion more than visuals. You make cuts based on the beat. License music that matches your game's tone — epic orchestral for action, lo-fi for cozy, synth for sci-fi. Services like Epidemic Sound, Artlist, or Musicbed provide licensable tracks.

**Technical specifications:**
- Minimum 1920x1080 at 30fps (1080p30)
- Preferred: 1920x1080 at 60fps or 4K at 30fps
- Smooth frame rate with minimal compression artifacts
- Record at highest quality, compress for distribution as the final step

Sources: [TATO Studio](https://tato.studio/the-ultimate-guide-to-game-trailers), [Game Dev Things](https://gamedevthings.com/article/How-to-make-a-great-game-trailer_86m1sdcbw7), [ModDB](https://www.moddb.com/tutorials/how-to-make-a-trailer-for-your-game-in-7-1-essential-steps)

### Editing Tools

#### DaVinci Resolve (Recommended Primary)

- **Cost:** Free (Studio version $295 one-time for HDR, noise reduction, multi-GPU)
- **Platform:** Windows, macOS, Linux
- **Strengths:** Professional color grading (Resolve is the industry standard for color), Fairlight audio suite built in, Fusion for motion graphics and VFX compositing, node-based workflow for complex effects
- **Game trailer use case:** Color grade gameplay footage to look cinematic, add text overlays and transitions, mix game audio with trailer music, export at multiple resolutions
- **Learning curve:** Moderate — the Edit page is intuitive, but Color and Fusion pages have steep learning curves
- **GPU requirement:** Benefits heavily from a dedicated GPU; RTX 2070 Max-Q (8GB VRAM) is adequate for 1080p editing

#### Kdenlive (Lightweight Alternative)

- **Cost:** Free, open-source (GPL)
- **Platform:** Windows, macOS, Linux (native)
- **Strengths:** Lightweight, fast UI, highly customizable, good for quick cuts and simple trailers
- **Limitations:** No node-based compositing, limited color grading compared to Resolve, fewer built-in effects
- **Best for:** Quick social media clips, devlog editing, simple cut-based trailers where color grading isn't critical

#### Workflow Recommendation

Use **Kdenlive** for rapid social media content (devlog cuts, short clips, Twitter/TikTok videos) and **DaVinci Resolve** for polished trailers (reveal, launch, Steam page). This split optimizes for speed on daily content and quality on milestone assets.

Sources: [Kdenlive Docs](https://docs.kdenlive.org/en/getting_started/tutorials.html), [XDA Developers](https://www.xda-developers.com/built-video-editing-workflow-with-free-open-source-tools/), [Romain Pellerin](https://romainpellerin.eu/farewell-kdenlive-hello-davinci-resolve-and-colors-explained.html)

### Trailer Types by Development Phase

| Phase | Trailer Type | Length | Purpose |
|-------|-------------|--------|---------|
| Early dev | Teaser | 15-30s | Build awareness, show art direction |
| Pre-alpha | Announcement | 30-60s | Reveal core concept, start wishlists |
| Alpha/Beta | Gameplay | 45-90s | Show mechanics, build confidence |
| Pre-launch | Launch | 60-120s | Final pitch, release date, platforms |
| Post-launch | Update/DLC | 30-60s | Re-engage lapsed players |
| Ongoing | Accolades | 30-45s | Social proof (reviews, awards) |

---

## 2. GIF Capture & Optimization

### Why GIFs Matter for Game Marketing

GIFs auto-play on Twitter, Reddit, Discord, itch.io devlogs, and press sites. They are the single most effective format for stopping the scroll because they play without user action. A 3-5 second gameplay GIF communicates more than a paragraph of description.

### Capture Tools

#### ScreenToGif (Windows — Primary Recommendation)

- **URL:** [github.com/NickeManarin/ScreenToGif](https://github.com/NickeManarin/ScreenToGif)
- **Workflow:** Select screen region → Record → Built-in editor opens → Crop frames, adjust speed, add text → Export as GIF or video
- **Strengths:** Frame-level editing, built-in editor eliminates need for separate tools, handles short recordings exceptionally well
- **Best for:** Polished GIFs with precise timing and cropping

#### ShareX (Windows — Fastest Workflow)

- **URL:** [getsharex.com](https://getsharex.com/)
- **Workflow:** Ctrl+Shift+Print → Draw rectangle → Record → Stop → Auto-save
- **Strengths:** Fastest capture-to-file pipeline, annotation tools (text, arrows, blur), screenshot capture in same tool
- **Warning:** Disable automatic upload to prevent leaking unreleased content
- **Best for:** Rapid capture during development, annotated screenshots, bug documentation

#### OBS Studio (Cross-Platform — Video First)

- **Workflow:** Record gameplay as MP4 → Convert to GIF with ffmpeg
- **Strengths:** Runs continuously in background, hotkey start/stop (Alt+F9), captures full resolution
- **Best for:** Recording gameplay sessions where you'll extract GIFs later, Linux/macOS users

#### Linux-Native Alternatives

- **Peek:** Simple screen-to-GIF recorder for Linux (GTK based)
- **Byzanz:** Command-line GIF recorder
- **OBS + ffmpeg pipeline:** Record MP4, extract clips, convert to GIF (see below)

Sources: [Simon Schreibt](https://simonschreibt.de/wft/gif-like-a-pro/), [ScreenToGif GitHub](https://github.com/NickeManarin/ScreenToGif), [ShareX](https://getsharex.com/actions)

### FFmpeg GIF Optimization

The key to high-quality, small-file GIFs is the **two-pass palette generation** method. GIFs are limited to 256 colors — a custom palette optimized for your specific footage produces dramatically better results than the default.

#### Basic Conversion (Low Quality)

```bash
ffmpeg -i input.mp4 -vf "fps=10,scale=480:-1" output.gif
```

#### High-Quality Two-Pass Method (Recommended)

```bash
# Pass 1: Generate optimal palette
ffmpeg -i input.mp4 -vf "fps=15,scale=640:-1:flags=lanczos,palettegen=stats_mode=diff" palette.png

# Pass 2: Apply palette to create GIF
ffmpeg -i input.mp4 -i palette.png -lavfi "fps=15,scale=640:-1:flags=lanczos [x]; [x][1:v] paletteuse=dither=bayer:bayer_scale=5" output.gif
```

#### One-Liner Version

```bash
ffmpeg -i input.mp4 -ss 5 -t 3 -loop 0 \
  -filter_complex "fps=12,scale=640:-1[s];[s]split[a][b];[a]palettegen[p];[b][p]paletteuse" \
  output.gif
```

#### Parameter Guide

| Parameter | Recommendation | Notes |
|-----------|---------------|-------|
| fps | 10-15 | 10 for simple animations, 15 for action. Higher = much larger files |
| scale width | 480-640px | Balance quality vs. file size. -1 preserves aspect ratio |
| duration (-t) | 2-5 seconds | Shorter is better for social media |
| dither | bayer:bayer_scale=5 | Best quality dithering for game content |
| stats_mode | diff | Better for footage with motion; use "full" for static scenes |
| loop | 0 | Infinite loop (standard for marketing GIFs) |

#### Post-Processing with Gifsicle

```bash
# Further optimize file size (lossy compression)
gifsicle --optimize=3 --lossy=80 -o optimized.gif output.gif
```

#### WebP Alternative (Smaller Files, Better Quality)

```bash
ffmpeg -i input.mp4 -vf "fps=15,scale=640:-1" -loop 0 -vcodec libwebp output.webp
```

WebP supports 24-bit color (vs GIF's 256), produces 25-35% smaller files, and supports transparency. Use WebP where platforms support it (Discord, web, most social media). Fall back to GIF for email and platforms without WebP support.

Sources: [Shotstack](https://shotstack.io/learn/convert-video-gif-ffmpeg/), [Mux](https://www.mux.com/articles/create-gifs-from-video-clips-with-ffmpeg), [zayne.io](https://zayne.io/articles/gifs-from-video-with-ffmpeg), [pkh.me](https://blog.pkh.me/p/21-high-quality-gif-with-ffmpeg.html), [Giphy Engineering](https://engineering.giphy.com/how-to-make-gifs-with-ffmpeg/)

### GIF Content Strategy

**What to capture:**
- Core mechanic in action (the "what is this game" GIF)
- A satisfying moment (combo, explosion, puzzle solve)
- A funny bug or unexpected interaction (humanizes development)
- Before/after comparisons (shows progress, great for devlogs)
- A single new feature in isolation (update marketing)

**What to avoid:**
- UI-heavy frames (unless UI is the selling point)
- Low-contrast or dark scenes (GIF compression destroys dark detail)
- Too much happening at once (the eye needs a focal point)
- Footage longer than 5 seconds (file size explodes, attention wanes)

---

## 3. Press Kit Creation

### What Goes in a Press Kit

A press kit is a self-contained package that gives journalists and content creators everything they need to cover your game without contacting you. If they have to ask for assets, you've already lost coverage.

#### Essential Components

| Component | Format | Notes |
|-----------|--------|-------|
| **Game title & logo** | PNG (transparent) + SVG/vector | Light and dark versions. Must be readable at 100px wide |
| **Key art** | PNG/JPG, 4K preferred | Landscape, portrait, and square crops |
| **Screenshots** | PNG, 1920x1080 minimum | 5-10 images showing variety. No UI unless it's a selling point |
| **Trailer** | MP4 (downloadable) + YouTube link | Journalists need downloadable files, not just streaming links |
| **GIFs** | GIF/WebP, 3-5 seconds each | 3-5 showing different mechanics |
| **Game description** | Short (1-2 sentences) + Long (1 paragraph) | Steam-page style; genre, setting, hook |
| **Fact sheet** | Text | Title, genre, platforms, release date, price, developer, publisher, engine |
| **Feature list** | Bullet points | 5-8 key features, not 20 |
| **Team info** | Text + headshots (optional) | Studio name, key members, roles, studio history |
| **Contact info** | Text | Press email, social media links, Discord |
| **B-roll footage** | MP4 | Raw gameplay footage for video creators to use in their own edits |

#### Bonus Assets (Differentiation)

| Asset | Purpose |
|-------|---------|
| Character cutouts (transparent PNG/PSD) | Streamers use these for thumbnails |
| Concept art / environment art | Editorial illustration |
| Music samples with license info | Podcast/video background |
| Hex color codes + font files (OTF/TTF) | Brand consistency in coverage |
| Overlay templates + camera placement guides | Streamer integration |
| Embargo dates with timezone breakdown | Coordinated reveal |

Sources: [Acorn Games](https://acorngames.gg/blog/2024/6/12/the-indie-devs-guide-to-assembling-the-perfect-press-kit), [Disobey](https://www.disobey.gg/blog/how-to-make-a-video-game-press-kit-the-ultimate-guide-for-indie-devs), [Indieformer](https://www.indieformer.com/press-kit-guide), [24indie](https://24indie.com/what-goes-in-a-press-kit-the-ultimate-guide-for-indie-devs/)

### Press Kit Tools

#### presskit() (Original — PHP)

- **URL:** [dopresskit.com](https://dopresskit.com/)
- **Format:** PHP-based, requires web server
- **Status:** Unmaintained since 2014, but the format is an industry standard
- **Created by:** Rami Ismail (Vlambeer)
- **Use case:** If you already have PHP hosting, this produces the canonical press kit format that journalists recognize instantly

#### presskit.html (Static Site Generator — Recommended)

- **URL:** [github.com/pixelnest/presskit.html](https://github.com/pixelnest/presskit.html)
- **Format:** Node.js CLI → static HTML. No PHP required
- **License:** MIT
- **Install:** `npm install -g presskit`
- **Workflow:** Fill XML data files → Add images → Run `presskit build` → Deploy static HTML anywhere
- **Strengths:** Compatible with original presskit() format, generates thumbnails automatically, "Press Copy Request" button, relations between products, hamburger menu
- **Migration:** Drop-in replacement for existing presskit() sites — run the tool in your existing `data.xml` + `images/` folder
- **Output:** Nearly indistinguishable from original presskit()

#### distribute()

- **URL:** Companion service to presskit()
- **Purpose:** Manages press lists and handles game key distribution
- **Use case:** When you need to send keys to 200+ outlets efficiently

#### Press Kitty

- **URL:** [impress.games/press-kitty](https://impress.games/press-kitty)
- **Format:** Auto-generates press kit from your Steam page
- **Strengths:** Zero setup time, pulls data directly from Steamworks
- **Limitations:** Less customizable, tied to Steam data

#### presskit.gg

- **URL:** [presskit.gg](https://presskit.gg)
- **Format:** Hosted platform for press kits with field guides
- **Strengths:** Modern interface, integrated guides, hosted solution

#### DIY (Google Drive / Dropbox)

- Create a shared folder with clear directory structure
- Name files descriptively: `GameTitle_Screenshot_Combat_01.png`
- Include a README.txt with the fact sheet
- Lowest effort, but journalists prefer dedicated press pages

### Press Kit Distribution

- Host on your website at `/presskit/` or `/press/`
- Link from Steam store page "Website" field
- Include URL in every outreach email
- Link from social media bios
- Submit to press kit aggregators (IGDB, itch.io)
- Update whenever assets, release dates, or features change

---

## 4. Devlog Strategy

### Platform Selection & Purpose

Each platform serves a different function in the devlog ecosystem. Do not cross-post identical content — adapt for each platform's strengths.

| Platform | Format | Cadence | Purpose |
|----------|--------|---------|---------|
| **YouTube** | 5-15 min edited devlogs | Biweekly to monthly | Long-form narrative, deep engagement, SEO longevity |
| **TikTok** | 15-60s clips | 3-5x/week | Discovery, viral potential, new audience acquisition |
| **Twitter/X** | Screenshots, GIFs, short text | Daily or near-daily | Micro-updates, community interaction, hashtag visibility |
| **Reddit** | In-depth posts with media | Weekly to biweekly | Authentic peer feedback, subreddit communities |
| **itch.io** | Written devlogs with screenshots | Biweekly to monthly | Development journal, builds trust with itch community |
| **Discord** | Real-time updates, polls | Ongoing | Core community, playtesting, direct feedback |
| **Instagram** | Polished art, animations | 2-3x/week | Visual showcase, aesthetic moments |

### YouTube Devlog Strategy

**Video structure that works:**
1. **Hook (0-5s):** Show the coolest thing from this update — a visual, a mechanic, a before/after
2. **Context (5-30s):** What problem were you solving? What's the development context?
3. **Process (30s-8min):** Walk through the work — show the editor, the code (briefly), the iterations
4. **Result (last 1-2min):** The finished feature in action, what's next, CTA (wishlist/subscribe)

**Critical mistakes:**
- Speaking only to developers — your audience is primarily *players*, not fellow devs
- Over-technical language — "I implemented a spatial hash grid" vs "I made the game way faster"
- Showing empty/lifeless environments without context
- Inconsistent upload schedule (algorithm punishes gaps)

**Algorithm alignment (2026):**
- YouTube prioritizes 10+ minute long-form videos in recommendations
- Shorts drive discovery but don't build subscriber loyalty
- Recommended split: 60% long-form devlogs, 40% Shorts
- Thumbnails must communicate the video's value in a single glance — show a dramatic before/after or the most visually striking moment

**Successful examples:**
- Devlogs that resemble mini-trailers with polished visuals outperform talking-head formats
- Behind-the-scenes footage of the development environment (editor, art tools) humanizes the process
- Bug compilation clips ("things that went wrong this week") consistently perform well

Sources: [Guarding Pear Software](https://www.guardingpearsoftware.com/blog/why-devlogs-are-a-powerful-audience-building-tool-for-i-44788), [NPR](https://www.npr.org/2025/06/03/nx-s1-5422235/dev-logs-give-a-window-into-the-fun-and-messy-world-of-game-development), [Sloyd](https://www.sloyd.ai/blog/boost-your-game-dev-channel-3-pro-tips-for-youtube-success), [Marc Gauthier](https://marcgg.com/blog/2021/04/04/game-devlogs-list/)

### TikTok Devlog Strategy

TikTok operates on a lottery model — every post is a new ticket. Frequency matters more than perfection.

**Video format that converts (proven structure from Schrodinger's Cat Burglar — 100k+ views, 2,000+ wishlists):**
1. **Establish premise** — Set objectives and stakes upfront with a visual hook
2. **Display gameplay** — Show mechanics matter-of-factly (kept 40% of viewers watching)
3. **Explain mechanics** — Provide detail while leaving questions unanswered (drives comments)
4. **Call-to-action** — Direct to wishlists with clear instructions

**Key principles:**
- Longer-form content (60s+) outperforms 15-second videos — completing most of a longer video signals stronger engagement than replaying short content
- Avoid trend-chasing blindly — viewers interested in the trend may not care about your game
- Showcase gameplay mechanics over aesthetics — explain what makes your game unique
- Start with on-screen text hook or visual immediately — never let attention break
- Stop filming once your point is made
- Post frequently (3-5x/week minimum)
- Hashtags help the algorithm but aren't essential — strong content performs without them

**Cross-platform recycling:** Successful TikTok content translates to Instagram Reels and Reddit when adapted for each platform's norms.

Sources: [Acorn Games TikTok Guide](https://acorngames.gg/blog/2025/8/10/the-indie-devs-guide-to-mastering-tiktok-in-2025), [Gamedeveloper.com TikTok Guide](https://www.gamedeveloper.com/business/tiktok-guide-for-indie-game-devs)

### Reddit Devlog Strategy

**Effective subreddits:**
- r/IndieDev — Development-focused, show progress
- r/IndieGaming — Player-focused, show gameplay
- r/gamedev — Technical discussion, shared learnings
- Genre-specific subs (r/roguelikes, r/metroidvania, r/tycoon, etc.)

**What works on Reddit:**
- Present your game, ask for genuine feedback, include screenshots and link gameplay videos
- Don't self-promote aggressively — contribute to discussions first
- Respond to every comment on your posts
- If someone is looking for your game type in a recommendation thread, mention your game naturally

**What gets you banned:**
- Posting the same content across multiple subs simultaneously
- Pure marketing without community participation
- Ignoring subreddit-specific rules on self-promotion frequency

### itch.io Devlog Strategy

itch.io devlogs serve as a development journal and trust-building mechanism:
- Written format with embedded screenshots and GIFs
- Biweekly or monthly cadence
- Focus on transparency: what you built, what went wrong, what's next
- Cross-link to playable builds when available
- itch.io + Steam wishlists drive long-tail attention from early exposure

Source: [itch.io Devlogs](https://itch.io/devlogs), [itch.io Marketing Guide](https://itch.io/t/646271/promoting-your-game-with-zero-budget-the-big-indiedev-marketing-guide)

### Content Repurposing Pipeline

One development milestone produces content for every platform:

```
Development milestone (new feature, art asset, bug fix)
    │
    ├── Record gameplay footage (OBS, 1-5 min)
    │      │
    │      ├── Edit into YouTube devlog (5-15 min, biweekly)
    │      ├── Cut highlight for TikTok/Reels (15-60s)
    │      ├── Extract GIF for Twitter (3-5s, ffmpeg)
    │      └── Save B-roll for press kit / trailer
    │
    ├── Write development notes
    │      │
    │      ├── itch.io devlog (full write-up)
    │      ├── Reddit post (adapted for community)
    │      └── Discord update (casual, conversational)
    │
    └── Capture screenshots
           │
           ├── Twitter/X post with commentary
           ├── Instagram post (polished)
           └── Steam store page update
```

This pipeline multiplies reach without multiplying workload. Every routine development task — from character animations to bug fixes — becomes content.

---

## 5. Steam Capsule Art Specifications

### Store Page Assets (Required Before Publishing)

| Asset | Dimensions | Format | Usage |
|-------|-----------|--------|-------|
| **Header Capsule** | 920 x 430 px | JPG | Store page top, "Recommended For You," Big Picture mode |
| **Small Capsule** | 462 x 174 px | PNG | Search results, top sellers, new releases, tag pages |
| **Main Capsule** | 1232 x 706 px | JPG | Steam homepage carousel, wishlist emails |
| **Vertical Capsule** | 748 x 896 px | JPG | Seasonal sales, newer store layouts |

**Auto-generated sizes:** The Small Capsule generates 120x45 and 184x69 versions automatically. Your logo **must be readable at 120x45 pixels** — this is the most critical test for capsule art.

### Library Assets (Required Before Release)

| Asset | Dimensions | Format | Notes |
|-------|-----------|--------|-------|
| **Library Capsule** | 600 x 900 px | JPG | Vertical tile in library overview |
| **Library Header** | 920 x 430 px | JPG | Falls back to store Header if not set |
| **Library Hero** | 3840 x 1240 px | JPG | Panoramic backdrop; artwork only, **no text** |
| **Library Logo** | 1280 x 720 px max | PNG (transparent) | Title text only, transparent background |
| **Page Background** | 1438 x 810 px | JPG | Optional ambient art; auto-generated from last screenshot if not provided |

**Library Hero Safe Area:** Keep critical content within 860x380px at center to prevent cropping across different screen sizes.

### Additional Required Assets

| Asset | Dimensions | Format | Notes |
|-------|-----------|--------|-------|
| **Screenshots** | 1920 x 1080 px minimum | JPG/PNG | Minimum 5 images, 16:9 aspect ratio, actual gameplay only |
| **Bundle Header** | 707 x 232 px | JPG | Only needed if you sell bundles |

**Screenshot rules:**
- Minimum 5 screenshots required
- Must show actual gameplay — no concept art, pre-rendered cinematics, or marketing text
- At least 4 must be "suitable for all ages" (no gore, violence, or suggestive content)
- 16:9 aspect ratio mandatory

### Design Rules (Enforced Since September 2022, Updated August 2024)

**Allowed on base capsules:**
- Game artwork
- Game title logotype
- Official subtitles

**Strictly banned (violation = ineligibility for sale featuring):**
- Review scores or press quotes
- Award logos or symbols
- Discount text ("50% Off," "On Sale Now")
- Cross-promotional imagery
- Any supplementary marketing text

**Artwork Overrides** (for temporary promotional art):
- Maximum 30-day duration before auto-expiration
- Must be localized into every supported language
- Acceptable content: major updates, seasonal events, DLC, battle passes
- Timing: Schedule to start 5 minutes before discounts go live for inclusion in wishlist emails

Sources: [Steamworks Documentation](https://partner.steamgames.com/doc/store/assets/standard), [Steamworks Asset Overview](https://partner.steamgames.com/doc/store/assets), [presskit.gg Capsule Guide](https://presskit.gg/field-guides/steam-capsule-art-guide), [Steam Capsule Design Guide](https://www.steamcapsule.com/guide), [Noble Steed Games](https://noblesteedgames.com/blog/a-handy-guide-to-graphical-assets-on-your-steam-store-page/)

### Capsule Art Design Principles

1. **The 120x45 Pixel Test:** Export your Small Capsule and verify your logo is legible at thumbnail size. If you can't read it, redesign. Balatro is a strong example — bold typography, minimal background.

2. **Genre Communication (One-Second Rule):** The capsule must convey game type instantly — farming aesthetics for cozy games, action poses for combat titles, stark environments for narrative.

3. **Logo-Background Contrast:** Position title over high-contrast areas: solid color zones, subtle gradients, or backgrounds with drop shadows. Never put light text on bright backgrounds or dark text on shadows.

4. **Compositional Simplicity:** One focal point. A single character, environment detail, or mood. Multiple competing elements create visual noise that collapses at small sizes.

5. **Consistent Visual Language:** Header, Small, Main, and Vertical capsules don't need to be identical crops, but must share color palettes, rendering style, and typography for brand coherence.

### Capsule Art Workflow

1. Create high-resolution master artwork (minimum 3840px wide)
2. Design logo treatment at largest scale (Main Capsule, 1232x706px)
3. Test readability by exporting Small Capsule at 120x45px
4. Derive all capsule sizes from master file with appropriate crops
5. Upload Library Hero (no text) and Library Logo (transparent) separately
6. Preview all assets in Steamworks before publishing
7. Use same source file for presskit imagery — consistency across Steam, press kits, and storefronts builds brand recognition

---

## 6. Screenshot Composition

### The Four Pillars of Screenshots That Sell

#### 1. Quality — Polish Before Capture

- Max out graphics settings — no one is impressed by low-quality mode
- Apply rule of thirds composition (the grid that splits the image into 9 sections — place focal points at intersections)
- Hide UI elements unless the UI is a selling point (exception: turn-based RPGs like Baldur's Gate III where the UI communicates depth)
- Remove visual glitches and clipping errors before capture
- Stage your scenes — screenshots look like candid gameplay but in reality developers spend significant time arranging scenes

#### 2. Match Player Expectations

- Show gameplay that reflects actual mechanics
- Don't doctor images to appear like a tech demo if your graphics are modest
- Show core mechanics — communicate what the game actually *is*
- Feature the type of content your genre demands (combat for action, building for sandbox, dialogue for RPG)

#### 3. Communicate Unique Selling Points

- Each screenshot should convey a distinct aspect of the game
- Present multiple USPs across your screenshot set, ordered by importance
- Use screenshots collectively to tell your game's story rather than cramming everything into single images
- Elden Ring example: every screenshot shows "open world Dark Souls" gameplay — identity is immediately clear

#### 4. Create Unresolved Tension

The most effective screenshots make the viewer's brain itch to see what happens next:
- A sword mid-swing, an explosion about to hit, a spaceship on the brink of escape
- Powerful character expressions and emotions
- Narrative teasers without context
- The Doom franchise exemplifies this — every screenshot prompts "what happens next?"

Sources: [Go Play Inside](https://goplayinside.substack.com/p/how-to-take-screenshots-that-actually), [Core Academy](https://learn.coregames.com/lessons/screenshots-and-trailers/), [Joe Sturgess/Medium](https://sturge.medium.com/a-quick-guide-to-taking-screenshots-d9706505a968), [Buildbox](https://www.buildbox.com/marketing-your-indie-game-101/)

### Screenshot Technical Requirements

- **Resolution:** 1920x1080 minimum, 4K preferred for press use
- **Aspect ratio:** 16:9 (matches Steam, most platforms)
- **Format:** PNG for lossless quality (compress to JPG for distribution)
- **Quantity:** Minimum 5 for Steam, aim for 8-10 for a strong store page
- **File naming:** `GameTitle_Screenshot_DescriptiveTag_01.png`

### Screenshot Composition Checklist

- [ ] Rule of thirds grid applied — subject is not dead center
- [ ] One clear focal point per screenshot
- [ ] UI hidden (unless it's a selling point)
- [ ] No visual glitches, clipping, or placeholder art visible
- [ ] Scene is staged for maximum visual impact
- [ ] Screenshot communicates a unique aspect of the game
- [ ] Image creates tension or curiosity ("what happens next?")
- [ ] Colors are vivid and contrast is strong (dark/murky screenshots fail)
- [ ] Minimum 1920x1080 resolution
- [ ] File is lossless PNG before any compression

### What NOT to Do

- Include alpha/disclaimer captions — wait for polished shots
- Show empty, lifeless environments
- Present generic action that doesn't convey your game's identity
- Use 47 overlapping quest markers and cluttered UI
- Show the same environment or mechanic repeatedly
- Use pre-rendered cinematics or concept art as "screenshots"

---

## 7. Social Media Content Calendar

### The 80/20 Rule

Spend 80% of posts on valuable, engaging content (development progress, behind-the-scenes, community interaction) and 20% on direct promotion (wishlist CTAs, release announcements, sale notifications).

### Weekly Posting Schedule Template

| Day | Platform | Content Type | Example |
|-----|----------|-------------|---------|
| **Monday** | Twitter/X | Screenshot Monday / New feature reveal | "Added destructible environments this weekend. Watch the walls come down." + GIF |
| **Monday** | TikTok | Behind-the-scenes clip | 30-60s of the feature being built in editor |
| **Tuesday** | Twitter/X | Development update / micro-devlog | Thread about a problem you solved |
| **Tuesday** | Reddit | r/IndieDev post with screenshots | "Feedback request: does this combat feel readable?" |
| **Wednesday** | Twitter/X | Community engagement | Poll, question, or responding to feedback |
| **Wednesday** | Instagram | Polished art showcase | Key art, character render, environment beauty shot |
| **Thursday** | Twitter/X | WIP / iteration comparison | Before/after GIF showing improvement |
| **Thursday** | TikTok | Gameplay highlight or bug compilation | Quick entertaining clip |
| **Friday** | Twitter/X | #ScreenshotSaturday prep or weekly recap | Best moment of the week |
| **Friday** | TikTok | Mechanic showcase or explanation | "How [mechanic] works in my game" |
| **Saturday** | Twitter/X | #ScreenshotSaturday | Best screenshot of the week with hashtags |
| **Sunday** | Discord | Weekly community update | Summary of week's progress, plans for next week |

### Platform-Specific Best Practices

#### Twitter/X
- **Best posting times:** Tuesday-Thursday, 9am-5pm (audience timezone)
- **Format:** Short text + GIF or screenshot. Threads for longer updates
- **Hashtags:** #IndieDev, #GameDev, #IndieGame, #ScreenshotSaturday, #WishlistWednesday, genre-specific tags
- **Engagement:** Reply to every comment, quote-tweet other devs, participate in community events

#### TikTok
- **Best posting times:** Monday-Thursday, 5pm-9pm
- **Frequency:** 3-5 posts per week minimum
- **Format:** 30-60s gameplay-focused clips. Start with visual hook, end with CTA
- **Strategy:** Quantity over perfection — every post is a lottery ticket
- **Convert:** Switch to business account, add bio link to Steam page, use key art as profile picture

#### Instagram
- **Format:** Polished screenshots, art reveals, short Reels
- **Frequency:** 2-3 posts per week
- **Stories:** Daily development snapshots, polls, Q&A
- **Best for:** Art-heavy games, games with strong visual identity

#### Discord
- **Structure:** Channels for announcements, feedback, bug reports, screenshots, off-topic
- **Cadence:** Daily presence, weekly formal updates
- **Key feature:** Playtest coordination, direct community relationship
- **Warning:** Don't start a Discord too early — an empty server hurts more than no server

#### YouTube
- **Long-form devlogs:** Biweekly to monthly, 5-15 minutes
- **Shorts:** 2-3x per week, gameplay highlights, 30-60 seconds
- **Best for:** Building deep subscriber relationships, SEO longevity (YouTube videos surface in Google searches for years)

Sources: [5W PR](https://www.5wpr.com/new/game-marketing-on-social-media-in-2025-building-interactive-campaigns-for-indie-success/), [Wayline](https://www.wayline.io/blog/social-media-marketing-indie-game-developers-launch), [Sprout Social](https://sproutsocial.com/insights/best-times-to-post-on-social-media/), [itch.io Marketing Guide](https://itch.io/t/646271/promoting-your-game-with-zero-budget-the-big-indiedev-marketing-guide)

### Content Calendar by Development Phase

#### Pre-Announcement (6+ months before launch)
- Focus: Build following, establish visual identity
- Platforms: Twitter/X, Instagram, TikTok
- Content: Art development, world building, early prototypes
- Goal: 500+ followers before announcement

#### Announcement to Wishlist Page (3-6 months before launch)
- Focus: Drive wishlists, build press relationships
- Platforms: All platforms active, Reddit and YouTube join
- Content: Announcement trailer, feature reveals, devlogs
- Goal: 2,000+ wishlists, 200+ Discord members

#### Pre-Launch Sprint (1-3 months before launch)
- Focus: Maximum wishlist velocity, press/influencer outreach
- Platforms: Full saturation, Steam events if eligible
- Content: Demo availability, streaming, countdown content
- Goal: 7,000+ wishlists (minimum for viable launch), 500+ Discord

#### Launch Week
- Focus: Convert wishlists to sales, maximize day-1 visibility
- Platforms: All platforms, launch stream, review embargo lift
- Content: Launch trailer, "available now" posts, community celebration
- Goal: 20%+ wishlist-to-sale conversion in first week

#### Post-Launch
- Focus: Sustain momentum, drive reviews, plan updates
- Platforms: Maintain all, focus on community
- Content: Patch notes, player highlights, future roadmap
- Goal: Positive review ratio, sustained daily sales

---

## 8. Influencer Outreach

### Finding the Right Creators

**Target micro-influencers** (1K-50K subscribers) over mega-creators. Micro-influencers have higher engagement rates, are more likely to respond, and their audiences are more tightly aligned with specific genres.

**Where to find them:**
- YouTube search for your game's genre + "indie" + "let's play"
- Twitch categories for similar games
- Twitter lists of gaming content creators
- Dedicated databases: [Feedspot Top 100 Indie Games YouTubers](https://videos.feedspot.com/indie_games_youtube_channels/), [Cloutboost Top 25 Indie-Covering Influencers](https://www.cloutboost.com/top-25-gaming-influencers-covering-indies-games)
- Tools: [Valadria guide](https://www.valadria.com/how-to-find-content-creators-to-play-your-game/) for systematic creator discovery
- PressEngine ([pressengine.net](https://pressengine.net/)) — managed PR and key distribution service

**Selection criteria:**
- They play games in your genre
- Their audience size matches your scale (don't pitch to 1M subscriber channels for your first game)
- They've covered indie games before (not just AAA)
- Their content style matches your game's tone
- Check recent videos — are they actively posting?

Sources: [Cloutboost Guide](https://www.cloutboost.com/blog/the-ultimate-guide-to-gaming-influencer-marketing-in-2024), [Valadria](https://www.valadria.com/how-to-find-content-creators-to-play-your-game/), [Indie Bandits](https://indiebandits.com/2023/02/06/how-to-promote-indie-games-through-influencers-by-anna-mizina/)

### Email Template Structure

#### Subject Line Formula

Include: game title + genre + key availability

**Examples:**
- `♟️ Chess Roguelike: The Ouroboros King ♟️ Steam Key Inside 🔑`
- `[Game Title] — [Genre] launching [Date] — Key available`
- `New [genre] game for your channel — [Game Title]`

**Rules:**
- Avoid spam trigger words ("free," "exclusive deal," "limited time")
- Keep concise but descriptive
- Mention Steam key availability in subject line (increases open rate)

#### Email Body Template

```
Hi [Creator Name],

I'm [Your Name], developer of [Game Title] — a [genre] where
[one-sentence hook describing the core experience].

I've been following your [specific series/video] and thought
[Game Title] would be a great fit for your channel because
[specific reason tied to their content].

Think [Known Game A] meets [Known Game B], but [your twist].

Here's what we have:
- Trailer: [link]
- Steam page: [link]
- Press kit: [link]

[Optional: Embed a GIF showing core gameplay]

[Game Title] launches [Date] on [Platforms]. I'd love to send
you a Steam key if you're interested.

[Optional: Mention press kit includes character PNGs for
thumbnails]

Best,
[Your Name]
[Studio Name]
[Email] | [Twitter/X handle]
```

#### Key Principles

- **Personalize the greeting and the "why you" section** — don't use the same template verbatim for everyone
- **Sort creators into groups** by size and content type, create specific templates per group
- **Include GIF in body** — visual proof is more compelling than text description
- **Provide character PNGs** — streamers use these for thumbnails, making coverage more likely
- **Keep it scannable** — creators get hundreds of emails, they scan, not read
- **Plain text over HTML** — styled emails may look better but trigger spam filters more often

Sources: [Oriol Cosp](https://oriolcosp.com/how-to-email-streamers-to-get-your-game-covered/), [Xsolla](https://xsolla.com/blog/how-to-distribute-game-keys-among-video-influencers), [Mailtrap](https://mailtrap.io/blog/influencer-outreach-email-templates/)

### Outreach Logistics

**Timing:**
- Reach out 4-6 weeks before your target event or launch
- For Steam Next Fest specifically: 1 week before the event opens
- Avoid major sales periods, AAA launches, or gaming events where your email will be buried
- Send during quieter periods for maximum inbox visibility

**Sending discipline:**
- Stagger sends: ~20 emails per day, split across 2 time slots
- Don't send all emails with identical text — personalize greeting and relevance
- Use a spam-checker tool before your first send
- Avoid shortened URLs (URL shorteners trigger spam filters)
- Limit total links in the email to 3-4

**Follow-up cadence:**
- Wait 3-5 days before first follow-up
- Maximum 2-3 follow-ups for most creators
- For high-priority influencers: up to 5 follow-ups interspersed with DMs
- After 3 unanswered follow-ups, move on — persistence past this point damages reputation

**Key distribution:**
- Have Steam keys pre-generated and ready to send immediately upon interest
- Include 10-15 extra keys for giveaways when sending to larger creators
- Track which keys go to which creators (spreadsheet or tool like Keymailer, Woovit)
- Revoke unused keys after 90 days

---

## 9. Steam Event Participation

### Steam Next Fest

Steam Next Fest is the single highest-impact free marketing event available to unreleased indie games. You can only participate **once per game** — pick your timing carefully.

#### 2026 Dates

| Event | Dates | Registration Deadline |
|-------|-------|-----------------------|
| February | Feb 23 — Mar 2 | ~Jan 5 |
| June | Mid-June (TBD) | ~8 weeks prior |
| October | Mid-October (TBD) | ~8 weeks prior |

#### Pre-Event Requirements

**Wishlists:** Games entering with under 1,000 wishlists earn a median of only 462 additional wishlists. Games entering with 10,000+ earn 6,360+. **SNF is where you capitalize on momentum, not where you build it.** Aim for 3,000-5,000 wishlists before registration.

**Wishlist velocity** (rate of gain in the 48 hours before the event) matters more to the algorithm than total count.

**Demo release:** Release your demo 2-4 weeks before the event opens. Most successful developers do this to build early momentum and let the algorithm start tracking performance.

Sources: [presskit.gg Next Fest Guide](https://presskit.gg/field-guides/steam-next-fest-guide), [Big Games Machine](https://www.biggamesmachine.com/steam-next-fest-marketing-strategies/), [How to Market a Game](https://howtomarketagame.com/2025/03/04/steam-next-fest-feb-2025/)

#### 8-Week Preparation Timeline

| Week | Action |
|------|--------|
| **8** | Register, audit store page, verify demo existence in Steamworks |
| **7** | Polish demo to 95% completion, add crash reporting and in-game feedback link |
| **6** | Update screenshots, ensure trailer opens with gameplay in first 5s, refine tags |
| **5** | Finalize press kit, build creator contact list (200-400 contacts) |
| **4** | Submit demo for Valve's Press Preview review (14+ day review period) |
| **3** | Send outreach emails to press and influencers, release demo publicly |
| **2** | Final livestream testing, set up Discord feedback channels |
| **1** | Final verification checks, rest before the event |

#### The Critical First 48 Hours

Days 1-2 offer relatively equal visibility to all participants. Steam collects performance data from the start — downloads, wishlists, playtime. By Day 3, the algorithm begins ranking games, and only the strongest-performing ones continue getting visibility.

**Your job in the first 48 hours:**
- Drive external traffic (social media, email list, Discord announcements)
- Be live-streaming developer commentary during peak hours (10am-8pm Pacific)
- Respond to every forum post and community hub comment
- Hotfix critical bugs immediately
- Monitor analytics in real-time

#### Demo Design for Next Fest

- **Length:** 20-40 minutes of engaging content
- **End on a cliffhanger:** Cut at the moment the player thinks "wait, I want to see what happens next" — that's when the wishlist impulse is strongest
- **Include a wishlist CTA** on the demo's end screen
- **Separate demo store page** provides valuable review feedback without affecting your base game's review score
- **Test on minimum-spec hardware** before submission
- **Key stat:** 68-88% of wishlists come from people who never play the demo — they see it on the sale page, like the capsule art, read the description, and hit the wishlist button. Your store page does the heavy lifting, not the demo itself.

#### Performance Benchmarks

| Tier | Wishlists Earned | Median Impressions |
|------|-----------------|-------------------|
| Diamond (10,000+ earned) | 10,000+ | 926,369 |
| Gold | 5,000-9,999 | ~500,000 |
| Silver | 1,000-4,999 | ~250,000 |
| Bronze (under 1,000) | < 1,000 | 92,845 |

Games earning fewer than 500 wishlists from Next Fest have fundamental issues (store page, capsule art, tags, or game concept) that need resolution before launch.

#### Post-Fest Strategy

- Analyze metrics provided by Valve
- Decide whether to maintain or remove the demo (communicate clearly either way)
- Update press kits with Next Fest performance data for future outreach credibility
- Maintain community momentum — don't go silent after the event

Sources: [How to Market a Game — Benchmarks](https://howtomarketagame.com/2025/03/26/benchmarks-how-many-wishlists-can-i-get-from-steam-next-fest/), [GMTK Substack](https://gmtk.substack.com/p/how-to-make-a-great-steam-next-fest)

### Other Steam Events

#### Seasonal Sales (Summer, Autumn, Winter, Spring)

- Released games can participate in seasonal sales with discounts
- Launch with a small discount (10-15%) to appear in both "New Releases" and "On Sale" categories simultaneously
- **Counterintuitive insight:** Launching during seasonal sales can work — Cairn launched during the 2024/2025 Winter Sale, hit the front page for a month, and got 500K demo downloads
- Plan long-term discount strategy aligned with major sale events

#### Themed Festivals

Steam runs themed festivals throughout the year:
- **Steam Strategy Fest** — strategy and simulation games
- **Steam Survival Fest** — survival and crafting games
- **Steam FPS Fest** — shooter-focused event
- **Steam Visual Novel Fest** — narrative and visual novel games
- **Steam Racing Fest** — racing games
- **Steam Puzzle Fest** — puzzle games
- **Steam RPG Fest** — role-playing games
- **Steam Tower Defense Fest** — tower defense games
- **Going Rogue** — roguelike/roguelite event

**Strategy:** Participate in every themed festival that matches your genre. These are lower-competition than seasonal sales and attract a pre-filtered audience interested in your game type.

#### In-Person Events

- **Indie Megabooth** — shared booth space at major conventions
- **Day of the Devs** — indie showcase events
- **PAX Indie Showcase** — PAX conventions
- **Genre-specific conventions** — many events offer indie sections, shared booths, or sponsorships with extras like event badges, press list access, and built-in marketing

Sources: [Callin](https://callin.io/marketing-strategies-for-indie-video-games/), [How to Market a Game](https://howtomarketagame.com/2026/02/18/the-counterintuitive-advantage-of-launching-during-steams-busiest-event/), [Indie Game Business](https://indiegamebusiness.com/indie-game-marketing-strategies/)

---

## 10. Cross-Cutting Themes

### Theme 1: Momentum Compounds

Every data point in this research reinforces the same principle: marketing momentum is self-reinforcing. Wishlists attract algorithm visibility, which attracts more wishlists. Social media followers amplify content, which attracts more followers. Press coverage attracts influencer interest, which attracts more press coverage.

**Implication:** Start marketing from day one of development, not when the game is "ready." The games that succeed at Steam Next Fest are the ones that already had momentum. The games that get press coverage are the ones that already had a press kit. Every marketing action should be considered an investment in compound growth.

### Theme 2: The Store Page Does the Selling

68-88% of Steam wishlists come from people who never play the demo. They see capsule art, read the description, watch the trailer, and click wishlist. Your store page — capsule art, screenshots, trailer, description — is your highest-leverage marketing asset. Invest proportionally.

### Theme 3: Adapt Content, Don't Duplicate

One development milestone should produce content for every platform, but adapted for each platform's format and audience norms. A YouTube devlog edit is not the same as a TikTok clip is not the same as a Twitter GIF. The content repurposing pipeline is the most efficient way to maintain presence across platforms without burning out.

### Theme 4: Micro-Influencers > Mega-Influencers

For indie games, micro-influencers (1K-50K subscribers) consistently outperform larger creators in terms of engagement rate, response rate, and audience alignment. A creator with 5K subscribers who plays your exact genre will drive more wishlists than a creator with 500K subscribers who plays everything.

### Theme 5: Ship Marketing Assets Early, Iterate

Don't wait for perfect capsule art, the perfect trailer, or the perfect press kit. Ship v1 early, measure performance, and iterate. Your first trailer will not be your last. Your first capsule art will not be your final design. The feedback loop from real audience interaction is more valuable than internal perfectionism.

---

## 11. Sources

### Trailer Creation
- [Apptamin — Create a Successful Game Trailer](https://www.apptamin.com/blog/create-a-successful-game-trailer-video-in-5-steps/)
- [Animost — How to Structure a Game Trailer](https://animost.com/tutorials/how-to-structure-a-game-trailer/)
- [Picotion — Game Trailer Complete Guide](https://picotion.com/blog/game-trailer-complete-guide/)
- [TATO Studio — Ultimate Guide to Game Trailer Types](https://tato.studio/the-ultimate-guide-to-game-trailers)
- [GameAnalytics — 9 Do's and Don'ts of Game Trailers](https://www.gameanalytics.com/blog/dos-and-donts-of-game-trailers)
- [Game Dev Things — How to Make a Great Game Trailer](https://gamedevthings.com/article/How-to-make-a-great-game-trailer_86m1sdcbw7)
- [Indie Dev Games — Indie Game Trailer Creation Guide](https://indiedevgames.com/igniting-your-indie-game-trailer-creation-a-step-by-step-guide/)
- [ModDB — How to Make a Trailer in 7+1 Steps](https://www.moddb.com/tutorials/how-to-make-a-trailer-for-your-game-in-7-1-essential-steps)

### Editing Tools
- [Kdenlive Documentation](https://docs.kdenlive.org/en/getting_started/tutorials.html)
- [XDA Developers — FOSS Video Editing Workflow](https://www.xda-developers.com/built-video-editing-workflow-with-free-open-source-tools/)
- [Romain Pellerin — Kdenlive vs DaVinci Resolve](https://romainpellerin.eu/farewell-kdenlive-hello-davinci-resolve-and-colors-explained.html)

### GIF Capture & Optimization
- [Simon Schreibt — GIF Like a Pro](https://simonschreibt.de/wft/gif-like-a-pro/)
- [ScreenToGif GitHub](https://github.com/NickeManarin/ScreenToGif)
- [ShareX](https://getsharex.com/actions)
- [Shotstack — FFmpeg MP4 to GIF Guide](https://shotstack.io/learn/convert-video-gif-ffmpeg/)
- [Mux — Create GIFs from Video Clips with FFmpeg](https://www.mux.com/articles/create-gifs-from-video-clips-with-ffmpeg)
- [zayne.io — Creating High Quality GIFs from Videos with FFmpeg](https://zayne.io/articles/gifs-from-video-with-ffmpeg)
- [pkh.me — High Quality GIF with FFmpeg](https://blog.pkh.me/p/21-high-quality-gif-with-ffmpeg.html)
- [Giphy Engineering — How to Make GIFs with FFmpeg](https://engineering.giphy.com/how-to-make-gifs-with-ffmpeg/)

### Press Kits
- [dopresskit.com — presskit()](https://dopresskit.com/)
- [presskit.html — Static Site Generator](https://github.com/pixelnest/presskit.html)
- [Press Kitty by IMPRESS](https://impress.games/press-kitty)
- [Acorn Games — Indie Dev Press Kit Guide](https://acorngames.gg/blog/2024/6/12/the-indie-devs-guide-to-assembling-the-perfect-press-kit)
- [Disobey — Video Game Press Kit Ultimate Guide](https://www.disobey.gg/blog/how-to-make-a-video-game-press-kit-the-ultimate-guide-for-indie-devs)
- [Indieformer — Press Kit Guide](https://www.indieformer.com/press-kit-guide)
- [24indie — What Goes in a Press Kit](https://24indie.com/what-goes-in-a-press-kit-the-ultimate-guide-for-indie-devs/)
- [Rob's Game Shack — How to Create a Presskit](https://robsgameshack.com/guides/how-to-create-a-presskit-for-your-indie-game/)

### Devlog Strategy
- [Guarding Pear Software — Devlogs as Audience-Building Tool](https://www.guardingpearsoftware.com/blog/why-devlogs-are-a-powerful-audience-building-tool-for-i-44788)
- [NPR — Dev Logs Window into Game Development](https://www.npr.org/2025/06/03/nx-s1-5422235/dev-logs-give-a-window-into-the-fun-and-messy-world-of-game-development)
- [Sloyd — Boost Your Game Dev Channel](https://www.sloyd.ai/blog/boost-your-game-dev-channel-3-pro-tips-for-youtube-success)
- [Marc Gauthier — 13 Entertaining Game Devlog Channels](https://marcgg.com/blog/2021/04/04/game-devlogs-list/)
- [itch.io — Promoting Your Game With Zero Budget](https://itch.io/t/646271/promoting-your-game-with-zero-budget-the-big-indiedev-marketing-guide)
- [itch.io — Promoting Games Cheaply](https://itch.io/t/304408/promoting-games-cheaply-what-worked-for-me)

### TikTok Strategy
- [Acorn Games — Indie Dev TikTok Guide 2025](https://acorngames.gg/blog/2025/8/10/the-indie-devs-guide-to-mastering-tiktok-in-2025)
- [Gamedeveloper.com — TikTok Guide for Indie Game Devs](https://www.gamedeveloper.com/business/tiktok-guide-for-indie-game-devs)

### Steam Capsule Art
- [Steamworks — Store Graphical Assets](https://partner.steamgames.com/doc/store/assets/standard)
- [Steamworks — Graphical Assets Overview](https://partner.steamgames.com/doc/store/assets)
- [presskit.gg — Steam Capsule Art Guide 2026](https://presskit.gg/field-guides/steam-capsule-art-guide)
- [Steam Capsule Design Guide](https://www.steamcapsule.com/guide)
- [Noble Steed Games — Graphical Assets Guide](https://noblesteedgames.com/blog/a-handy-guide-to-graphical-assets-on-your-steam-store-page/)
- [Game If You Are — Designing Marketable Capsule Art](https://gameifyouare.com/2021/05/18/designing-marketable-indie-game-capsule-art-for-steam-and-other-platforms/)
- [Gamedeveloper.com — Steam Image Requirements Update](https://www.gamedeveloper.com/business/steam-increases-store-image-requirements-details-phase-out-of-old-specs)

### Screenshot Composition
- [Go Play Inside — Screenshots That Actually Sell](https://goplayinside.substack.com/p/how-to-take-screenshots-that-actually)
- [Core Academy — Screenshots and Trailers](https://learn.coregames.com/lessons/screenshots-and-trailers/)
- [Joe Sturgess — Quick Guide to Taking Screenshots](https://sturge.medium.com/a-quick-guide-to-taking-screenshots-d9706505a968)
- [Gamedeveloper.com — Rule of Thirds in Level Design](https://www.gamedeveloper.com/design/level-design-lesson-22-rule-of-thirds)

### Social Media Strategy
- [5W PR — Game Marketing on Social Media 2025](https://www.5wpr.com/new/game-marketing-on-social-media-in-2025-building-interactive-campaigns-for-indie-success/)
- [Wayline — Social Media Marketing for Indie Game Launches](https://www.wayline.io/blog/social-media-marketing-indie-game-developers-launch)
- [Sprout Social — Best Times to Post 2025](https://sproutsocial.com/insights/best-times-to-post-on-social-media/)
- [Nerdbot — Indie Games Winning Without AAA Budgets](https://nerdbot.com/2025/08/05/how-indie-games-are-winning-the-marketing-game-without-aaa-budgets/)
- [How to Market a Game — itch.io Traffic Benchmarks](https://howtomarketagame.com/2025/05/12/benchmark-itch-io-traffic/)

### Influencer Outreach
- [Oriol Cosp — How to Email Streamers](https://oriolcosp.com/how-to-email-streamers-to-get-your-game-covered/)
- [Xsolla — Distribute Game Keys Among Video Influencers](https://xsolla.com/blog/how-to-distribute-game-keys-among-video-influencers)
- [Cloutboost — Ultimate Guide to Gaming Influencer Marketing 2025](https://www.cloutboost.com/blog/the-ultimate-guide-to-gaming-influencer-marketing-in-2024)
- [Valadria — How to Find Content Creators](https://www.valadria.com/how-to-find-content-creators-to-play-your-game/)
- [PressEngine](https://pressengine.net/)
- [Feedspot — Top 100 Indie Games YouTubers 2025](https://videos.feedspot.com/indie_games_youtube_channels/)
- [Indie Bandits — Promote Through Influencers](https://indiebandits.com/2023/02/06/how-to-promote-indie-games-through-influencers-by-anna-mizina/)
- [Mailtrap — Influencer Outreach Email Templates 2026](https://mailtrap.io/blog/influencer-outreach-email-templates/)

### Steam Events
- [presskit.gg — Steam Next Fest Complete Guide 2026](https://presskit.gg/field-guides/steam-next-fest-guide)
- [Big Games Machine — 11 Steam Next Fest Marketing Strategies](https://www.biggamesmachine.com/steam-next-fest-marketing-strategies/)
- [How to Market a Game — Steam Next Fest Feb 2025](https://howtomarketagame.com/2025/03/04/steam-next-fest-feb-2025/)
- [How to Market a Game — Next Fest Wishlist Benchmarks](https://howtomarketagame.com/2025/03/26/benchmarks-how-many-wishlists-can-i-get-from-steam-next-fest/)
- [How to Market a Game — Next Fest Oct 2025 Checking In](https://howtomarketagame.com/2025/10/20/steam-next-fest-october-2025-checking-in-on-the-games-that-broke-through/)
- [GMTK — How to Make a Great Next Fest Demo](https://gmtk.substack.com/p/how-to-make-a-great-steam-next-fest)
- [How to Market a Game — Counterintuitive Launch Advantage](https://howtomarketagame.com/2026/02/18/the-counterintuitive-advantage-of-launching-during-steams-busiest-event/)
- [Cloutboost — How to Market Games on Steam 2025](https://www.cloutboost.com/blog/how-to-market-games-on-steam-in-2025-5-things-every-developer-should-know)
- [Indie Game Business — Marketing Strategies 2025](https://indiegamebusiness.com/indie-game-marketing-strategies/)
- [Callin — Marketing Strategies for Indie Video Games](https://callin.io/marketing-strategies-for-indie-video-games/)

### General Marketing
- [How to Market a Game — 10 Step Plan](https://howtomarketagame.com/2021/07/12/how-to-market-your-indie-game-a-10-step-plan/)
- [ClearTap — How to Market an Indie Game](https://clevertap.com/blog/indie-game-marketing/)
- [Lionbridge — How to Market an Indie Game](https://games.lionbridge.com/blog/how-to-market-an-indie-game/)
- [Keywords Studios — Launching Your First Indie Game](https://www.keywordsstudios.com/en/about-us/news-events/news/launching-your-first-indie-game-our-marketing-leaders-share-their-expertise/)
