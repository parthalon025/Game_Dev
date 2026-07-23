# Game Community Building & Discord Server Management

**Research Date:** 2026-03-21
**Type:** Deep Research
**Domain:** Game Development / Community Management
**Confidence:** High (multiple corroborating sources, official Discord documentation, practitioner accounts)
**Cynefin:** Complicated (known best practices exist, but execution requires expertise and adaptation)

---

## Table of Contents

1. [Discord Server Setup for Games](#1-discord-server-setup-for-games)
2. [Bot Configuration (Carl-bot, MEE6, and Others)](#2-bot-configuration-carl-bot-mee6-and-others)
3. [Channel Structure](#3-channel-structure)
4. [Role Design](#4-role-design)
5. [Announcement Strategy](#5-announcement-strategy)
6. [Community Events](#6-community-events)
7. [Toxicity Moderation](#7-toxicity-moderation)
8. [Growing from 0 to 10K Members](#8-growing-from-0-to-10k-members)
9. [Community-Driven Development](#9-community-driven-development)
10. [Beta Tester Recruitment](#10-beta-tester-recruitment)
11. [Feedback Channels](#11-feedback-channels)
12. [Onboarding New Members](#12-onboarding-new-members)
13. [Monetization and Sustainability](#13-monetization-and-sustainability)
14. [Sources](#14-sources)

---

## 1. Discord Server Setup for Games

### Why Discord for Game Communities

Discord is the dominant platform for game communities due to its real-time text/voice/video communication, free tier with rich features, bot ecosystem, and deep integration with gaming culture. As of 2025-2026, Discord supports dedicated "Game Server" templates that include pre-configured channels and permissions designed specifically for game studios and communities.

### Initial Setup Checklist

1. **Create the server** -- use Discord's "Gaming" or "Game Server" template as a starting point, or start from scratch for full control.
2. **Server settings:**
   - Set server region closest to your primary audience for lowest latency.
   - Enable Community features (Server > Settings > Enable Community) -- this unlocks Insights, Onboarding, Welcome Screen, Announcements channels, and Server Discovery.
   - Set verification level to Medium (must be registered on Discord for 5+ minutes) or High (must be a member for 10+ minutes) depending on spam risk.
   - Enable explicit content filter for all members.
3. **Server branding:**
   - Upload a high-quality server icon (512x512px minimum, game logo works best).
   - Set a server banner (960x540px) showing key art or gameplay.
   - Write a compelling server description (shown in Server Discovery and invites).
   - Add a splash invite background for premium servers.
4. **Rules and guidelines:**
   - Create a dedicated `#rules` channel with clear, numbered rules.
   - Use Discord's Rules Screening feature so new members must accept rules before interacting.
   - Keep rules concise -- 8-12 rules max. Cover: respect, no spam, no NSFW, no self-promotion without permission, language requirements, spoiler policy.
5. **Enable Server Discovery** (requires 500+ members and Community features) to appear in Discord's built-in server browser.

### Game Server Features (Discord Native)

Discord introduced dedicated Game Server features including:
- **Game Activity Status** integration showing what members are playing.
- **Linked Roles** -- connect external accounts (Steam, Xbox, PSN) to verify game ownership.
- **Stage Channels** -- for developer Q&A sessions, AMAs, and community townhalls.
- **Forum Channels** -- threaded discussions for bug reports, suggestions, and guides.
- **Events** -- scheduled events with RSVP, reminders, and voice/text integration.

**Source:** [Discord - Game Servers](https://support.discord.com/hc/en-us/articles/35370817986839-Game-Servers), [Discord Blog - Indie Game Community](https://discord.com/blog/how-to-build-an-active-and-engaged-indie-game-community-with-discord)

---

## 2. Bot Configuration (Carl-bot, MEE6, and Others)

### Carl-bot

**Overview:** Trusted by 11M+ servers. Fully customizable and modular. Best for admins who need granular control.

**Key Features:**
- **Reaction Roles** -- unlimited on free tier (250 reaction role messages). Members click emoji to self-assign roles. Supports exclusive roles (pick one from a group), multi-select, and temporary roles.
- **Auto-Moderation** -- keyword filters, link blacklists, spam detection, mention spam, duplicate message detection, invite link blocking.
- **Logging** -- message edits/deletes, member joins/leaves, role changes, channel updates, voice state changes. Highly configurable per-channel.
- **Custom Commands (Tagscript)** -- powerful scripting language for creating custom commands without code. Supports variables, conditionals, random selection, embeds.
- **Leveling System** -- XP-based leveling with role rewards at configurable thresholds. Can exclude channels/roles from XP gain.
- **Moderation** -- warn, mute, kick, ban, softban, tempban with reason tracking. Modlogs with case numbers.
- **Starboard** -- community-curated highlights channel where messages with enough star reactions get reposted.
- **Welcome/Leave Messages** -- customizable embeds with variables (username, member count, server name).

**Configuration:**
1. Invite from [carl.gg](https://carl.gg/)
2. Dashboard at carl.gg -- authenticate with Discord, select server
3. Configure modules individually: Automod > Logging > Reaction Roles > Welcome > Leveling
4. Set a `#mod-log` channel for all moderation actions
5. Configure automod exemptions for staff roles

**Best For:** Servers that need deep customization, unlimited reaction roles, and powerful logging without paying. The free tier covers nearly everything a game community needs.

**Source:** [Carl-bot Dashboard](https://carl.gg/), [Carl-bot Guide](https://discord-media.com/en/news/carl-bot2025.html)

### MEE6

**Overview:** One of the most popular Discord bots. User-friendly dashboard. Good generalist but many advanced features require Premium ($11.99/month).

**Key Features:**
- **Leveling & XP** -- members earn XP for chatting, with leaderboards and role rewards. Can announce level-ups in a specific channel.
- **Auto-Moderation** -- keyword filters, excessive caps, external links, Discord invite links, repeated text, mass mentions.
- **Welcome Messages** -- customizable with embeds and DM welcome messages.
- **Reaction Roles** -- limited on free tier (1 reaction role message), unlimited on Premium.
- **Custom Commands** -- create simple response commands.
- **Twitch/YouTube Notifications** -- announce when partnered streamers go live or upload.
- **Music** -- play music in voice channels (Premium only).
- **Tempbans/Mutes** -- timed moderation actions.
- **Analytics** -- server growth and activity metrics (Premium).

**Configuration:**
1. Invite from [mee6.xyz](https://mee6.xyz/)
2. Dashboard at mee6.xyz -- select server, toggle plugins
3. Configure each plugin independently
4. Set up moderation logging channel
5. Configure XP gain rates and announce channel

**Best For:** Small to mid-size servers that want quick, easy setup. Good starter bot. Consider Carl-bot if budget is a concern, since MEE6's most useful features are behind the paywall.

**Source:** [MEE6 Bot](https://mee6.xyz/en/), [MEE6 Guide](https://skywork.ai/skypage/en/mee6-discord-bot-guide/2032311667961307136)

### Other Notable Bots for Game Servers

| Bot | Primary Use | Key Strength | Cost |
|-----|-------------|-------------|------|
| **Dyno** | Moderation + utility | 99.99% uptime, very reliable automod, timed mutes, ban appeals | Free core, Premium $4.49/mo |
| **ProBot** | All-in-one | Free and powerful, welcome images, auto-roles, anti-raid | Free core, Premium $3.99/mo |
| **YAGPDB** | Advanced automod | Custom automations, Reddit feeds, role menus | Free |
| **Arcane** | Leveling focus | Advanced XP system, role rewards, leaderboards | Free core |
| **Ticket Tool** | Support tickets | Create/close/transcript tickets for bug reports | Free core |
| **Apollo** | Event scheduling | Recurring events, RSVP, Google Calendar sync | Free core |
| **Suggester** | Feedback | Upvote/downvote suggestions, staff review flow | Free |
| **BetaHub** | Playtesting | Bug reports, suggestion forms, tester management | Free tier available |
| **Statbot** | Analytics | Member activity, channel usage, growth trends | Free core |

### Recommended Bot Stack for Game Servers

**Minimum Viable Setup (3 bots):**
1. **Carl-bot** -- reaction roles, automod, logging, welcome messages, starboard
2. **Ticket Tool** or **BetaHub** -- support/bug report tickets
3. **Apollo** -- event scheduling

**Full-Featured Setup (5 bots):**
1. Carl-bot (roles, automod, logging)
2. MEE6 or Arcane (leveling/XP system)
3. Ticket Tool or BetaHub (tickets + bug reports)
4. Apollo (events)
5. Statbot (analytics)

**Source:** [Best Discord Moderation Bots 2026](https://blog.communityone.io/best-discord-moderation-bots-2025/), [Best Discord Bots 2026](https://blog.communityone.io/best-discord-bots/)

---

## 3. Channel Structure

### Design Principles

- **Less is more at launch.** Start with 10-15 channels maximum. Too many empty channels signal a dead server and overwhelm new members. Add channels as demand grows.
- **Category organization.** Group channels into logical categories (Discord supports up to 50 categories, each holding up to 50 channels).
- **Read-only vs. interactive.** Information channels (`#announcements`, `#rules`, `#faq`) should be read-only. Discussion channels should be open.
- **Slow mode.** Apply slow mode (5-30 seconds) to high-traffic channels to prevent spam and encourage thoughtful posts.
- **Thread-first for discussions.** Use Forum channels for topics that benefit from threaded conversation (bug reports, suggestions, guides).

### Recommended Channel Structure for a Game Server

```
--- INFO ---
#welcome              (read-only, welcome message + server guide)
#rules                (read-only, numbered rules + consequences)
#announcements        (read-only, game updates, major news -- follow-enabled)
#changelog            (read-only, version history, patch notes)
#faq                  (read-only, common questions answered)
#role-select          (reaction roles or Discord onboarding)

--- COMMUNITY ---
#general              (main chat, the town square)
#off-topic            (non-game discussion)
#introductions        (new members introduce themselves)
#media                (screenshots, clips, fan art, memes)
#content-creators     (streams, videos, articles from members)

--- GAME ---
#game-discussion      (gameplay talk, strategies, tips)
#lore                 (story discussion, theories, world-building)
#lfg                  (looking-for-group / matchmaking)
#builds-guides        (character builds, tutorials, walkthroughs)
#trading              (in-game economy, if applicable)

--- FEEDBACK ---
#suggestions          (Forum channel -- threaded, votable)
#bug-reports          (Forum channel -- threaded, with templates)
#feedback-general     (open discussion about the game)

--- SUPPORT ---
#help                 (quick questions)
#ticket-support       (bot-managed ticket system)

--- DEVELOPMENT ---
#dev-blog             (read-only, behind-the-scenes updates)
#dev-qa               (periodic open Q&A with developers)
#roadmap              (read-only, feature roadmap / Trello embed)

--- VOICE ---
General Voice 1       (open voice chat)
General Voice 2
AFK                   (auto-move after idle timeout)
```

### Scaling the Structure

| Server Size | Recommended Channels | Notes |
|-------------|---------------------|-------|
| 0-100 | 10-12 | Bare essentials. Merge game + community categories. |
| 100-500 | 15-20 | Add Forum channels for feedback. Separate game discussion from general. |
| 500-2,000 | 20-30 | Add LFG, content-creators, dev channels. Consider region-specific channels. |
| 2,000-10,000 | 30-40 | Add language-specific channels, game-mode channels, event channels. |
| 10,000+ | 40-50+ | Multiple voice lobbies, game-specific categories, staff-only areas, partner channels. |

### Forum Channels (Critical for Game Servers)

Forum channels are one of Discord's most valuable features for game communities. Each post becomes its own thread with a title, tags, and discussion. Use for:
- **Bug reports** -- tag by severity (Critical, Major, Minor, Visual), status (New, Confirmed, Fixed, Won't Fix), platform (PC, Console, Mobile).
- **Suggestions** -- tag by category (Gameplay, UI, Audio, Content), status (Under Review, Planned, Implemented, Declined).
- **Guides** -- tag by topic, difficulty, game mode.

**Source:** [Indievelopment - Discord Setup](https://www.indievelopment.uk/post/how-to-set-up-a-discord-server-for-your-indie-game-community), [Akupara Games - Dissecting Discord](https://akuparagames.medium.com/dissecting-discord-how-to-set-up-an-indie-game-discord-server-ce762c7d4dcd), [Gamedeveloper.com - Dissecting Discord](https://www.gamedeveloper.com/business/dissecting-discord-how-to-set-up-an-indie-game-discord)

---

## 4. Role Design

### Permission Hierarchy Fundamentals

Discord's role system is hierarchical -- roles higher in the list can manage roles below them but not above. Key rules:

1. **Server Owner** has all permissions and cannot be restricted.
2. **Administrator** permission grants ALL permissions and bypasses all channel-specific overrides. Assign sparingly (1-2 trusted people).
3. **Manage Roles** permission only allows creating/editing roles BELOW the user's highest role in the hierarchy.
4. **Channel overrides** take precedence over role-level permissions when explicitly set.

### Recommended Role Hierarchy (Top to Bottom)

```
--- STAFF ---
@Owner                 (server owner only, full admin)
@Administrator         (co-owner, full admin perms, 1-2 trusted people max)
@Developer             (game dev team, access to dev channels, manage messages)
@Community Manager     (manage messages, kick, mute, manage events, manage threads)
@Moderator             (manage messages, kick, timeout, view audit log)
@Trial Moderator       (manage messages, timeout -- no kick/ban)

--- SPECIAL ---
@Partner               (partner studios, creators -- cosmetic + channel access)
@Content Creator       (verified streamers/YouTubers -- cosmetic + media channel access)
@VIP / Supporter       (Patreon/Nitro boosters -- cosmetic + exclusive channel access)
@Beta Tester           (access to beta channels + feedback channels)
@OG / Founder          (early community members -- cosmetic, never removed)

--- ENGAGEMENT ---
@Level 50+ / Veteran   (auto-assigned by leveling bot)
@Level 25+ / Regular   (auto-assigned by leveling bot)
@Level 10+ / Active    (auto-assigned by leveling bot)
@Level 5+ / Member     (auto-assigned by leveling bot -- unlocks media posting)

--- SELF-ASSIGN (Reaction Roles) ---
@Announcements Ping    (opt-in for @mention in announcements)
@Event Ping            (opt-in for event notifications)
@Dev Update Ping       (opt-in for development news)
@LFG Ping              (opt-in for looking-for-group pings)
@[Platform] PC/Console/Mobile  (self-assign platform)
@[Region] NA/EU/Asia/OCE        (self-assign region)

--- BASE ---
@Verified              (passed onboarding/verification -- can chat)
@everyone              (default, minimal permissions -- view rules, view welcome)
```

### Permission Design Principles

1. **Principle of Least Privilege.** Start with minimal permissions for @everyone and add upward. New members should only see info channels and onboarding until verified.
2. **Separate cosmetic from functional.** Use color-only roles for display (platforms, regions) and keep permission-granting roles separate.
3. **Stackable permissions.** Design so roles ADD permissions, never subtract. Avoid deny overrides except for quarantine/mute scenarios.
4. **Bot roles above staff.** Bot roles must sit above the roles they need to manage (e.g., Carl-bot's role must be above @Moderator if mods use Carl-bot commands to mute).
5. **Audit trail.** Require reasons for all moderation actions. Enable Audit Log access for Community Manager and above.

### Engagement Role Thresholds (Leveling)

| Level | XP Estimate | Unlocks |
|-------|------------|---------|
| 5 | ~2 weeks active | Image/embed posting, reaction roles, media channel |
| 10 | ~1 month active | External links, custom emoji use |
| 25 | ~3 months active | Access to exclusive channels, higher rate limits |
| 50 | ~6 months active | Priority in events, custom role color |

These thresholds prevent new accounts from immediately posting links or images (common spam vector) while rewarding consistent engagement.

### Color Coding

Assign distinct colors to role tiers for visual hierarchy in the member list:
- **Staff:** Red/orange spectrum (high visibility)
- **Special:** Gold/purple (prestige)
- **Engagement:** Blue/green gradient (progression visible)
- **Self-assign:** Gray or no color (informational only)

**Source:** [Discord Roles and Permissions](https://support.discord.com/hc/en-us/articles/214836687-Discord-Roles-and-Permissions), [Discord Permission Hierarchy](https://support.discord.com/hc/en-us/articles/206141927-How-is-the-permission-hierarchy-structured), [Monni - Discord Hierarchy Explained](https://docs.monni.fyi/blog/discord-hierarchy)

---

## 5. Announcement Strategy

### Types of Announcements

| Type | Frequency | Channel | Ping |
|------|-----------|---------|------|
| Major game update / launch | Monthly or milestone | #announcements | @everyone (sparingly) |
| Patch notes / hotfix | As needed | #changelog | @Dev Update Ping role |
| Development blog / behind-the-scenes | Weekly-biweekly | #dev-blog | @Dev Update Ping role |
| Community events | Weekly | #announcements | @Event Ping role |
| Community highlights / spotlights | Weekly | #announcements | None |
| Partner/collaboration news | As needed | #announcements | None |
| Maintenance/downtime | As needed, ASAP | #announcements | @everyone |

### Writing Effective Announcements

1. **Lead with the headline.** First line should be the news. Use bold formatting and emoji sparingly for visual anchoring.
2. **Keep it scannable.** Use bullet points, headers, and short paragraphs. Posts should rarely exceed 500 words.
3. **Include visuals.** Embed screenshots, GIFs, or short video clips. Visual posts get 2-3x more engagement than text-only.
4. **Create discussion threads.** For every announcement, immediately create a thread under it for community reactions, questions, and feedback. This keeps the announcement channel clean while encouraging engagement.
5. **Use Announcement Channels (Follow feature).** Other servers can "follow" your announcement channel, automatically cross-posting announcements to their servers. This is organic reach.
6. **Time your posts.** Post during peak activity hours for your server (check Discord Insights). Generally, weekday evenings (6-9 PM in your primary timezone) and weekend afternoons perform best.
7. **Batch small updates.** Combine 3-4 minor updates into one post rather than posting them individually. Reduces notification fatigue.

### Ping Discipline

**This is critical.** Overuse of @everyone or @here is the #1 reason members mute or leave servers.

| Ping | Use Case | Frequency Cap |
|------|----------|---------------|
| @everyone | Launch day, critical emergencies, major milestones | Max 1-2 per month |
| @here | Time-sensitive events (live stream starting, limited-time offer) | Max 2-3 per month |
| @Role ping | Role-specific news (update ping, event ping) | Contextual, no hard cap |
| No ping | Routine updates, community highlights, minor news | Default |

### Announcement Formatting Template

```
## [Patch 1.2.3] Title Here

Brief summary of the update (1-2 sentences).

**New Features**
- Feature A -- brief description
- Feature B -- brief description

**Bug Fixes**
- Fixed issue where X happened when Y
- Resolved crash on Z

**Known Issues**
- Issue description (workaround: ...)

Full patch notes: [link]
Discussion thread below!
```

**Source:** [Discord Community Engagement](https://discord.com/community/community-engagement), [Discord Insights Guide](https://discord.com/community/using-insights-to-improve-community-growth-engagement), [Discord Marketing Strategy 2026](https://marketingagent.blog/2026/01/10/the-complete-discord-marketing-strategy-for-2026-from-gaming-hangout-to-community-first-revenue-engine/)

---

## 6. Community Events

### Event Categories for Game Servers

#### Competitive Events
- **Tournaments** -- bracket-style competitions (single elimination, double elimination, Swiss). Works for PvP games, speedruns, or challenge runs. Use Challonge or smash.gg for bracket management. Weekly or monthly cadence.
- **Leaderboard Challenges** -- time-limited challenges (highest score, fastest clear, most creative build). Post results in a dedicated leaderboard channel. Weekly resets.
- **Speedrun Races** -- live speedrun events where multiple players attempt the same run simultaneously. Stream on Twitch with Discord voice commentary.

#### Social Events
- **Game Nights** -- scheduled multiplayer sessions in your game or other party games. Use voice channels with 10-15 person caps. Weekly cadence works well.
- **Movie/Watch Parties** -- screen-share game trailers, dev talks, or game-adjacent movies. Use Discord's built-in streaming or Stage channels.
- **AMA (Ask Me Anything)** -- developers answer community questions live in a Stage channel or text thread. Monthly cadence. Collect questions in advance via a Forum post.
- **Karaoke/Music Night** -- casual voice events. Low barrier to entry, high social bonding.
- **Show & Tell** -- members share creations (fan art, mods, screenshots, builds). Dedicated voice + screen-share.

#### Creative Events
- **Art Contests** -- themed art submissions (character redesign, fan art, meme contest). Community voting via reactions. Monthly cadence with prizes.
- **Screenshot Contests** -- best in-game screenshot competition. Categories: Most Beautiful, Funniest, Most Epic.
- **Lore Writing Contests** -- community-written stories, character backstories, or world-building entries.
- **Mod Showcases** -- if your game supports modding, highlight community mods.

#### Engagement Events
- **Trivia Nights** -- game lore trivia, general gaming knowledge, or pop culture. Use a trivia bot (e.g., TriviaBot, Would You Bot). Weekly.
- **Scavenger Hunts** -- hide clues across Discord channels or in-game. Prizes for first to solve.
- **Daily/Weekly Challenges** -- small goals (daily quests, weekly themes) that keep members logging in.
- **Polls & Debates** -- community votes on game features, design choices, or just fun topics.

### Event Execution Checklist

1. **Schedule 1 week ahead.** Use Discord's Events feature to create the event with title, description, time, and channel.
2. **Promote 3 times.** Announcement at creation, reminder 24 hours before, ping 30 minutes before start.
3. **Assign event hosts.** Designate 1-2 staff members to run each event. Brief them on format, rules, and contingencies.
4. **Document results.** Post winners, highlights, and screenshots in an `#events-recap` channel. Public recognition drives repeat participation.
5. **Iterate.** After each event, gather brief feedback (emoji poll: "Want more of this? yes/no/different"). Drop events with consistently low attendance.

### Event Cadence Recommendations

| Server Size | Events/Week | Type Mix |
|-------------|------------|----------|
| 0-500 | 1-2 | 1 social + 1 game-related |
| 500-2,000 | 2-3 | 1 competitive + 1 social + 1 creative |
| 2,000-10,000 | 3-5 | Daily activity + 2-3 scheduled events |
| 10,000+ | 5-7 | Daily activity + community-run events with staff oversight |

### Prizes and Incentives

- **Free/low-cost:** Exclusive Discord roles, custom emoji featuring winner, spotlight in announcements, in-game items (if applicable).
- **Medium:** Game keys (partner with other indie devs for cross-promotion), Discord Nitro (1 month = $9.99).
- **High-value:** Merch, signed art prints, credit in game (NPC named after winner, item named after winner).

**Source:** [Atomcal - Discord Event Ideas](https://atomcal.com/10-discord-event-ideas-simple-fun/), [CommunityOne - Discord Event Ideas 2026](https://blog.communityone.io/guide-discord-event-ideas/), [Discord Marketing - Engaging Events](https://discordmarketing.com/creating-engaging-discord-events-tips-and-ideas/)

---

## 7. Toxicity Moderation

### The Problem

Gaming communities face elevated toxicity risks compared to other communities due to competitive dynamics, anonymity, and passionate fandoms. Unmoderated toxicity is the single fastest way to kill a community -- toxic members drive away positive contributors at a rate far exceeding their own activity.

### Multi-Layer Moderation Architecture

#### Layer 1: Discord AutoMod (Native)

Discord's built-in AutoMod provides the first line of defense. Configure in Server Settings > AutoMod.

**Keyword Filters (up to 3 custom filters):**
- Each filter supports up to 1,000 keywords.
- Use Discord's pre-built word lists: Insults & Slurs, Sexual Content, Severe Profanity.
- Add game-specific slurs, competitor game names (if relevant), and known troll phrases.
- Wildcard support catches variations (e.g., `*slur*` catches `theslurword`).

**Spam Filters:**
- Mention spam: Block messages with excessive @mentions (threshold: 5+ unique mentions).
- Repeated messages: Flag/block messages sent identically across channels.

**Actions:**
- Block message (prevents posting).
- Send alert to mod channel (for review).
- Timeout member (1 minute to 1 week).
- Flag for staff review.

**Allow Lists:**
- Exempt specific channels (e.g., bot-commands) or roles (staff) from filters.

#### Layer 2: Bot-Based Moderation

Configure Carl-bot or Dyno for advanced moderation beyond AutoMod's capabilities:

- **Anti-raid detection** -- detect sudden join floods (30+ joins in 60 seconds), auto-enable verification, lockdown channels.
- **Account age gate** -- reject or quarantine accounts younger than 7 days (common for ban evaders and spam bots).
- **Link filtering** -- whitelist approved domains only, block all others by default for new members.
- **Invite link blocking** -- prevent other Discord server invites (major spam vector).
- **Duplicate message detection** -- flag users posting identical messages across channels.
- **Warn system** -- track warnings per user, auto-escalate (3 warns = mute, 5 warns = kick, 7 warns = ban).

#### Layer 3: Human Moderation

No automated system catches everything. Human moderators handle:

- **Context-dependent toxicity** -- sarcasm, coded language, passive aggression, dogwhistles.
- **Interpersonal conflicts** -- mediating between members, de-escalating arguments.
- **Edge cases** -- content that's technically rule-compliant but clearly toxic in intent.
- **Ban appeals** -- reviewing and deciding on appeal requests.

### Moderation Team Structure

| Role | Responsibilities | Ratio |
|------|-----------------|-------|
| Community Manager | Policy, team oversight, escalations, ban appeals | 1 per server |
| Senior Moderator | Complex cases, training new mods, automod tuning | 1 per 2,000 members |
| Moderator | Active monitoring, warn/mute/kick, ticket handling | 1 per 500-1,000 members |
| Trial Moderator | Limited actions (mute/timeout only), learning period | As needed |

### Moderation Response Framework

| Offense | First | Second | Third |
|---------|-------|--------|-------|
| Minor (light rudeness, off-topic spam) | Verbal warning | Written warning (logged) | 1-hour timeout |
| Moderate (slurs, targeted insults, harassment) | Written warning + message deletion | 24-hour timeout | 7-day ban |
| Severe (threats, doxxing, CSAM, raid) | Immediate permanent ban | -- | -- |
| Repeated minor offenses (3+ warnings) | 24-hour timeout | 7-day ban | Permanent ban |

### Anti-Raid Measures

1. **Verification Level:** Set to High (must be a member for 10 minutes before chatting) during normal operations. Escalate to Highest (verified phone number) during active raids.
2. **CAPTCHA verification:** Use Carl-bot or Wick bot's verification system requiring members to complete a challenge before gaining access.
3. **Lockdown protocol:** Prepare a one-command lockdown that sets all channels to read-only for @everyone. Carl-bot and Dyno both support this.
4. **DM spam prevention:** Enable "Members must accept rules before they can talk or DM" in Community settings.
5. **Alt detection:** Bots like Wick and Double Counter can detect alt accounts by analyzing account creation date, profile patterns, and join timing.

### Moderation Logging

Set up a private `#mod-log` channel (staff-only) that records:
- All automod actions (blocked messages, timeouts).
- Manual moderation actions (warns, mutes, kicks, bans) with reason and moderator.
- Member join/leave with account age.
- Message edits and deletions (Carl-bot logging).

This creates an audit trail for consistency and accountability.

**Source:** [Discord AutoMod FAQ](https://support.discord.com/hc/en-us/articles/4421269296535-AutoMod-FAQ), [Discord Safety - Auto Moderation](https://discord.com/safety/auto-moderation-in-discord), [Discord Community - Automating Moderation](https://discord.com/community/automating-moderation-community-support), [Paxmod - Discord Moderation Best Practices](https://www.paxmod.com/blog/discord-server-moderation-best-practices)

---

## 8. Growing from 0 to 10K Members

### Phase 1: Foundation (0-100 Members)

**Goal:** Establish culture, test channel structure, build core community.

**Strategies:**
1. **Seed with real people.** Invite friends, fellow developers, gaming buddies. 20-30 genuine members create initial activity.
2. **Be present daily.** The server owner/dev team must be visibly active. Respond to every message. Start conversations. New members mirror the energy they see.
3. **Niche down hard.** "General gaming server" will not grow. "Survival horror indie game community" or "tactical RPG development" gives people a reason to join.
4. **Create a value proposition.** Why should anyone join? Exclusive dev updates, early access, direct developer interaction, or a unique community culture.
5. **Cross-promote on existing platforms.** Add Discord links to your game's Steam page, itch.io page, Twitter/X bio, Reddit flair, YouTube descriptions, and email signatures.

**Metrics to track:** Daily active users (DAU), messages per day, new member retention (do they return after day 1?).

### Phase 2: Traction (100-500 Members)

**Goal:** Establish regular activity rhythms, recruit first moderators, refine structure.

**Strategies:**
1. **Reddit engagement.** Participate genuinely in relevant subreddits (r/indiegaming, r/gamedev, genre-specific subs). Share development updates with your Discord link. Do NOT spam -- contribute value first.
2. **Content marketing.** Post devlogs on YouTube, TikTok, Twitter/X. Every piece of content should mention/link the Discord.
3. **Partner with other servers.** Find complementary communities (same genre, overlapping audience) and arrange mutual promotion. Partnership channels or shared events.
4. **Server listing sites.** Submit to Disboard, Discord.me, top.gg, and similar directories. Optimize your listing with keywords, description, and tags.
5. **Recruit moderators.** Identify the most active, positive, and mature members. Approach them privately. Start with 2-3 moderators.
6. **Start regular events.** Weekly game night or biweekly AMA with developers creates predictable engagement points.

**Metrics to track:** Weekly growth rate, visitor-to-member conversion, first-week retention rate.

### Phase 3: Momentum (500-2,000 Members)

**Goal:** Scale systems, delegate moderation, diversify content.

**Strategies:**
1. **Enable Server Discovery.** At 500 members with Community features enabled, apply for Discord's Server Discovery listing.
2. **Influencer outreach.** Identify small-to-mid YouTubers/streamers (1K-50K followers) in your genre. Offer early access or exclusive content in exchange for featuring your Discord.
3. **Referral incentives.** Track member invites (Discord shows this in Server Insights). Reward top inviters with exclusive roles.
4. **Community-generated content.** Run contests (fan art, memes, clips) where members create shareable content. Winners get featured and prizes.
5. **Expand moderation.** Add moderators to cover multiple timezones. Establish a private staff channel for coordination.
6. **Launch Forum channels.** Move suggestions and bug reports to Forum channels for better organization.

**Metrics to track:** DAU/MAU ratio (healthy = 20-30%), channel utilization (which channels are dead?), moderation action frequency.

### Phase 4: Scale (2,000-10,000 Members)

**Goal:** Automate, empower community leaders, maintain culture at scale.

**Strategies:**
1. **Community ambassadors.** Empower long-standing members as community leaders with elevated roles and event-hosting permissions. They become force multipliers.
2. **Automate onboarding.** Full onboarding flow: welcome DM -> rules acceptance -> role selection -> introduction channel. Bots handle 100% of this.
3. **Structured feedback loops.** Monthly community surveys, suggestion voting, public roadmap updates. Show members their feedback leads to changes.
4. **Press and media.** As your game grows, Discord becomes a selling point in press kits ("Join 5,000+ players in our community").
5. **Event delegation.** Community members run their own events with staff oversight. Create an event proposal channel where members pitch and schedule events.
6. **Multi-language support.** If your audience is international, add language-specific channels (e.g., #chat-es, #chat-de, #chat-pt).

**Metrics to track:** Retention (7-day, 30-day), member-to-communicator conversion rate, event attendance rates, churn rate.

### Growth Anti-Patterns (What NOT to Do)

- **Do NOT buy members.** Purchased members are bots or disengaged humans. They inflate numbers and kill engagement metrics.
- **Do NOT over-promote on Reddit.** Subreddits will ban you for self-promotion spam. Contribute first, promote second.
- **Do NOT mass-DM.** Unsolicited DMs are harassment and violate Discord TOS.
- **Do NOT neglect existing members while chasing growth.** Retention is cheaper than acquisition.
- **Do NOT add channels pre-emptively.** Empty channels (#esports, #clan-recruitment, #marketplace) when you have 50 members signals a dead server.
- **Do NOT use @everyone for trivial announcements.** Members mute and leave.

### Key Metric: 500 Active > 5,000 Inactive

Focus on engagement quality over member count. Server health indicators:
- **Healthy DAU/MAU:** 20-30%
- **Healthy communicator ratio:** 10-15% of members post weekly
- **Healthy retention:** 40-50% of new members return within 7 days
- **Unhealthy churn:** >5% monthly attrition of established members signals a problem

**Source:** [Hashmeta - Discord Growth Guide 0-10K](https://hashmeta.com/blog/discord-server-growth-the-complete-guide-to-building-from-zero-to-10000-members/), [SweepWidget - First 1000 Members](https://sweepwidget.com/blog/get-more-discord-members), [David V. Kimball - 10K Member Server](https://davidvkimball.medium.com/what-ive-learned-from-running-a-10-000-member-discord-server-60c4f613a63d), [Dead Chat Reviver - Grow Server Quickly](https://chat-reviver.com/help-center/resources/grow-your-discord-server-quickly), [GameSync Consulting - How to Grow](https://gamesync.consulting/how-to-grow-your-discord-server/)

---

## 9. Community-Driven Development

### What It Is

Community-driven development (CDD) is the practice of incorporating player feedback, suggestions, and priorities into the game development process as a structured input -- not just a nice-to-have, but a systematic loop.

### The Feedback Loop

```
Build -> Share -> Listen -> Prioritize -> Integrate -> Communicate -> Repeat
```

1. **Build** a feature or prototype.
2. **Share** it with the community (playable build, screenshots, video).
3. **Listen** -- collect structured feedback (not just opinions, but use cases, pain points, and observed behavior).
4. **Prioritize** -- developers decide what feedback to act on based on design vision, frequency of feedback, and feasibility.
5. **Integrate** -- implement changes.
6. **Communicate** -- tell the community what changed and WHY. Credit the feedback that drove it.
7. **Repeat.**

### Discord Channels for CDD

- **#suggestions** (Forum channel) -- members post feature requests. Other members upvote. Tags: Gameplay, UI, Audio, Content, Quality of Life. Status tags: Under Review, Planned, In Progress, Shipped, Declined.
- **#dev-qa** -- periodic threads where devs answer community questions openly.
- **#roadmap** -- a read-only channel with an embedded Trello board, Notion page, or image showing planned features and priorities.
- **#behind-the-scenes** -- WIP screenshots, design process, art iterations. Builds emotional investment.
- **#polls** -- quick community votes on specific decisions ("Which weapon design do you prefer?").

### Best Practices

1. **Transparency about scope.** Be honest about what you can and cannot implement. "We love this idea but it's out of scope for v1.0 -- we're tracking it for a future update" is better than silence.
2. **Show the impact.** When you implement community-suggested changes, explicitly credit the community: "Based on your feedback, we've redesigned the inventory system." This reinforces the loop and encourages more feedback.
3. **Don't design by committee.** Community feedback is an input, not a decision. The design vision stays with the development team. Communicate this clearly: "We value your feedback and it shapes our priorities, but final design decisions are ours."
4. **Structured collection over noise.** Free-form chat generates noise. Forum channels with templates and tags generate actionable data.
5. **Regular cadence.** Weekly or biweekly "This Week in Development" posts maintain the rhythm. Even "no major updates this week, but here's what we're working on" keeps the loop alive.

### Successful Examples

| Game | Platform | Approach | Outcome |
|------|----------|----------|---------|
| **Hades** | Discord + Early Access | Regular builds, patch notes, community feedback threads | Game of the Year, universally praised |
| **Baldur's Gate 3** | Discord + Steam EA | 3 years of Early Access, community-reported bugs prioritized | Record-breaking RPG launch |
| **Deep Rock Galactic** | Discord + Reddit | "Rock and Stone" culture, community-driven event design | Sustained player base years post-launch |
| **Valheim** | Discord + Steam EA | Community bug reports, feature requests tracked publicly | 10M+ sales |
| **Stardew Valley** | Reddit + Forums | Solo dev incorporating community feedback across major updates | Enduring cultural phenomenon |

### Risks of Community-Driven Development

- **Vocal minority bias.** The loudest members are not representative. Supplement Discord feedback with analytics, telemetry, and broader surveys.
- **Feature creep.** Every suggestion sounds good. Without discipline, the scope spirals. Maintain a clear design vision.
- **Entitlement.** Some members will feel their feedback entitles them to have it implemented. Set expectations early.
- **Burnout.** Managing community feedback is work. Delegate to community managers, not just developers.

**Source:** [Lenovo - Early Access Games](https://www.lenovo.com/us/en/glossary/early-access/), [Slavna Studio - Player Feedback](https://www.slavnastudio.com/blog/the-significance-of-player-feedback-in-game-development/), [MoldStud - Player Feedback Impact](https://moldstud.com/articles/p-the-impact-of-player-feedback-on-game-design-incorporating-community-ideas-and-suggestions), [TransPerfect - Community Feedback](https://www.transperfectgames.com/blog/power-players-how-community-feedback-shapes-modern-game-development), [Feature Upvote - Player Feedback in Early Access](https://featureupvote.com/blog/player-feedback-early-access/)

---

## 10. Beta Tester Recruitment

### Recruitment Strategy

#### Where to Find Testers

| Source | Quality | Volume | Cost |
|--------|---------|--------|------|
| Your Discord community | Highest | Low-Medium | Free |
| Reddit (r/playmygame, r/indiegaming, r/betatests) | Medium-High | Medium | Free |
| Twitter/X dev community | Medium | Medium | Free |
| itch.io community | Medium | Low-Medium | Free |
| FirstLook.gg | High (pre-screened) | Medium-High | Paid platform |
| BetaFamily | Medium | High | Free + Paid tiers |
| Beta testing Discord servers | Medium | Medium | Free |
| Steam Playtest feature | Medium | High | Free (Steam platform) |

#### Discord-Specific Recruitment Flow

1. **Create a #beta-signup channel** with a clear application form (Google Form or Bot-based form). Collect: platform, play hours/week, testing experience, genre preferences, timezone.
2. **Announce the beta program** in #announcements with specific details: what you're testing, expected time commitment, NDA requirements (if any), and what testers get in return.
3. **Use a beta-tester role** that grants access to exclusive channels:
   - `#beta-general` -- discussion among testers
   - `#beta-bugs` -- Forum channel with bug report template
   - `#beta-feedback` -- structured feedback collection
   - `#beta-builds` -- download links and build notes
4. **Create a clear feedback template:**
   ```
   **Bug/Feedback Title:**
   **Type:** [Bug / Suggestion / UX Issue / Performance]
   **Platform:** [PC / Console / Mobile]
   **Steps to Reproduce:** (if bug)
   **Expected vs. Actual Behavior:** (if bug)
   **Screenshot/Video:** (if applicable)
   **Priority (your assessment):** [Critical / Major / Minor / Cosmetic]
   ```
5. **Stagger access.** Start with 10-20 trusted testers (friends of friends tier), expand to 50-100 (community veterans), then open wider. This prevents overwhelming your bug pipeline.

### Tester Motivation and Retention

Players volunteer for three primary reasons:

1. **Feedback-Driven** -- want meaningful involvement in development, provide detailed insights, want to see their feedback lead to changes. Motivate with: public acknowledgment of their reports, status updates on bugs they filed, credit in the game.
2. **Reward-Driven** -- respond to recognition and tangible rewards. Motivate with: exclusive Discord roles (beta tester badge), early access to content, in-game items, credits listing.
3. **Experience-Driven** -- crave early access and insider status. Motivate with: preview builds, behind-the-scenes content, direct developer interaction.

### Tester Management

- **Set expectations up front.** Be explicit about time commitment, NDA terms, communication expectations, and what happens when the beta ends.
- **Communicate actively.** Weekly "Beta Status Update" posts in the beta channels. Acknowledge known issues, share fix timelines, thank specific testers for impactful reports.
- **Segment testers.** Track who provides actionable feedback vs. who just plays. Promote high-quality testers to "Senior Tester" or "QA Lead" roles.
- **Rotate testers.** For longer betas, bring in fresh eyes periodically. Existing testers develop blindness to UX issues.
- **Recognize contributions.** End-of-beta summary crediting top contributors. Consider including beta testers in game credits.

### Critical Warning: Community Bias

**Your Discord community is not representative of your general audience.** The fact that someone joined your Discord means they are more engaged than the average player who will buy your game. Beta feedback from Discord members tends to skew toward:
- Higher skill/experience level
- Higher tolerance for bugs
- Stronger opinions on niche features
- More engagement with meta/community features

**Mitigate this** by also recruiting testers from outside your community (Reddit, Steam Playtest, FirstLook) and by running usability tests with people who have never heard of your game.

**Source:** [FirstLook.gg - Finding Playtesters](https://firstlook.gg/blog/how-to-find-more-playtesters/), [Games User Research - Discord Playtests](https://gamesuserresearch.com/run-a-playtest-with-your-discord-community/), [Wayline - Community Building for Indie Game Devs](https://www.wayline.io/blog/community-building-indie-game-devs-discord-alpha-testing)

---

## 11. Feedback Channels

### Channel Types for Feedback Collection

#### 1. Forum Channels (Recommended for Structured Feedback)

Discord's Forum channels are the gold standard for game feedback because each post is a self-contained thread with:
- **Title** -- forces members to summarize their feedback
- **Tags** -- categorize by type, status, platform
- **Thread discussion** -- focused conversation per topic
- **Sorting** -- newest, oldest, most active

**Setup for `#suggestions` Forum:**
- Required tags: Gameplay, UI/UX, Audio, Content, Quality of Life, Accessibility
- Status tags (mod-only): New, Under Review, Planned, In Progress, Shipped, Declined
- Post template: "What feature do you want? Why do you want it? How do you envision it working?"
- Guidelines pinned: one suggestion per post, search before posting, be specific

**Setup for `#bug-reports` Forum:**
- Required tags: Critical, Major, Minor, Visual, Performance
- Status tags (mod-only): New, Confirmed, In Progress, Fixed, Cannot Reproduce, Won't Fix
- Post template: see bug report template in Section 10

#### 2. Suggestion/Voting Bots

| Bot | How It Works | Best For |
|-----|-------------|----------|
| **Suggester** | Members submit suggestions via command. Staff approve/deny. Community upvotes/downvotes approved suggestions. Status tracking. | Mid-to-large servers wanting structured workflow |
| **BetaHub Bot** | Form-based submissions, auto-categorization, developer dashboard, tester tracking | Game developers specifically |
| **Feature Upvote** | External board (web-based) with Discord integration. Posts sync between Discord and web board. | Teams wanting a public-facing feature board |
| **Featurebase** | Upvoting, comments, roadmap, changelog -- all integrated with Discord | Teams wanting a product management tool |

#### 3. Quick Feedback Channels

- **#feedback** (text channel) -- unstructured, conversational feedback. Good for capturing spontaneous reactions. Review daily and extract actionable items.
- **#polls** -- regular polls using Discord's built-in poll feature or bot-generated polls. Good for A/B decisions ("Which art style?").
- **#first-impressions** -- specifically for new players to share their first 30-minute experience. Incredibly valuable for onboarding UX. Restrict to members who joined within the last 7 days.

### Feedback Processing Pipeline

```
Collection -> Triage -> Categorize -> Prioritize -> Decide -> Communicate
```

1. **Collection:** Feedback arrives in Discord channels, external boards, or support tickets.
2. **Triage (daily):** Community manager reviews new submissions, removes duplicates, merges similar items, rejects off-topic or abusive submissions.
3. **Categorize:** Tag by area (gameplay, UI, performance, content), platform, and severity/impact.
4. **Prioritize (weekly):** Development team reviews categorized feedback. Cross-reference with analytics/telemetry data. Apply impact vs. effort matrix.
5. **Decide:** Accept, defer, or decline. Document reasoning.
6. **Communicate:** Update the suggestion's status tag. If declined, post a brief explanation. If accepted, add to public roadmap.

### What NOT to Do with Feedback

- **Do not ignore it.** Unanswered feedback channels become graveyards. Even a "we've seen this, adding to our review" response is better than silence.
- **Do not over-promise.** "Great idea, we'll add it!" creates expectations. "This is interesting, we're discussing it internally" is safer.
- **Do not argue with feedback.** "That's not how it's designed to work" shuts down the conversation. "Can you tell me more about what you expected?" opens it.
- **Do not let volume dictate priority.** 50 requests for a cosmetic feature vs. 5 reports of a game-breaking bug. Bug wins.

**Source:** [Feature Upvote - Best Feedback Discord Bots](https://featureupvote.com/blog/best-feedback-discord-bots/), [BetaHub - Collect Suggestions on Discord](https://betahub.io/resources/collect-game-suggestions-discord-bot-betahub/), [Feature Upvote - Feedback Board for Game Developers](https://featureupvote.com/feedback-board-for-game-developers/), [Featurebase - Discord Integration](https://www.featurebase.app/integrations/discord)

---

## 12. Onboarding New Members

### Discord's Native Onboarding System

Discord's Community Onboarding feature (available to all Community-enabled servers) provides a guided first experience:

1. **Welcome Screen** -- customizable splash with server description, featured channels, and emoji.
2. **Onboarding Questions** -- new members answer multiple-choice questions that auto-assign roles and show/hide channels.
   - Example: "What platform do you play on?" -> assigns @PC, @Console, or @Mobile
   - Example: "What interests you?" -> shows #lore, #pvp, #modding based on selections
3. **Default Channels** -- 7+ channels must be visible by default (Discord requirement).
4. **Server Guide** -- sequential walkthrough pages explaining the server's purpose, channels, and rules.

**Requirements:** Community features enabled, minimum 7 default channels, at least 5 channels where @everyone can view and send messages.

### Custom Onboarding Flow (Bot-Assisted)

For more control, layer bot verification on top of Discord's native onboarding:

```
Member Joins
  -> Sees welcome message in #welcome (auto-posted by Carl-bot/MEE6)
  -> Rules Screening (must accept rules)
  -> Onboarding questions (role selection)
  -> DM welcome (bot sends server guide + key links)
  -> #introductions (prompted to introduce themselves)
  -> First interaction tracked (Statbot analytics)
```

### Welcome Message Best Practices

1. **Keep it under 200 words.** New members do not read long welcome messages.
2. **Include 3 things:**
   - What this server is (1 sentence)
   - What to do first (accept rules, pick roles, introduce yourself)
   - Where to go for help (link to #help or support ticket)
3. **Use an embed** for visual appeal. Include server icon, color-coded border, and fields.
4. **Personalize.** Include `{user}` mention and `{membercount}` variables.

### Welcome Message Template (Carl-bot Embed)

```
Welcome to [Game Name] Community, {user}! You're member #{membercount}.

**Get Started:**
1. Read #rules
2. Grab your roles in #role-select
3. Introduce yourself in #introductions
4. Jump into #general and say hi!

**Quick Links:**
- Game Website: [link]
- Bug Reports: #bug-reports
- Feature Requests: #suggestions
- Need Help? #help
```

### Verification Options

| Method | Security Level | User Friction | Best For |
|--------|---------------|---------------|----------|
| Discord native (email verified) | Low | None | Small/casual servers |
| Rules Screening | Low | Very Low | All servers (recommended minimum) |
| Reaction verification (Carl-bot) | Medium | Low | Anti-bot, simple |
| CAPTCHA (Wick, AltDentifier) | High | Medium | Anti-raid, high-traffic |
| Question-based (Dyno, MEE6) | Medium | Medium | Niche communities |
| Phone verification (Discord native) | Highest | High | Emergency anti-raid only |

### Reducing New Member Drop-Off

Discord's "first-week retention" metric (proportion of members returning 7-14 days after joining) is the most important growth indicator.

**Tactics to improve retention:**

1. **Immediate value.** The first 60 seconds determine if a new member stays. Minimize friction, maximize clarity.
2. **Social connection within 24 hours.** Members who have a conversation within their first day are significantly more likely to return. Prompt introductions and have staff/regulars respond warmly.
3. **Visible activity.** New members joining a quiet server leave immediately. Maintain baseline activity through scheduled events, daily topics, and active staff presence.
4. **No channel overload.** Onboarding should show 7-10 channels max initially. Reveal more as engagement deepens (either via roles or by using channel permission tiers).
5. **Follow-up.** Some bots can send a follow-up DM 24-48 hours after joining: "Hey! We noticed you haven't posted yet. Here are some active conversations to jump into..."
6. **Track and act.** Use Discord Insights or Statbot to monitor where new members drop off. If 80% leave without posting, your onboarding has a gap.

**Source:** [Discord - Community Onboarding FAQ](https://support.discord.com/hc/en-us/articles/11074987197975-Community-Onboarding-FAQ), [Discord Blog - Community Onboarding](https://discord.com/blog/community-onboarding-welcome-your-new-members), [Discord Community - Onboarding New Members](https://discord.com/community/onboarding-new-members), [Mava - Discord Onboarding](https://www.mava.app/blog/discord-onboarding-how-to-welcome-new-members)

---

## 13. Monetization and Sustainability

### Revenue Models for Game Discord Servers

#### Patreon Integration

The most established model for Discord community monetization. Patreon's Discord integration automatically assigns roles based on tier.

**Setup:**
1. Create tiers on Patreon (e.g., $3/Supporter, $10/VIP, $25/Founder)
2. Link Patreon to Discord in Patreon's app settings
3. Map each tier to a Discord role
4. Create exclusive channels visible only to those roles
5. Bot automatically grants/revokes roles as subscriptions change

**Tier Design:**
| Tier | Price | Perks |
|------|-------|-------|
| Supporter | $3-5/mo | Exclusive role color, supporter channel, early patch notes |
| VIP | $8-12/mo | All above + dev Q&A access, vote in design polls, behind-the-scenes |
| Founder | $20-30/mo | All above + name in credits, monthly voice chat with dev, signed merch |

**Key metric:** Industry leaders achieve 10-20% subscription conversion rates. For a 1,000-member server, expect 20-50 paying supporters at best.

#### Discord Server Subscriptions (Native)

Discord now offers built-in Server Subscriptions, allowing server owners to create tiered paid memberships directly within Discord -- no external platform needed.

- Pricing is flexible (set your own price per tier).
- Discord takes a 10% cut.
- Members subscribe and get roles/perks automatically.
- No need for Patreon integration if you want to stay Discord-native.

#### Other Revenue Channels

- **Merch drops** -- announce limited merch in Discord, link to store.
- **Paid events** -- workshops, masterclasses, or exclusive gameplay sessions.
- **Affiliate partnerships** -- partner with game-adjacent brands (peripherals, hosting, other indie games).
- **Ko-fi / Buy Me a Coffee** -- one-time tips, lower commitment than Patreon subscriptions.

### Sustainability Without Monetization

Not every server needs to generate revenue. For game studios, the Discord server is a marketing and support channel. Its ROI is measured in:
- **Reduced support costs** -- community members answer each other's questions.
- **Free QA** -- bug reports and feedback from engaged players.
- **Marketing amplification** -- members share content and invite friends.
- **Retention** -- players with social ties to a community play longer and spend more.
- **Earned media** -- press and influencers discover your game through community buzz.

**Source:** [Patreon x Discord](https://discord.com/safety/patreon-x-discord), [PC Gamer - Discord Subscriptions](https://www.pcgamer.com/discord-server-admins-can-now-make-money-by-offering-patreon-like-subscription-tiers/), [Meegle - Game Monetization for Discord](https://www.meegle.com/en_us/topics/game-monetization/game-monetization-for-discord)

---

## 14. Sources

### Official Discord Resources
- [Discord - Game Servers](https://support.discord.com/hc/en-us/articles/35370817986839-Game-Servers)
- [Discord Blog - Indie Game Community](https://discord.com/blog/how-to-build-an-active-and-engaged-indie-game-community-with-discord)
- [Discord - Roles and Permissions](https://support.discord.com/hc/en-us/articles/214836687-Discord-Roles-and-Permissions)
- [Discord - Permission Hierarchy](https://support.discord.com/hc/en-us/articles/206141927-How-is-the-permission-hierarchy-structured)
- [Discord - Community Engagement](https://discord.com/community/community-engagement)
- [Discord - Insights for Growth](https://discord.com/community/using-insights-to-improve-community-growth-engagement)
- [Discord - AutoMod FAQ](https://support.discord.com/hc/en-us/articles/4421269296535-AutoMod-FAQ)
- [Discord Safety - Auto Moderation](https://discord.com/safety/auto-moderation-in-discord)
- [Discord - Automating Moderation](https://discord.com/community/automating-moderation-community-support)
- [Discord - Community Onboarding FAQ](https://support.discord.com/hc/en-us/articles/11074987197975-Community-Onboarding-FAQ)
- [Discord Blog - Community Onboarding](https://discord.com/blog/community-onboarding-welcome-your-new-members)
- [Discord - Onboarding New Members](https://discord.com/community/onboarding-new-members)
- [Discord - Server Guide FAQ](https://support.discord.com/hc/en-us/articles/13497665141655-Server-Guide-FAQ)
- [Discord - Server Setup Guide](https://support.discord.com/hc/en-us/articles/33023827550359-Discord-Server-Setup-Guide)
- [Patreon x Discord](https://discord.com/safety/patreon-x-discord)
- [Discord Blog - Early Access Playbook](https://discord.com/blog/the-game-developer-playbook-part-two-early-access-and-pre-launch)
- [Discord - Tools for Communities Update](https://discord.com/blog/update-tools-building-sustaining-communities-discord)

### Growth and Strategy Guides
- [Hashmeta - Discord Growth 0-10K](https://hashmeta.com/blog/discord-server-growth-the-complete-guide-to-building-from-zero-to-10000-members/)
- [SweepWidget - First 1000 Members](https://sweepwidget.com/blog/get-more-discord-members)
- [David V. Kimball - Running a 10K Member Server](https://davidvkimball.medium.com/what-ive-learned-from-running-a-10-000-member-discord-server-60c4f613a63d)
- [Dead Chat Reviver - Grow Your Server](https://chat-reviver.com/help-center/resources/grow-your-discord-server-quickly)
- [GameSync Consulting - How to Grow](https://gamesync.consulting/how-to-grow-your-discord-server/)
- [Julian - Growing to 5K Members](https://julian-a-k.medium.com/how-i-grew-a-discord-server-to-5-000-members-and-how-you-can-too-2fe9dc1d1adc)
- [GitHub Gist - Growing a Discord Server](https://gist.github.com/jagrosh/342324d7084c9ebdac2fa3d0cd759d10)
- [Discord Marketing - Engagement Guide 2025](https://discordmarketing.com/how-to-use-discord-insights-to-improve-engagement-and-retention-2025-guide/)
- [Marketing Agent Blog - Discord Strategy 2026](https://marketingagent.blog/2026/01/10/the-complete-discord-marketing-strategy-for-2026-from-gaming-hangout-to-community-first-revenue-engine/)
- [Influencers Time - Discord Community Growth 2025](https://www.influencers-time.com/discord-community-growth-guide-for-2025-success/)
- [Vocal Media - Discord Engagement 2026](https://vocal.media/01/how-to-boost-engagement-on-your-discord-community-in-2026)

### Indie Game & Game Dev Specific
- [Indievelopment - Discord Setup for Indie Games](https://www.indievelopment.uk/post/how-to-set-up-a-discord-server-for-your-indie-game-community)
- [The Game Marketer - Discord Server Guide](https://www.thegamemarketer.com/insight-posts/crafting-an-engaging-discord-server-for-your-indie-game-a-comprehensive-guide)
- [The Game Marketer - Managing Discord as Indie Dev](https://www.thegamemarketer.com/insight-posts/how-to-manage-your-discord-community-as-an-indie-game-dev)
- [Akupara Games - Dissecting Discord (Medium)](https://akuparagames.medium.com/dissecting-discord-how-to-set-up-an-indie-game-discord-server-ce762c7d4dcd)
- [Gamedeveloper.com - Dissecting Discord](https://www.gamedeveloper.com/business/dissecting-discord-how-to-set-up-an-indie-game-discord)
- [Wayline - Community Building for Indie Devs](https://www.wayline.io/blog/community-building-indie-game-devs-discord-alpha-testing)
- [TrapPlan - Promote Discord for Games](https://www.trapplan.com/blog/how-to-promote-discord-effectively-a-step-by-step-guide-for-game-developers)
- [Single Grain - Discord Marketing for Gaming](https://www.singlegrain.com/agency/discord-marketing-agency-for-gaming/)
- [Reverbinc - Community-Driven Development](https://reverbinc.com/importance-community-comms-video-games/)
- [Genext Games - Why Indie Games Are Taking Over 2025](https://genextgames.com/why-indie-games-are-taking-over-the-market-in-2025-the-revolution-nobody-saw-coming/)

### Player Feedback and Beta Testing
- [Lenovo - Early Access Games](https://www.lenovo.com/us/en/glossary/early-access/)
- [Slavna Studio - Player Feedback](https://www.slavnastudio.com/blog/the-significance-of-player-feedback-in-game-development/)
- [MoldStud - Player Feedback Impact](https://moldstud.com/articles/p-the-impact-of-player-feedback-on-game-design-incorporating-community-ideas-and-suggestions)
- [TransPerfect - Community Feedback](https://www.transperfectgames.com/blog/power-players-how-community-feedback-shapes-modern-game-development)
- [Feature Upvote - Player Feedback in Early Access](https://featureupvote.com/blog/player-feedback-early-access/)
- [SDLC Corp - Player Feedback](https://sdlccorp.com/post/why-player-feedback-is-the-key-to-game-development-success/)
- [FirstLook.gg - Finding Playtesters](https://firstlook.gg/blog/how-to-find-more-playtesters/)
- [Games User Research - Discord Playtests](https://gamesuserresearch.com/run-a-playtest-with-your-discord-community/)

### Bot and Tool Resources
- [Carl-bot Dashboard](https://carl.gg/)
- [Carl-bot Guide](https://discord-media.com/en/news/carl-bot2025.html)
- [MEE6](https://mee6.xyz/en/)
- [MEE6 Guide](https://skywork.ai/skypage/en/mee6-discord-bot-guide/2032311667961307136)
- [CommunityOne - Best Discord Bots 2026](https://blog.communityone.io/best-discord-bots/)
- [CommunityOne - Best Moderation Bots 2026](https://blog.communityone.io/best-discord-moderation-bots-2025/)
- [SkyWork - Discord Moderation Bots 2026](https://skywork.ai/skypage/en/discord-moderation-bots/2032406157357056000)
- [ExpressTech - Discord Bots for Moderation](https://www.expresstechsoftwares.com/the-ultimate-guide-to-discord-bots-for-moderation-transform-your-community-management/)
- [Feature Upvote - Best Feedback Discord Bots](https://featureupvote.com/blog/best-feedback-discord-bots/)
- [BetaHub - Discord Bot](https://betahub.io/features/discord_bot/)
- [Featurebase - Discord Integration](https://www.featurebase.app/integrations/discord)

### Moderation and Safety
- [Paxmod - Discord Moderation Best Practices](https://www.paxmod.com/blog/discord-server-moderation-best-practices)
- [Blabla - Discord Moderation Guide](https://blabla.ai/blog/moderation-discord)
- [Keywords Studios - Moderation and Engagement](https://www.keywordsstudios.com/en/about-us/news-events/news/how-moderation-improves-community-engagement-in-discord/)
- [Mava - Discord Permissions Explained](https://www.mava.app/blog/discord-permissions-by-categories-channels-and-roles-explained)
- [Monni - Discord Hierarchy Explained](https://docs.monni.fyi/blog/discord-hierarchy)
- [Whop - Discord Role Hierarchy](https://whop.com/blog/discord-role-hierarchy/)

### Monetization
- [PC Gamer - Discord Subscriptions](https://www.pcgamer.com/discord-server-admins-can-now-make-money-by-offering-patreon-like-subscription-tiers/)
- [Patreon - Discord Integration](https://www.patreon.com/apps/discord)
- [Patreon Help - Setting Up Discord](https://blog.patreon.com/patreon-and-discord-integration)
- [Meegle - Game Monetization for Discord](https://www.meegle.com/en_us/topics/game-monetization/game-monetization-for-discord)
- [Meegle - Monetization for Discord Communities](https://www.meegle.com/en_us/topics/monetization-models/monetization-for-discord-communities)
- [PC Games N - Discord Subscription Features](https://www.pcgamesn.com/discord/server-subscription-features)

### Gamification and Events
- [Reward the World - Gamification on Discord](https://rewardtheworld.net/gamification-on-discord-engaging-community-members/)
- [Atomcal - Discord Event Ideas](https://atomcal.com/10-discord-event-ideas-simple-fun/)
- [CommunityOne - Discord Event Ideas 2026](https://blog.communityone.io/guide-discord-event-ideas/)
- [Discord Marketing - Engaging Events](https://discordmarketing.com/creating-engaging-discord-events-tips-and-ideas/)
- [TechCult - Fun Event Ideas for Discord](https://techcult.com/fun-event-ideas-for-discord/)
- [Remo - Discord Event Ideas](https://remo.co/blog/discord-event-ideas)
- [HubPages - Discord Events](https://discover.hubpages.com/technology/Discord-Events-Ideas)
- [Would You Bot - Discord Event Ideas](https://wouldyoubot.gg/blog/10-simple-fun-discord-event-ideas)
- [CrowdLift - Discord Server Event Ideas](https://crowdlift.ing/crowdfunding-latest/discord-server-event-ideas-10-ways-to-grow-your-community/)
- [Crowdcreate - Build an Engaged Discord Community](https://crowdcreate.us/build-an-engaged-discord-community/)

### Templates and Tools
- [Discord Templates](https://discordtemplates.me/)
- [Discord Templates - Gaming](https://discordtemplates.me/tags/gaming)
- [Xenon Bot - Templates](https://xenon.bot/templates)
- [Discords.com - Gaming Templates](https://discords.com/templates/search/gaming)
- [Discord Support - Server Templates](https://support.discord.com/hc/en-us/articles/360041033511-Server-Templates)
- [EJAW - How to Add a Bot to Discord 2025](https://ejaw.net/how-to-add-a-bot-to-discord/)
- [Emoji.gg - Discord Onboarding Setup](https://emoji.gg/blog/how-to-set-up-discord-onboarding)
- [Mava - Discord Onboarding](https://www.mava.app/blog/discord-onboarding-how-to-welcome-new-members)
