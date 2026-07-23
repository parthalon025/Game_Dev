# Game Preservation and Digital Heritage

**Research Date:** 2026-03-21
**Series:** GameDev #63
**Confidence:** High (multi-source corroboration across legal, technical, and organizational domains)
**Cynefin Domain:** Complex — intersecting legal, technical, economic, and cultural systems with emergent outcomes

---

## BLUF

87% of classic U.S. video games are critically endangered. Games vanish through DRM lockout, server shutdowns, platform obsolescence, licensing expiration, and media degradation. The legal framework (DMCA Section 1201) actively obstructs institutional preservation. The Yuzu lawsuit chilled the emulation community without establishing legal precedent. Consumer movements like Stop Killing Games (1.4M+ signatures) are forcing legislative attention in the EU. GOG's Preservation Program (267 titles, 1,461 fixes) and the Video Game History Foundation's Digital Library (30,000+ files) represent the most structured preservation efforts, but the problem's scale dwarfs current capacity. Developers building new games can make preservation-friendly choices today — DRM-free distribution, offline capability, open save formats, modding support, server code release at end-of-life — that determine whether their work survives the next decade.

---

## Table of Contents

1. [Why Games Disappear](#1-why-games-disappear)
2. [The Emulation Legal Landscape](#2-the-emulation-legal-landscape)
3. [ROM Preservation](#3-rom-preservation)
4. [The Video Game History Foundation](#4-the-video-game-history-foundation)
5. [GOG's Role in Preservation](#5-gogs-role-in-preservation)
6. [Source Code Archival](#6-source-code-archival)
7. [The Delisting Problem](#7-the-delisting-problem)
8. [Live Service Game Death](#8-live-service-game-death)
9. [Abandonware](#9-abandonware)
10. [Internet Archive Game Collection](#10-internet-archive-game-collection)
11. [Preservation-Friendly Design Choices](#11-preservation-friendly-design-choices)
12. [Long-Term Save Format Compatibility](#12-long-term-save-format-compatibility)
13. [Key Organizations and Movements](#13-key-organizations-and-movements)
14. [Findings, Implications, and Recommendations](#14-findings-implications-and-recommendations)
15. [Sources](#15-sources)

---

## 1. Why Games Disappear

Games disappear through five primary mechanisms, often compounding:

### 1.1 Digital Rights Management (DRM)

Always-online DRM forces players to connect to developer-hosted authentication servers even for single-player games. When those servers go offline — whether from business decisions, studio closure, or infrastructure cost-cutting — the game becomes permanently unplayable.

**Key examples:**
- **The Crew (Ubisoft, 2024):** Servers shut down March 31, 2024. Physical copies bricked. Even players who paid full retail price lost all access. Triggered the Stop Killing Games movement.
- **Denuvo:** Third-party anti-tamper DRM that requires periodic online check-ins. Games using Denuvo have a built-in expiration clock tied to server availability.
- **Games for Windows Live (Microsoft):** Authentication service sunset left dozens of titles requiring community patches or publisher intervention to remain playable. Fallout 3's save encryption failed when Microsoft's authentication servers became outdated; Bethesda had to release a patch in 2021 to bypass it.
- **SecuROM/SafeDisc:** Older DRM systems incompatible with modern Windows versions. Microsoft dropped kernel-level support for these in Windows 10, instantly breaking hundreds of legacy titles.

**Scale:** A 2025 Gamasutra analysis projected that without intervention, 70% of games released between 2010 and 2020 could be unplayable by 2030, with DRM being the single largest contributing factor.

### 1.2 Server Shutdowns

Online-dependent games cease to function when publishers terminate server infrastructure:

- **Nintendo eShop (Wii U/3DS, 2023):** Server shutdown eliminated access to ~1,000 digital-only titles that players could no longer purchase or re-download.
- **PlayStation Store (PS3/PSP/Vita, 2021):** Sony initially planned to shut down stores entirely; public backlash led to partial reversal, but PSP store was still closed.
- **Concord (Sony, 2024):** Launched August 2024, shut down September 6, 2024 — 11 days of existence. Developer Firewalk Studios was subsequently shuttered entirely.
- **Anthem (BioWare/EA, 2019–2024):** "Live service" game that received minimal content updates before servers were permanently shut down.

### 1.3 Platform Obsolescence

Hardware and software platforms become unsupported:

- **Console generations:** Each new console generation potentially orphans the previous library if backward compatibility is not maintained. The shift from physical to digital distribution has accelerated this — there's no cartridge to blow on.
- **Operating system changes:** Windows API deprecations, macOS dropping 32-bit support (Catalina, 2019), mobile OS version requirements all break older software.
- **Web platform changes:** Flash game extinction (December 2020) destroyed hundreds of thousands of browser-based games overnight. Projects like Flashpoint have archived over 200,000 Flash games, but many remain lost.
- **Middleware dependency:** Games built on licensed middleware (e.g., GameSpy for multiplayer, Bink Video for cutscenes) break when those third-party services shut down.

### 1.4 Licensing Expiration

Games containing licensed intellectual property — music, car brands, sports teams, celebrity likenesses — face removal when those licenses expire:

- **Music licensing:** Racing games, GTA titles, and rhythm games routinely lose songs. GTA IV had music removed in 2018 when licensing deals expired.
- **Sports licenses:** Annual sports titles lose league/team licensing, prompting delisting of previous years' entries.
- **Movie/TV tie-ins:** Licensed games based on films or shows are pulled when IP agreements lapse. The Scott Pilgrim game was delisted for years before a fan campaign led to its re-release.

### 1.5 Media Degradation

Physical media has finite lifespan:

- **Disc rot:** CD-ROMs, DVDs, and Blu-rays degrade over time. Early CD-ROM-based games from the 1990s are increasingly unreadable.
- **Magnetic media:** Floppy disks lose magnetic charge. 5.25" floppies from the 1980s have a practical lifespan of 10–30 years under ideal conditions.
- **Cartridge battery failure:** SNES, Game Boy, and other cartridge-based games using battery-backed SRAM for saves lose all save data when the internal battery dies (typically 15–25 years).
- **ROM chip degradation:** EPROM chips in arcade boards can lose data when exposed to UV light. Masked ROMs are more stable but still degrade over decades.

---

## 2. The Emulation Legal Landscape

### 2.1 Legal Precedent: Emulation Is Legal (With Caveats)

The foundational legal precedent for emulation legality comes from two cases:

**Sony Computer Entertainment v. Connectix Corporation (2000)**
- Ninth Circuit Court of Appeals ruled that Connectix's Virtual Game Station (PlayStation emulator) constituted fair use.
- Reverse engineering for interoperability purposes was deemed legally protected.
- Established that emulation software itself is not inherently illegal.

**Sega Enterprises v. Accolade (1992)**
- Ninth Circuit held that reverse engineering for compatibility purposes is fair use.
- Disassembly of copyrighted code to understand interface specifications was protected.

These cases established that **the emulator itself is legal**; the legality issues arise around:
1. How encryption/copy protection is circumvented (DMCA Section 1201)
2. Distribution of copyrighted game files (ROMs/ISOs)
3. Use of proprietary BIOS files

### 2.2 The Yuzu Lawsuit (Nintendo v. Tropic Haze, 2024)

**Timeline:**
- **February 26, 2024:** Nintendo of America filed suit against Tropic Haze LLC (developer of the Yuzu Switch emulator) in Rhode Island federal court.
- **March 4, 2024:** Settlement reached — Tropic Haze agreed to pay $2.4 million and permanently cease development.

**Nintendo's legal strategy:**
- Did **not** argue that emulation itself was illegal (avoiding challenge to Sony v. Connectix precedent).
- Instead, focused on **DMCA Section 1201 anti-circumvention** and **anti-trafficking** provisions.
- Claimed Yuzu circumvented Nintendo Switch encryption — the console uses AES-128-CTR and RSA-2048 encryption for game files.
- Argued "there is no lawful way to use Yuzu to play Nintendo Switch games, including because it must decrypt the games' encryption."
- Claimed the emulator facilitated piracy of over 1 million copies of *The Legend of Zelda: Tears of the Kingdom*.

**Key technical nuance:** Yuzu itself did not contain encryption keys. Users were required to dump keys from their own Switch consoles. However, Nintendo argued that providing guidance on circumventing encryption was itself a Section 1201 violation.

**Settlement terms:**
- $2.4 million payment to Nintendo.
- Permanent injunction prohibiting Yuzu development, distribution, or similar circumvention tools.
- Transfer of yuzu-emu.org domain to Nintendo.
- Prohibition on forming new entities to circumvent restrictions.

**Collateral damage:**
- **Citra** (3DS emulator), also operated by Tropic Haze, was shut down despite not being directly sued.
- **Pizza Boy** (Game Boy emulator) removed from app stores.
- **DraStic** (DS emulator) went free and open-source preemptively.
- Multiple 3DS homebrew tools pulled from GitHub.
- **Ryujinx** (another Switch emulator) was subsequently shut down after reported contact from Nintendo in October 2024.

**Legal precedent implications:**
- Because the case settled before trial, **no legal precedent was established**. The ruling has no binding effect on future cases.
- However, the practical effect was devastating — it demonstrated that emulator developers (especially those receiving income via Patreon) are vulnerable legal targets regardless of technical legitimacy.
- The case created a "chilling effect" across the emulation community without resolving the underlying legal questions.

### 2.3 MAME: A Different Legal Position

**MAME (Multiple Arcade Machine Emulator)** occupies a distinct position:

- Free and open-source (GPL-2.0 license since 2016, previously MAME-specific license).
- Explicitly frames its mission as **documentation and preservation** of arcade hardware.
- Has never been the subject of a copyright lawsuit.
- Does not distribute ROM files — only the emulation software itself.
- The MAME project's legal page states that while the emulator is legal, "most of the original games are still covered by copyright."

**Why MAME has avoided legal challenge:**
- Non-commercial (no Patreon/donation revenue model that creates a litigation target).
- Emulates hardware that is decades old (most arcade boards are 20–40+ years old).
- No active market competition — the original arcade hardware is commercially dead.
- Strong academic/preservation framing since inception.

### 2.4 DMCA Section 1201 and Preservation

The Digital Millennium Copyright Act's Section 1201 is the primary legal obstacle to game preservation in the United States:

- **Anti-circumvention:** Prohibits circumventing technological protection measures (TPMs) that control access to copyrighted works.
- **Anti-trafficking:** Prohibits manufacturing, distributing, or providing tools designed to circumvent TPMs.
- **Triennial rulemaking:** Every three years, the Copyright Office considers exemptions. Libraries and archives have limited exemptions, but they do not extend to remote access.

**2024 DMCA Triennial Review:**
- The Video Game History Foundation and Software Preservation Network petitioned for an exemption allowing libraries and archives to provide remote access to preserved games.
- The U.S. Copyright Office **denied the exemption** in October 2024.
- The VGHF condemned the ruling, stating that lobbying by rightsholder groups had "impeded" proper preservation efforts.
- Current law allows archives to break copy protection for on-premises access only — researchers must physically visit the archive to access preserved games.

---

## 3. ROM Preservation

### 3.1 What ROM Preservation Involves

ROM preservation encompasses:
- **Dumping:** Reading data from physical cartridges, discs, or arcade boards into digital files.
- **Verification:** Ensuring dumps match the original data (checksums, hash verification against known-good databases like No-Intro and Redump).
- **Cataloging:** Tracking versions, regions, revisions, prototypes, and unreleased builds.
- **Storage:** Maintaining redundant copies across multiple geographic locations and storage media.
- **Documentation:** Recording hardware specifications, dump procedures, and contextual information.

### 3.2 Key ROM Preservation Databases

| Database | Focus | Scope |
|----------|-------|-------|
| **No-Intro** | Cartridge-based consoles | ~200,000+ verified dumps |
| **Redump** | Disc-based media (CD, DVD, Blu-ray) | ~100,000+ verified dumps |
| **TOSEC** | Total software catalog (all platforms) | ~500,000+ entries |
| **MAME** | Arcade ROMs | ~45,000+ game/machine sets |
| **GoodTools (GoodSets)** | Multi-platform (legacy) | Largely superseded by No-Intro |

### 3.3 The Preservation Gap

Despite these efforts, significant gaps remain:
- **Arcade boards:** Many unique, low-run arcade boards were never dumped before the hardware failed. Custom ASICs and protection chips resist extraction.
- **Prototypes and unreleased games:** Exist on development hardware that is increasingly rare. The VGHF's 2024 acquisition of the David Marsh collection (ICOM Simulations source materials) demonstrates how precarious this material is.
- **Regional variants:** Many Japanese, European, and other regional releases remain undumped, particularly for less popular platforms.
- **Copy protection:** Some systems use protection schemes that have never been fully cracked, meaning the dump is incomplete without the protection logic.

### 3.4 Legal Status of ROMs

- **Owning the physical media** does not clearly grant the right to download a ROM from the internet — only to create a personal backup (under some interpretations of fair use).
- **Distributing ROMs** is copyright infringement in virtually all jurisdictions, regardless of whether the game is commercially available.
- **No "abandoned" exception:** Unlike trademark law, copyright does not require active commercial use. A game can be out of print for 30 years and remain fully copyrighted.
- **Duration:** Under current U.S. law (works for hire), copyright lasts 95 years from publication or 120 years from creation. Most video games will not enter the public domain until the 2070s at the earliest.

---

## 4. The Video Game History Foundation

### 4.1 Overview

The **Video Game History Foundation (VGHF)** is a 501(c)(3) nonprofit founded in 2017 by Frank Cifaldi (game historian and Digital Eclipse co-founder). It is the most prominent U.S. organization dedicated specifically to video game preservation.

**Mission:** To preserve, celebrate, and teach the history of video games.

### 4.2 The 87% Statistic

The VGHF's most cited finding: **87% of classic video games released in the United States before 2010 are out of print and effectively inaccessible through legitimate means.** This number comes from a 2023 study conducted by the Foundation and is the most frequently referenced data point in game preservation advocacy.

For comparison:
- Only ~10% of silent films survive in any form.
- ~50% of all films made before 1950 are lost.
- The game preservation crisis is approaching the scale of early film loss — but happening faster because digital media degrades more rapidly than celluloid.

### 4.3 Digital Library

- **Launched:** Early access in January 2025 (after summer 2024 beta testing).
- **Contents:** Over 30,000 files including:
  - Out-of-print game magazines with full-text searchability
  - Press kits and promotional materials
  - Game development and production documentation
  - Artwork and design materials
- **Platform:** Built on Preservica (digital preservation platform).
- **Access:** Free and open to the public.

### 4.4 Collections Acquired (2024)

| Collection | Contents |
|------------|----------|
| **David Marsh** | Source materials from ICOM Simulations (*Shadowgate*, *Uninvited*, *Deja Vu*, *Sherlock Holmes: Consulting Detective*) |
| **Craig Stitt** | Original artwork from *Spyro the Dragon*, *Ratchet & Clank*, *Sonic the Hedgehog 2* |
| **William Volk** | Documents from Activision's former VP of Technology |
| **FromSoftware promotional materials** | Donated by collector Kris Urquhart |

### 4.5 Notable Preservation Successes

- **Sega Channel:** Preserved 100+ previously lost Sega Channel ROMs.
- **Cookie's Bustle:** Freed from "copyright hell" — a game whose rights were entangled in defunct company chains, successfully traced and cleared for preservation.
- **Computer Entertainer newsletter:** Acquired and released under Creative Commons Attribution license (August 2025).
- **Mego Time-Out Nintendo commercial:** Digitized early U.S. Nintendo advertising material.
- **Unreleased Tarzan for Atari 2600:** Documented and preserved.
- **Commercial release contributions:** VGHF archival materials appeared in *Tetris Forever*, *Worms: Armageddon Anniversary Edition*, and the *Riven* remake (2024).

### 4.6 DMCA Advocacy

The VGHF has been the most vocal institutional advocate for DMCA reform affecting game preservation:
- Collaborated with the Software Preservation Network on the 2024 triennial review petition.
- VGHF Library Director testified at the April 2024 U.S. Copyright Office hearing that "most games are at risk of being lost."
- The proposed exemption would have allowed libraries and archives to provide remote access to preserved, out-of-print games. It was denied.

### 4.7 Academic Partnerships

- Supported University of Washington iSchool in securing a $250,000 grant studying gaming history accessibility.
- Supported ROMchip: A Journal of Game Histories in raising nearly $10,000.

---

## 5. GOG's Role in Preservation

### 5.1 The DRM-Free Foundation

GOG (formerly Good Old Games) has been the most commercially significant force in game preservation since its founding in 2008 by CD Projekt. Its core model — selling games DRM-free with offline installers — is inherently preservation-friendly:

- **Offline installers:** Players can download and archive complete, standalone game installers. No online authentication required.
- **Compatibility work:** GOG's internal teams adapt older games to run on modern operating systems (DOSBox configurations, wrapper scripts, shader fixes, resolution patches).
- **No revocation risk:** Unlike Steam or console digital stores, GOG cannot remotely disable access to downloaded games.

### 5.2 The GOG Preservation Program (November 2024)

GOG formalized its preservation commitment with a dedicated program:

**Scope:**
- **267 games** carry the "Preserved by GOG" stamp (as of early 2026).
- **1,461 preservation improvements** implemented across preserved titles — compatibility fixes, restored content, stability upgrades, quality-of-life improvements.
- **312 games** added through community voting on the Dreamlist platform in 2025.
- **13 million votes** cast on Dreamlist in 2025.

**What "Preserved by GOG" means:**
- GOG commits its own resources to maintaining compatibility with current and future operating systems.
- Games are tested on current systems, fixed when issues arise, and monitored for future breakage.
- Dedicated technical support for preserved titles.
- Restored content that was previously missing or broken.

**Notable restorations:**
- *Breath of Fire IV* — unavailable on PC for 25 years, restored and made playable.
- *Dino Crisis 1 & 2* — brought back to modern systems.
- *Resident Evil HD Remaster*, *Devil May Cry HD Collection* — preserved with compatibility work.
- *Cold Fear* — fully restored and released DRM-free.
- *Total War* collections — multi-title preservation.

### 5.3 Industry Leadership

- **EFGAMP membership:** GOG joined the European Federation of Game Archives, Museums and Preservation Projects in January 2025 and was elected to its board.
- **Checkpoint Award 2025:** Received for preservation activities.
- **GDC 2026:** Secured a dedicated game preservation panel.
- **Public advocacy:** GOG has been vocal about DRM-free as a preservation necessity, not just a consumer preference.

---

## 6. Source Code Archival

### 6.1 The Lost Source Code Crisis

Source code is frequently lost, destroyed, or abandoned when games become commercially obsolete:

**Notorious examples:**
- **Atari (1996 closure):** When Atari's Sunnyvale offices closed, original source code for *Asteroids*, *Centipede*, and other foundational titles was thrown out as trash.
- **Square Enix / Final Fantasy VIII:** The original PC source code was reportedly lost, requiring the remaster to be partially reconstructed.
- **Silent Hill 2 & 3 (Konami):** HD Collection suffered because Konami had lost the finished source code and had to work from incomplete beta builds.
- **Kingdom Hearts:** Square Enix reportedly lost significant source assets, complicating HD re-releases.
- **Panzer Dragoon Saga (Sega):** Source code lost, making a faithful port or remaster nearly impossible for one of the Saturn's most acclaimed games.

**Why it happens:**
- Studios treat source code as a disposable production artifact, not a long-term asset.
- Mergers, acquisitions, and studio closures result in assets being orphaned, stored on obsolete media, or discarded.
- Version control systems were not standard practice in early game development.
- Proprietary hardware development kits are discarded when console generations end.

### 6.2 Intentional Source Code Releases

Some developers have released source code, creating preservation benchmarks:

| Game | Developer | Year Released | License |
|------|-----------|---------------|---------|
| *Doom* | id Software | 1997 | GPL |
| *Quake* | id Software | 1999 | GPL |
| *Quake II* | id Software | 2001 | GPL |
| *Quake III Arena* | id Software | 2005 | GPL |
| *Doom 3* | id Software | 2011 | GPL |
| *Wolfenstein: Enemy Territory* | id Software | 2004 | GPL |
| *Marathon* trilogy | Bungie | 2024 | GPL-3.0 |
| *Meridian 59* | Near Death Studios | 2012 | Open source |
| *Team Fortress 2* | Valve | 2025 | Source code released |
| *Command & Conquer* | EA (Petroglyph) | 2020 | GPL-3.0 |
| *Star Wars Jedi Knight II/Academy* | Raven Software | 2013 | GPL-2.0 |

**Impact:** Open-source releases have spawned hundreds of source ports, engine reimplementations, and community-maintained versions. OpenMW (Morrowind engine reimplementation), GZDoom (Doom family), and Yamagi Quake II demonstrate how source code release enables indefinite preservation.

### 6.3 The GitHub Preservation Repository

The **Video Game Preservation** GitHub organization (github.com/videogamepreservation) maintains mirrors of officially released game source code, providing a centralized archive of commercially released game code that has been made publicly available.

### 6.4 Leaks vs. Legitimate Preservation

Source code leaks present an ethical dilemma for preservation:

- **Nintendo "Gigaleak" (2020) and "Teraleak" (2024):** Massive leaks of internal Nintendo source code, development tools, and prototypes. Included source for early Mario games, Pokémon titles, and development hardware documentation. Legally, these are stolen trade secrets. Pragmatically, they preserved materials that Nintendo had no plans to release.
- **Williams/Midway arcade titles (2024):** Source code for numerous classic arcade games leaked. Valuable for understanding arcade hardware but legally problematic.

The preservation community generally treats leaked source code as existing in a gray zone — it cannot be officially used in preservation projects, but researchers privately study it to understand historical development practices.

### 6.5 Sony's Internal Preservation Team

In 2022, Sony established an internal preservation team. By March 2025, the team had saved over **1,000 builds** (including alpha, beta, and release builds) across various PlayStation platforms, including source code and art assets, made available through the PlayStation 5. This represents the first major platform holder to treat internal source preservation as an institutional priority.

---

## 7. The Delisting Problem

### 7.1 What Delisting Is

Delisting is the removal of a game from sale on digital storefronts. Unlike physical retail — where copies in circulation remain available on secondary markets — delisted digital games become inaccessible to new buyers entirely.

### 7.2 Scale

The website **Delisted Games** (delistedgames.com) tracks thousands of removed titles across all platforms. The rate of delisting has accelerated significantly in the 2020s.

**Major delisting events:**
- **Sega (December 2024):** Delisted 70+ titles from Steam, Nintendo Switch, PlayStation, and Xbox simultaneously.
- **Warner Bros. (2024–2025):** Removed multiple Cartoon Network game releases from digital storefronts.
- **Activision Blizzard:** Routinely delists previous-year entries of annual franchises.
- **Forza Motorsport series (Microsoft):** Multiple entries delisted due to music and car licensing expiration — Forza Motorsport 7 was delisted in September 2021, only four years after release.

### 7.3 Causes of Delisting

1. **Licensing expiration** (most common): Music, vehicles, real-world brands, celebrity likenesses, sports leagues. When contracts expire, publishers must either renegotiate or remove the game.
2. **Supersession:** Publishers pull older titles to drive sales toward sequels, remasters, or remakes.
3. **Studio closure:** When a developer/publisher ceases operations, their catalog is often pulled rather than maintained.
4. **Quality control:** Some platforms (notably Nintendo) have removed low-quality titles from storefronts.
5. **Legal disputes:** Ownership disputes, trademark conflicts, or court orders can force removal.
6. **Platform deprecation:** When a storefront itself is discontinued (e.g., Wii Shop Channel, 2019).

### 7.4 Impact on Players

- In most cases, players who previously purchased a delisted game retain download access (Steam, PlayStation, Xbox policies generally allow re-download).
- However, this is a **platform policy**, not a legal right. Terms of service universally state that purchases are licenses, not ownership.
- New players have no legitimate way to obtain delisted games digitally.
- Physical copies become the only legal option, driving prices up dramatically on secondary markets.

---

## 8. Live Service Game Death

### 8.1 The "Games as a Service" Problem

Live service games — titles dependent on persistent server infrastructure for core gameplay — face an existential preservation challenge: when the servers die, the game dies.

Unlike single-player games with DRM (where the DRM can theoretically be removed), live service games often have no meaningful offline component. The server **is** the game.

### 8.2 Major Live Service Deaths (2023–2025)

| Game | Publisher | Launch | Shutdown | Lifespan | Notes |
|------|-----------|--------|----------|----------|-------|
| *The Crew* | Ubisoft | 2014 | Mar 2024 | 10 years | Triggered Stop Killing Games; physical copies bricked |
| *Concord* | Sony/Firewalk | Aug 2024 | Sep 2024 | **11 days** | Studio shuttered; full refunds issued |
| *Anthem* | EA/BioWare | 2019 | 2024 | ~5 years | "Anthem NEXT" overhaul canceled before servers went dark |
| *Knockout City* | EA/Velan | 2021 | 2023 | ~2 years | Attempted transition to free-to-play before shutdown |
| *Rumbleverse* | Epic/Iron Galaxy | 2022 | 2023 | ~6 months | Battle royale shut down less than a year after launch |
| *Highguard* | Various | 2025 | 2025 | Weeks | Joined the growing list of DOA live service titles |
| *CrossfireX* | Smilegate/Xbox | 2022 | 2023 | ~1 year | Delisted and servers shut down |

### 8.3 The Ownership Illusion

Ubisoft's response to The Crew shutdown crystallized the core issue. The company stated that players "cannot complain" about the shutdown because they never actually owned the game — they purchased a license to access it. Ubisoft argued players were not "deceived" by the lack of an offline version.

This position — legally defensible under current terms of service — reveals the gap between consumer expectation (I bought a game, I own it) and legal reality (you bought a revocable license to access a service).

### 8.4 The Stop Killing Games Movement

**Origin:** Launched April 1, 2024 by Ross Scott (Accursed Farms YouTube channel), two days after The Crew's server shutdown.

**Mechanism:** European Citizens' Initiative (ECI) — a formal mechanism under EU law requiring the European Commission to consider legislation if 1 million verified signatures are collected from at least 7 EU member states.

**Key milestones:**
- January 2025: Campaign stalled at ~450,000 signatures.
- June 2025: PirateSoftware controversy and resulting backlash drove a signature surge.
- July 2–3, 2025: Crossed 1 million verified signatures.
- July 31, 2025: Petition closed at **1,448,270 total signatures**.
- October 30, 2025: 689,035 signatures verified (3% invalidation rate — well below typical ECIs).
- January 2026: Verification completed; petition delivered to European Commission.

**Demands:**
- Publishers must provide concrete end-of-life plans before shutting down online-dependent games.
- Acceptable solutions include: offline modes, private server tools, server code release, or equivalent functionality preserving core gameplay.
- The campaign explicitly states it does not demand perpetual server maintenance.

**Legislative outcomes (as of March 2026):**
- **EU:** European Commission required to respond within 6 months of verification completion. Response could propose legislation, decline action, or defer to member states. Decision expected mid-2026. EU Vice President Nicolae Stefanutu publicly endorsed the initiative.
- **UK:** Parliament debated November 3, 2025. Government stated it has "no plans to amend consumer law."
- **California (US):** Digital ownership disclosure law (AB-2426) effective January 1, 2025. Requires clear labeling that digital purchases are licenses, not ownership. Does not mandate preservation but increases transparency.

**Industry opposition:** Video Games Europe (lobbying organization representing Ubisoft, EA, Activision Blizzard, Take-Two, Nintendo, Sony, Microsoft) has actively opposed the initiative.

### 8.5 Games with Excellent End-of-Life Plans

Some publishers have demonstrated preservation-friendly shutdown practices:

1. **Team Fortress 2 (Valve, 2007):** Released entire source code in 2025, enabling community-driven development to continue indefinitely.
2. **Fallout 3 (Bethesda):** Patched to bypass failed DRM encryption in 2021 when authentication servers became outdated.
3. **Crysis (Crytek):** Released a stripped version removing DRM in 2023 when activation servers stopped responding on Windows 10.
4. **Dragon Age: Origins / Mass Effect 2 (EA):** Made all DLC free and provided direct download files when EA sunset its legacy servers in 2022.
5. **City of Heroes (NCSoft):** Fan-operated private servers eventually legitimized through acquired licenses from the original publisher.
6. **Rose Online (Gravity Interactive):** Independent operators acquired licenses for community-run servers after official shutdown.
7. **Mega Man X DiVE Offline (Capcom):** When the gacha game shut down, Capcom re-released it as an offline purchase, replacing microtransactions with an internal reward system.
8. **Animal Crossing: Pocket Camp (Nintendo):** Offered account migration to an offline version with promised content updates when the mobile game was discontinued in 2024.

---

## 9. Abandonware

### 9.1 Definition and Legal Status

"Abandonware" is an informal term for software whose copyright holder has effectively abandoned commercial support — no longer selling, updating, or enforcing IP rights. It has **no legal standing** in any jurisdiction.

**Key legal facts:**
- No law in the U.S. or EU uses the term "abandonware."
- Copyright does not require active commercial exploitation. A game can be out of print for decades and remain fully copyrighted.
- Distributing abandonware meets the legal definition of software piracy.
- The DMCA provides a narrow exemption for reverse-engineering copy-protected software for preservation purposes, but this applies only to the act of preservation, not distribution.
- Practical enforcement is nearly nonexistent — rights holders rarely pursue individuals downloading 20-year-old games.

### 9.2 The Ethical Tension

The abandonware debate exposes a genuine conflict between legal rights and cultural preservation:

**Preservation argument:**
- 87% of classic games are inaccessible through legitimate channels.
- Physical media degrades. If no one preserves these games, they are permanently lost.
- Many abandonware titles have no identifiable rights holder (studios closed, IP chains broken).
- The cultural significance of games as art and historical artifacts warrants preservation.

**Rights holder argument:**
- Copyright exists to incentivize creation. Weakening it — even for old works — sets precedent.
- Some "abandoned" games later become commercially viable (re-releases, remasters, compilations).
- Rights holders may have strategic reasons for not selling a title without "abandoning" it.

### 9.3 Major Abandonware Sites

| Site | Focus | Notable Features |
|------|-------|------------------|
| **My Abandonware** | PC games (DOS, Windows) | 20,000+ titles, screenshots, manuals |
| **Abandonia** | DOS games | Community reviews, forums |
| **Archive.org Software Library** | All platforms | Legal framework as "library," browser-playable emulation |
| **RGB Classic Games** | DOS shareware/freeware | Legally clear titles only |
| **Old-Games.com** | PC games | Multilingual community |

### 9.4 The Commercial Re-emergence Problem

Abandonware sites face a practical dilemma: some "abandoned" games return to commercial availability. When GOG or a publisher re-releases a title, abandonware sites are expected to remove it — and generally do. But this creates a cycle where preservation fills a gap that commercial re-release then reclaims, without any guarantee the commercial version will itself remain available long-term.

---

## 10. Internet Archive Game Collection

### 10.1 Scale and Scope

The **Internet Archive** (archive.org) maintains the largest publicly accessible collection of playable classic games:

- **~15,000 PC games** playable in-browser.
- **6,900+ MS-DOS games** via js-dos/em-dosbox browser emulation.
- **2,500+ console games** across multiple platforms.
- **Thousands of arcade games** via JSMAME (JavaScript MAME).
- **200,000+ Flash games** preserved by the Flashpoint project, partially hosted on Archive.org.

### 10.2 Legal Framework

The Internet Archive frames its game collection under several legal theories:
- **Library exemption:** As a registered library (Section 108 of the Copyright Act), the Archive claims preservation rights.
- **Controlled digital lending:** The Archive's broader legal theory (tested in the Hachette v. Internet Archive lawsuit over ebooks) applies to lending preserved digital copies.
- **Research and scholarship:** Game collections are presented as being for "scholarship and research purposes only."

### 10.3 Legal Challenges

The Internet Archive faces significant legal pressure:
- **Hachette v. Internet Archive (2023):** Publishers won a landmark ruling against the Archive's Open Library ebook lending program. While this case focused on books, the legal reasoning (rejecting "controlled digital lending" as fair use) threatens the Archive's game preservation model.
- The ruling established that digitizing copyrighted works and lending them out — even on a one-copy-one-user basis — is not fair use when commercial alternatives exist.
- Game publishers have not yet directly challenged the game collection, but the legal foundation is weakened.

### 10.4 Unique Value

The Internet Archive's game collection is irreplaceable for several reasons:
- Many hosted games exist nowhere else in playable form.
- Browser-based emulation removes the technical barrier of setting up emulators locally.
- The Archive preserves not just games but surrounding context: manuals, box art, magazine reviews, advertisements.
- The Wayback Machine preserves game-related websites, developer blogs, and community forums that provide historical context.

---

## 11. Preservation-Friendly Design Choices

Developers building new games can make architectural and business decisions today that dramatically improve long-term preservation prospects.

### 11.1 DRM-Free Distribution

**Impact:** Highest single-factor improvement for preservation longevity.

- Release on at least one DRM-free platform (GOG, itch.io).
- If using Steam, do not layer additional DRM (Denuvo, custom solutions) on top of Steamworks — Steam itself provides lightweight DRM that has been historically removable.
- Provide standalone offline installers that do not require launcher authentication.
- If DRM is used for initial launch window protection, commit to removing it after a defined period (6–12 months).

### 11.2 Offline Capability

- Single-player games must function without any network connection.
- Avoid phoning home for analytics, telemetry, or feature flags that gate core functionality.
- If multiplayer is a component, ensure single-player content is fully accessible offline.
- Design campaign/story content to be server-independent.

### 11.3 Server Code and End-of-Life Planning

**Best practices demonstrated by industry:**
- **Release server binaries or source code** at end-of-life (precedent: *Meridian 59*, 2012 open-source; Valve's *Team Fortress 2* source release, 2025).
- **Publish server protocol documentation** so community servers can be created.
- **Convert to offline** when shutting down online-only games (precedent: Capcom's *Mega Man X DiVE Offline*).
- **License to community operators** (precedent: *City of Heroes*, *Rose Online*).
- **Make DLC free** when DLC servers shut down (precedent: EA's handling of *Dragon Age: Origins* and *Mass Effect 2*).

### 11.4 Modding and Extensibility Support

Modding dramatically extends game lifespan and creates community investment in preservation:

- **Data-driven design:** Externalize game data (levels, items, dialogue, configurations) into human-readable formats rather than compiling into binary blobs.
- **Scripting layer:** Expose game logic through a scripting language (Lua, Python, custom DSL) with a stable API.
- **Asset pipeline:** Use standard, documented formats for textures (PNG, DDS), audio (OGG, WAV), models (glTF, FBX), and data (JSON, YAML, TOML).
- **Workshop/mod distribution:** Provide official mod distribution infrastructure while also allowing manual mod installation (don't lock modding behind a platform-specific workshop).
- **Documentation:** Publish modding documentation, API references, and example mods.

### 11.5 Open Standards and Documented Formats

- Use open, documented file formats wherever possible.
- If custom binary formats are necessary, publish format specifications.
- Avoid proprietary compression or encryption on game assets that serves no anti-piracy purpose.
- Use widely-supported audio/video codecs rather than licensed proprietary ones.

### 11.6 Cross-Platform and Forward Compatibility

- Target standard graphics APIs (Vulkan, OpenGL) alongside proprietary ones (DirectX).
- Avoid hard dependencies on specific OS versions or driver versions.
- Use cross-platform frameworks and libraries where possible.
- Test on multiple OS versions and plan for forward compatibility.

---

## 12. Long-Term Save Format Compatibility

### 12.1 Why Save Formats Matter for Preservation

Save files are the player's personal artifact — their progress, choices, and investment. When save formats break, even a perfectly preserved game loses its personal connection to the player. Save compatibility is also crucial for game researchers studying player behavior and game design.

### 12.2 Common Save Format Approaches

| Format Type | Pros | Cons | Preservation Rating |
|-------------|------|------|---------------------|
| **Plain text (INI, CSV)** | Human-readable, trivially parseable | Large, no structure, easy to tamper | Excellent |
| **JSON** | Human-readable, structured, universal tooling | Verbose, no binary data support | Excellent |
| **XML** | Self-describing, schema-validatable | Very verbose, complex parsing | Good |
| **SQLite** | Structured, queryable, battle-tested, single-file | Requires SQLite library | Good |
| **MessagePack/CBOR** | Compact, structured, cross-language support | Not human-readable | Fair |
| **Protocol Buffers** | Versioned schemas, compact, backward-compatible | Requires protobuf tooling, not human-readable | Fair |
| **Custom binary** | Compact, fast, anti-tamper | Opaque, breaks on any schema change | Poor |
| **Memory dump** | Trivial to implement | Completely opaque, architecture-dependent, breaks across versions | Very Poor |

### 12.3 Library of Congress Recommended Formats

The Library of Congress's **Recommended Formats Statement** for software and video games prioritizes (in order):

1. **Uncompiled source code** — human-readable files accessible through text editors.
2. **Gold master builds** — finished products meeting platform requirements.
3. **Distribution files** — public release packages (IPA, APK, executables, media).

**Key requirements:**
- All submissions must be **free from DRM or encryption**, or include decryption keys without remote authentication.
- Submissions must include compiler specifications, version/build numbers, creation dates.
- If non-standard OS is required, a disk image must accompany the submission.
- For console/handheld games, emulated or virtual platform versions are preferred over physical hardware.

### 12.4 Preservation-Friendly Save Design

**Schema versioning:**
- Include a version number in every save file header.
- Implement forward-compatible reading: old game versions should gracefully handle save files from newer versions (ignore unknown fields rather than crash).
- Implement migration hooks: when loading an old save, upgrade its schema programmatically.

**Format selection:**
- JSON or SQLite for maximum long-term readability.
- If binary is necessary for performance, use a format with published schema (Protocol Buffers, FlatBuffers) and embed the schema definition in the game's distribution.
- Never use raw memory dumps — they are architecture-dependent, compiler-dependent, and version-dependent.

**Documentation:**
- Publish save file format specifications (even informally, in a text file shipped with the game).
- Include version migration logic in source code, clearly documented.
- Use meaningful field names, not opaque numeric IDs.

**Anti-tamper vs. preservation:**
- If save file integrity is important (competitive games, achievements), use signature verification rather than encryption. A signed-but-readable format preserves accessibility.
- If encryption is used, provide a decryption mechanism that doesn't depend on external servers.

### 12.5 The Backward Compatibility Challenge

The fundamental tension: binary save formats are chosen for efficiency (size, speed, anti-tamper), but they break catastrophically when data structures change between versions. Text formats sacrifice performance for resilience.

**Practical compromise:** Use a text-based format (JSON) with binary attachments for large data (world state, terrain maps). Version the schema. Ship the schema documentation.

---

## 13. Key Organizations and Movements

### 13.1 Preservation Organizations

| Organization | Type | Focus | Notable Achievement |
|-------------|------|-------|---------------------|
| **Video Game History Foundation** | Nonprofit (501c3) | Research, archival, advocacy | 30,000+ file digital library; 87% statistic |
| **GOG.com** | Commercial | DRM-free sales, compatibility | 267 preserved titles, EFGAMP board member |
| **Internet Archive** | Nonprofit | Universal access to knowledge | 15,000+ playable browser games |
| **MAME Project** | Open source | Arcade hardware documentation | 45,000+ machine/game sets emulated |
| **EFGAMP** | Federation | European game archives network | Coordinating institutional preservation |
| **Strong National Museum of Play** | Museum | Physical and digital game artifacts | International Center for the History of Electronic Games |
| **National Videogame Museum (UK)** | Museum | British game heritage | Physical collection and exhibitions |
| **Flashpoint (BlueMaxima)** | Community | Web game preservation | 200,000+ Flash/Shockwave/Unity Web games |
| **Digital Preservation Coalition** | Membership org | Cross-domain digital preservation | BitList (endangered digital species) |
| **Library of Congress** | Government | National collection | Recommended Formats Statement for games |
| **No-Intro / Redump** | Community | ROM verification databases | Definitive checksums for authentic dumps |

### 13.2 Community Movements

| Movement | Goal | Status |
|----------|------|--------|
| **Stop Killing Games** | EU legislation for end-of-life plans | 1.4M signatures; awaiting EC response (mid-2026) |
| **Right to Repair (gaming)** | Overlap with console modding rights | Active in US and EU |
| **#SaveYourGame** | Awareness of game disappearance | Social media advocacy |

### 13.3 Industry Preservation Efforts

| Company | Effort | Status |
|---------|--------|--------|
| **Sony** | Internal preservation team | 1,000+ builds saved by March 2025 |
| **Xbox** | Backward compatibility program | 600+ Xbox/360 games on Series X/S |
| **Nintendo** | Switch Online legacy libraries | Curated, not comprehensive; controversial subscription model |
| **Digital Eclipse** | "Interactive documentaries" (*Atari 50*, *Tetris Forever*) | Commercial preservation through premium compilations |
| **Limited Run Games** | Physical releases of digital-only games | Preservation through manufacturing |

---

## 14. Findings, Implications, and Recommendations

### 14.1 Findings

1. **The crisis is real and accelerating.** 87% of pre-2010 U.S. games are out of print. The shift to digital distribution and always-online requirements means post-2010 games may disappear even faster.

2. **Legal frameworks actively obstruct preservation.** DMCA Section 1201 prevents archives from providing remote access. The Yuzu settlement chilled emulation development without resolving underlying legal questions. Copyright terms (95+ years) mean no game will enter the public domain for decades.

3. **Commercial preservation is emerging but insufficient.** GOG's 267 preserved titles and Sony's 1,000 saved builds are meaningful but represent a tiny fraction of total output. The industry produces thousands of new titles annually.

4. **Consumer activism is producing results.** Stop Killing Games collected 1.4M signatures and California's digital ownership disclosure law took effect. Regulatory attention is building, even if legislation is slow.

5. **Technical solutions exist.** DRM-free distribution, offline capability, server code release, open save formats, and modding support are all proven patterns. The barriers are economic and cultural, not technical.

6. **Source code is the most fragile asset.** Once lost, faithful preservation or remastering becomes dramatically harder. Studios routinely discard source code as a production byproduct rather than treating it as a cultural asset.

### 14.2 Implications

- **For developers:** Every design decision that creates a server dependency or platform lock-in is a preservation decision. Games built with offline capability, open formats, and DRM-free distribution will outlast their locked-down contemporaries.
- **For players:** Digital purchases are licenses, not ownership. The only guaranteed preservation is local backups of DRM-free copies.
- **For the industry:** Regulatory pressure (EU ECI, California disclosure law) will likely increase. Proactive end-of-life planning is cheaper than reactive compliance with future legislation.
- **For preservation institutions:** The legal environment in the U.S. remains hostile. International cooperation (EFGAMP) and commercial partnerships (GOG) may be more productive than DMCA reform in the near term.

### 14.3 Recommendations for New Game Development

**Tier 1 — Low effort, high preservation impact:**
1. Release DRM-free on at least one platform (GOG, itch.io).
2. Ensure single-player content works fully offline.
3. Use human-readable save formats (JSON) with embedded version numbers.
4. Ship all game data in documented, standard formats.

**Tier 2 — Moderate effort:**
5. Publish save file format specifications.
6. Support modding through data-driven design and scripting APIs.
7. Write an internal end-of-life plan before launch (what happens when servers shut down?).
8. Use open/cross-platform graphics APIs (Vulkan, OpenGL) alongside platform-specific ones.

**Tier 3 — Significant commitment:**
9. Plan for server code release or community server handoff at end-of-life.
10. Contribute source code and assets to preservation archives upon commercial end-of-life.
11. Partner with preservation organizations (VGHF, EFGAMP) for long-term archival.
12. Build automated compatibility testing against new OS releases.

---

## 15. Sources

### DRM and Game Disappearance
- [DRM in Gaming: Challenges for Game Preservation](https://www.scoredetect.com/blog/posts/drm-in-gaming-challenges-for-game-preservation)
- [Always-on DRM — Wikipedia](https://en.wikipedia.org/wiki/Always-on_DRM)
- [Video Game Preservation Has Become an Industry Urgency — Variety](https://variety.com/vip/video-game-preservation-2024-1235981428/)
- [Video Game Preservation — Wikipedia](https://en.wikipedia.org/wiki/Video_game_preservation)

### Emulation Legality
- [Breaking Down the Yuzu Emulator Lawsuit — Romano Law](https://www.romanolaw.com/ninten-dont-breaking-down-the-yuzu-emulator-lawsuit/)
- [Nintendo v Yuzu: Legal Boundaries of Console Emulators — Managing IP](https://www.managingip.com/article/2endvauyar5ncsxzj277k/sponsored-content/nintendo-v-yuzu-the-legal-boundaries-of-games-console-emulators)
- [Switch Emulator Yuzu Settles with Nintendo — PC Gamer](https://www.pcgamer.com/software/nintendo-v-yuzu-switch-emulator-shut-down-settlement/)
- [Nintendo Weakens Yuzu — Wilson Sonsini](https://www.wsgr.com/en/insights/nintendo-weakens-emulator-upstart-yuzu-setting-off-panic-within-the-emulator-community.html)
- [WTF Happened to Yuzu — ReadOnlyMemo](https://www.readonlymemo.com/nintendo-yuzu-switch-emulator-lawsuit-settlement-explained/)
- [Yuzu and Citra Shut Down — Hackaday](https://hackaday.com/2024/03/05/yuzu-and-citra-emulators-shut-down-after-legal-pressure-from-nintendo/)
- [MAME Legal Information](https://www.mamedev.org/legal.html)
- [Legal Status and History of Emulation — Emulation General Wiki](https://emulation.gametechwiki.com/index.php/Legal_status_and_history_of_emulation)
- [Is Downloading Retro ROMs Ever Legal? — How-To Geek](https://www.howtogeek.com/262758/is-downloading-retro-video-game-roms-ever-legal/)

### Video Game History Foundation
- [Video Game History Foundation — Home](https://gamehistory.org/)
- [VGHF 2024 in Review](https://gamehistory.org/our-2024-in-review/)
- [VGHF Digital Library Early Access — Time Extension](https://www.timeextension.com/news/2025/01/the-video-game-history-foundation-digital-library-is-now-available-in-early-access)
- [VGHF Statement on DMCA 2024 Triennial Review](https://gamehistory.org/dmca-2024-statement/)
- [Cookie's Bustle Freed from Copyright Hell — VGHF](https://gamehistory.org/cookies-bustle/)
- [VGHF Digital Library on Preservica](https://preservica.com/resources/customer-stories/video-game-history-foundation)
- [Preserving Video Game History — I Love Libraries](https://ilovelibraries.org/article/preserving-video-game-history/)

### GOG Preservation
- [GOG Preservation Program](https://www.gog.com/en/gog-preservation-program)
- [Making Games Live Forever — GOG Blog](https://www.gog.com/blog/making-games-live-forever/)
- [GOG Preservation Program Launch — GOG Pressroom](https://www.gog.com/pressroom/making-games-live-forever-together/)
- [GOG Adds 10 More Games to Preservation Program — PC Guide](https://www.pcguide.com/news/gog-adds-ten-more-games-to-its-preservation-program-to-provide-long-term-support-with-drm-free-access/)
- [GOG Preservation Program — Kotaku](https://kotaku.com/gog-games-preservation-program-drm-1851696363)

### Delisting
- [Why Games Get Delisted — KeenGamer](https://www.keengamer.com/articles/features/others/why-games-get-delisted-and-why-its-hurting-gaming/)
- [Delisted Games Database](https://delistedgames.com/)
- [Sega Delisting 70+ Games — Game Rant](https://gamerant.com/sega-delists-70-games-classics-series-bundles-storefronts/)
- [Warner Bros Delisting Games — PC Gamer](https://www.pcgamer.com/games/warner-bros-is-delisting-games-again-a-half-dozen-cartoon-network-releases-have-been-removed-from-sale-on-digital-storefronts/)
- [Delisted Games Database — Gert Lush Gaming](https://gertlushgaming.co.uk/delisted-games-database/)

### Live Service Game Death and Stop Killing Games
- [Stop Killing Games in 2026 — GameHazards](https://gamehazards.com/article/stop-killing-games-2026)
- [Stop Killing Games — Dan The Price Man](https://danthepriceman.com/2025/07/24/stop-killing-games/)
- [Concord Shutdown in UK Parliament Debate — PSU](https://www.psu.com/news/concord-shutdown-used-by-uks-house-of-commons-in-debate-on-improving-video-game-consumer-protection-preservation/)
- [Ubisoft: You Never Owned The Crew — GamesRadar](https://www.gamesradar.com/games/ubisoft-says-you-cannot-complain-it-shut-down-the-crew-because-you-never-actually-owned-it-and-you-werent-deceived-by-the-lack-of-an-offline-version-to-access-a-decade-old-discontinued-video-game/)
- [The Crew Unlimited Fan Revival — In Game News](https://www.ingamenews.com/2025/09/the-crew-unlimited-fan-made-revival.html)
- [Live Service Game Graveyard — GameSpot](https://www.gamespot.com/gallery/live-service-graveyard-all-the-games-shut-down-far-too-soon/2900-5747/)
- [Concord Shutdown — Variety](https://variety.com/2024/digital/news/playstation-shuts-down-concord-refund-players-1236128208/)
- [8 Games with Excellent End-of-Life Plans](https://eirifu.wordpress.com/2025/06/29/8-video-games-with-excellent-end-of-life-plans/)

### Abandonware
- [What Is Abandonware and Is It Legal? — How-To Geek](https://www.howtogeek.com/829307/what-is-abandonware-and-is-it-legal/)
- [Abandonware — Wikipedia](https://en.wikipedia.org/wiki/Abandonware)
- [What Is Abandonware — MakeUseOf](https://www.makeuseof.com/tag/what-is-abandonware-and-is-it-legal/)
- [Abandonware Ethics — bit-tech](https://bit-tech.net/reviews/gaming/pc/abandonware-the-ethics-and-essentials/1/)

### Internet Archive
- [Internet Archive Game Collection — Lawsuit Threat — PC Gamer](https://www.pcgamer.com/a-lawsuit-against-the-internet-archive-threatens-vital-gaming-history/)
- [Video Game Preservation Challenges — Arctic World Archive](https://arcticworldarchive.org/blog/video-game-preservation/)
- [Video Game Preservation Challenges — ejournals.eu](https://ejournals.eu/en/journal/przeglad-kulturoznawczy/article/video-game-preservation-and-its-challenges)
- [DMCA Decision and Game Preservation — Argo Lawyer](https://argolawyer.com/dmca-on-video-game-preservation/)

### Source Code
- [Video Game Preservation GitHub Organization](https://github.com/videogamepreservation)
- [List of Commercial Games with Available Source Code — Wikipedia](https://en.wikipedia.org/wiki/List_of_commercial_video_games_with_available_source_code)
- [Source Code Loss Discussion — ResetEra](https://www.resetera.com/threads/source-code-loss-is-still-a-thing.372384/)
- [Lost Source Code Examples — NeoGAF](https://www.neogaf.com/threads/they-lost-the-source-code-to-what.344208/)
- [Game Industry Source Code Leaks — Retro Reversing](https://www.retroreversing.com/leaks)
- [Nintendo Data Leak — Wikipedia](https://en.wikipedia.org/wiki/Nintendo_data_leak)

### Save Formats and Preservation Standards
- [Library of Congress Recommended Formats — Software and Video Games](https://www.loc.gov/preservation/resources/rfs/software-videogames.html)
- [Saved Games — Just Solve the File Format Problem](http://justsolve.archiveteam.org/wiki/Saved_Games)
- [Save Game Formats — GDQuest](https://www.gdquest.com/tutorial/godot/best-practices/save-game-formats/)
- [Games with Offline Play Components — Digital Preservation Coalition BitList](https://www.dpconline.org/digipres/champion-digital-preservation/bit-list/critically-endangered/bitlist-games-offline-components)

### Preservation-Friendly Design
- [Awesome Game Remakes — GitHub](https://github.com/radek-sprta/awesome-game-remakes)
- [Modding as Open Source — UCI/Scacchi (PDF)](https://ics.uci.edu/~wscacchi/Papers/New/Scacchi-OSS2011.pdf)
- [Is Piracy Stealing If Buying Isn't Owning? — Official Pixel Press](https://officialpixelpress.blogspot.com/2025/07/is-piracy-stealing-if-buying-isnt-owning.html)

### Legal and Copyright
- [U.S. Copyright Office Rejects DMCA Exemption — Game Developer](https://www.gamedeveloper.com/business/u-s-copyright-office-rejects-dmca-exemption-to-support-game-preservation)
- [Video Game Preservation — Washington Post](https://www.washingtonpost.com/video-games/2022/01/12/video-game-preservation-emulation/)
- [Nintendo's Legal Victory Against Piracy — Lexology](https://www.lexology.com/library/detail.aspx?g=d2efce6f-23f9-41de-9c47-c5dca86a6b14)
- [GOG.com — Wikipedia](https://en.wikipedia.org/wiki/GOG.com)
- [Video Game History Foundation — Wikipedia](https://en.wikipedia.org/wiki/Video_Game_History_Foundation)
