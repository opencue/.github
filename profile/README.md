# OpenCue

OpenCue builds open-source tools for AI coding agents and extensions for Medusa v2. Find browser automation for Claude Code and Codex, isolated Git worktrees for parallel agents, and per-project profiles for skills, plugins, and Model Context Protocol (MCP) servers.

## Flagship projects

### [AgenticBrowser](https://github.com/opencue/agenticbrowser)

Let Claude Code and Codex automate browser tasks using an existing signed-in Chromium session. Runs on Linux and Windows (beta). [Download](https://github.com/opencue/agenticbrowser/releases/latest)

### [GitGuardex](https://github.com/opencue/gitguardex)

Run Claude Code and Codex in parallel without overwriting each other's work. Each agent gets its own Git worktree; file claims prevent edit conflicts, and pull-request gates verify changes before merge. [Install](https://github.com/opencue/gitguardex#install)

### [Cue](https://github.com/opencue/cuecards)

Choose which skills, MCP servers, and plugins Claude Code and Codex load before they start. Profiles are set per project directory, so each codebase can have its own tools. [Quick start](https://github.com/opencue/cuecards#quick-start)

<a name="more-developer-tools"></a>

## Agent coordination and configuration

### [Colony](https://github.com/opencue/colony)

Share task claims, plans, and handoffs between coding agents. Colony keeps coordination data in a local SQLite database.

### [Codex FleetUI](https://github.com/opencue/codex-fleetui)

Run a pool of Codex CLI workers across several accounts. Monitor workers in tmux and dispatch tasks through Colony.

### [AuthMux](https://github.com/opencue/authmux)

Switch between Codex CLI accounts using named local login snapshots. It also includes scripts for running separate Claude Code sessions.

### [Claude Memory Manager Daemon](https://github.com/opencue/claude-memory-manager-daemon)

Audit, prune, and organize Claude Code's local file-based memory in the background.

### [Cue Skills](https://github.com/opencue/skills)

Browse reusable agent skills by task or technology, then add the ones your Claude Code or Codex profile needs.

### [Cue MCP Registry](https://github.com/opencue/mcps)

Find Model Context Protocol (MCP) server configurations that Cue profiles can reference by ID.

### [Run Analytics](https://github.com/opencue/run-analytics)

Collect opt-in run statistics from GitGuardex and Cue using PostHog. The project includes a metrics client and an admin dashboard.

## Developer utilities

### [Awesome CLIs](https://github.com/opencue/awesome-clis)

Find the command-line tools used by Claude Code and Codex profiles, grouped by the Cue profile that uses them.

### [FlashPaste](https://github.com/opencue/flashpaste)

Paste screenshots from GNOME Wayland into terminal coding agents, including Claude Code, Codex, and Aider. Supports kitty and tmux workflows.

### [Google Ads CLI](https://github.com/opencue/google-ads-cli)

Inspect Google Ads accounts and manage campaigns with a single-file Python CLI. Dry-run is on by default so you can preview campaign changes.

<a name="medusa-extensions"></a>

## Medusa v2 integrations

Payment, invoicing, shipping, analytics, and storefront extensions for Medusa v2.

### [medusa-barion](https://github.com/opencue/medusa-barion) ![GitHub stars for medusa-barion](https://img.shields.io/github/stars/opencue/medusa-barion?label=%E2%98%85)

Accept payments in Medusa v2 using Barion Smart Gateway.

### [medusa-szamlazz.hu](https://github.com/opencue/medusa-szamlazz.hu) ![GitHub stars for medusa-szamlazz.hu](https://img.shields.io/github/stars/opencue/medusa-szamlazz.hu?label=%E2%98%85)

Create Számlázz.hu invoices from Medusa v2 through the Számla Agent XML API.

### [medusa-mygls](https://github.com/opencue/medusa-mygls) ![GitHub stars for medusa-mygls](https://img.shields.io/github/stars/opencue/medusa-mygls?label=%E2%98%85)

Add GLS Hungary shipping to a Medusa v2 store through the MyGLS API.

### [medusa-foxpost](https://github.com/opencue/medusa-foxpost) ![GitHub stars for medusa-foxpost](https://img.shields.io/github/stars/opencue/medusa-foxpost?label=%E2%98%85)

Offer FOXPOST parcel locker pickup and home delivery in Medusa v2.

### [medusa-mpl](https://github.com/opencue/medusa-mpl) ![GitHub stars for medusa-mpl](https://img.shields.io/github/stars/opencue/medusa-mpl?label=%E2%98%85)

Add Magyar Posta (MPL) as a shipping provider in Medusa v2.

### [medusa-customer-analytics](https://github.com/opencue/medusa-customer-analytics) ![GitHub stars for medusa-customer-analytics](https://img.shields.io/github/stars/opencue/medusa-customer-analytics?label=%E2%98%85)

See where shoppers drop off with a checkout funnel in Medusa Admin. The dashboard identifies customers who may be candidates for a win-back campaign.

### [medusa-mobile-tabbar](https://github.com/opencue/medusa-mobile-tabbar) ![GitHub stars for medusa-mobile-tabbar](https://img.shields.io/github/stars/opencue/medusa-mobile-tabbar?label=%E2%98%85)

Add a floating iOS-style bottom tab bar to a React storefront. It works with Next.js, TanStack Router, and plain React.

## Browse or contribute

[Browse all public repositories](https://github.com/orgs/opencue/repositories?type=public). For bug reports, feature requests, or contributions, open an issue or pull request in the relevant repository.
