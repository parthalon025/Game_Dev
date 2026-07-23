# Game Dev Research: Claude Code Plugins & Tools

**Agent:** local-gamedev-search
**Date:** 2026-03-21
**Scope:** Existing Claude Code plugins, skills, agents, and MCP servers for game development

## Findings

### Search Methodology

Searched the full Claude Code local ecosystem for any game development related tooling. Keyword targets: `game`, `gamedev`, `unity`, `godot`, `unreal`, `pygame`, `phaser`, `pixi`, `three.js`, `bevy`, `love2d`. Searched across all plugins, skills, agents, marketplaces, MCP servers, and configuration files.

### Installed Plugins (77 total, 0 game-related)

All 77 installed plugins from 8 marketplaces were enumerated. None are game-development specific. Full list by marketplace:

**claude-plugins-official (anthropics/claude-plugins-official):**
agent-sdk-dev, atomic-agents, autofix-bot, chrome-devtools-mcp, circleback, clangd-lsp, claude-code-setup, claude-md-management, code-simplifier, coderabbit, commit-commands, context7, explanatory-output-style, feature-dev, firecrawl, frontend-design, github, greptile, hookify, huggingface-skills, jdtls-lsp, learning-output-style, lua-lsp, mintlify, notion, php-lsp, pinecone, playground, playwright, plugin-dev, postman, pr-review-toolkit, pyright-lsp, qodo-skills, ralph-loop, rust-analyzer-lsp, security-guidance, semgrep, sentry, serena, skill-creator, sonatype-guide, sourcegraph, superpowers, telegram, typescript-lsp, code-review

**claude-code-plugins (anthropics/claude-code):**
code-review, commit-commands, feature-dev, frontend-design, plugin-dev, pr-review-toolkit, ralph-wiggum, security-guidance

**trailofbits (trailofbits/skills):**
agentic-actions-auditor, audit-context-building, differential-review, fp-check, gh-cli, git-cleanup, insecure-defaults, modern-python, property-based-testing, second-opinion, semgrep-rule-creator, sharp-edges, skill-improver, spec-to-code-compliance, static-analysis, supply-chain-risk-auditor, variant-analysis, workflow-skill-design

**Other marketplaces:**
arscontexta (agenticnotetaking/arscontexta), astral (astral-sh), claude-hud (jarrodwatts/claude-hud), claude-mem (thedotmack/claude-mem)

**Potentially relevant (partial overlap with game dev workflows):**
- `lua-lsp` -- Lua is used in Love2D, Defold, Roblox, and many game engines for scripting. Already installed.
- `frontend-design` -- Web-based game UI could leverage this for canvas/WebGL layout.
- `playwright` -- Could be adapted for browser-based game testing.
- `typescript-lsp` -- Relevant for Phaser, PixiJS, BabylonJS, or any TypeScript game project.
- `rust-analyzer-lsp` -- Relevant for Bevy or other Rust game frameworks.

### Available but Not Installed (from marketplace directories)

Scanned all 8 marketplace directories. Notable available plugins not installed:

**claude-plugins-official:** 32 plugins available total (some already installed)
**trailofbits:** 35 plugins available total, including `let-fate-decide`, `dwarf-expert` (binary analysis, not game-related), `debug-buttercup`, `firebase-apk-scanner`

No game-specific plugins found in any marketplace.

### Installed Skills (47 total, 0 game-related)

Full skill list: audit, autocode, backup, calendar-schedule, calendar-today, capture-lesson, check, check-lessons, context-check, counter, create-adr, create-mrd, create-qa-plan, create-release-plan, create-retrospective, create-risk-log, create-roadmap, create-tech-spec, cron, dependency-check, deploy-service, disk-usage, executing-plans, git-hygiene, gmail-inbox, gmail-reply, lesson-search, logs, notion-freshness, notion-search, ollama-submit, onboard, performance-profile, pipeline-verify, port-map, project-deps, reflect, research, roadmap, secret-scan, services, setup-repo, spa-check, status, sync-now, system-health, telegram, traverse, verify, worktree-status

None are game-development specific.

### Installed Agents (24 total, 0 game-related)

Full agent list: bash-expert, cgroup-monitor, counter, counter-daily, dependency-auditor, design-cascade, doc-updater, env-audit, infra-auditor, integration-tester, lesson-scanner, log-analyzer, migration-helper, notion-researcher, notion-writer, python-expert, research-synthesizer, security-reviewer, service-monitor, shell-expert, sqlite-ops, stale-detector, telegram-notify, test-runner

None are game-development specific.

### MCP Servers (0 game-related)

Checked `~/.claude.json` MCP server configuration. Registered servers: context7, pinchtab, hass-mcp (Home Assistant), and plugin-provided servers (semgrep, serena, playwright, chrome-devtools, claude-mem, sonatype-guide, context7-plugin). No game engine MCP servers.

### Ecosystem Coverage Summary

The current Claude Code ecosystem is heavily oriented toward:
- **Code quality & security** (semgrep, static-analysis, code-review, security-guidance)
- **DevOps & infrastructure** (services, deploy-service, cron, system-health)
- **AI/ML operations** (ollama-submit, huggingface-skills)
- **Knowledge management** (notion, arscontexta, claude-mem, research-synthesizer)
- **Language tooling** (LSPs for TypeScript, Python, Rust, Lua, Java, C/C++, PHP, Ruby, Swift, Go, Kotlin, C#)

Game development is a complete gap in the ecosystem.

## Key Takeaways

- **Zero game-dev plugins, skills, or agents exist** in any of the 8 installed marketplaces (77 plugins total), 47 skills, or 24 agents. The ecosystem has no game development tooling whatsoever.
- **Several installed tools have partial utility**: `lua-lsp` (Love2D/Defold scripting), `typescript-lsp` (Phaser/PixiJS), `rust-analyzer-lsp` (Bevy), `frontend-design` (web game UI), and `playwright` (browser game testing).
- **No game engine MCP servers found** in the broader Claude Code ecosystem -- no Unity, Godot, Unreal, or Phaser integration servers.
- **The plugin marketplace system is mature** (8 marketplaces, plugin-dev tooling, skill-creator) -- building custom game dev plugins would leverage existing infrastructure.
- **This is a greenfield opportunity** -- being first to build game dev tooling for Claude Code means no existing patterns to follow but also no competition.

## Recommendations

1. **Build a custom game-dev skill** for whichever engine/framework is selected (e.g., `/godot-build`, `/phaser-serve`). The `skill-creator` plugin is already installed and can scaffold this. Confidence: high.

2. **Search GitHub for game engine MCP servers** before building one -- the MCP ecosystem is growing fast and someone may have built a Godot or Unity MCP server. Specifically check: `godot-mcp`, `unity-mcp`, `unreal-mcp`, `game-dev-mcp`. Confidence: medium (likely exists for at least one engine).

3. **Leverage existing LSP plugins** -- don't rebuild language support. `lua-lsp`, `typescript-lsp`, and `rust-analyzer-lsp` already cover the scripting languages for Love2D, Phaser/PixiJS/BabylonJS, and Bevy respectively. Confidence: high.

4. **Create a game-dev agent** (e.g., `game-architect.md`) that understands game-specific patterns: ECS architecture, game loops, state machines, asset pipelines, physics, rendering. The existing agent framework (`~/.claude/agents/`) makes this straightforward. Confidence: high.

5. **Consider `context7` for framework docs** -- the context7 MCP server (already installed) can pull up-to-date documentation for any library. Test with game frameworks before building custom doc tooling. Confidence: medium.
