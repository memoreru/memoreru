<p align="center">
  <a href="https://memoreru.com">
    <img src=".github/assets/logo.svg" width="80" alt="Memoreru" />
  </a>
</p>

<h1 align="center">Memoreru</h1>

<p align="center">
  Find, Connect, Grow
</p>

<p align="center">
  <a href="https://memoreru.com"><img src="https://img.shields.io/website?url=https%3A%2F%2Fmemoreru.com&label=memoreru.com" alt="Website" /></a>
  <a href="https://www.npmjs.com/package/@memoreru-sdk/cli"><img src="https://img.shields.io/npm/v/@memoreru-sdk/cli?label=CLI" alt="CLI" /></a>
  <a href="https://memoreru.com/api/docs"><img src="https://img.shields.io/badge/API-docs-blue" alt="API Docs" /></a>
  <a href="https://x.com/memoreru_app"><img src="https://img.shields.io/badge/Follow-%40memoreru__app-black?logo=x&logoColor=white" alt="X" /></a>
  <a href="https://youtube.com/@memoreru"><img src="https://img.shields.io/badge/YouTube-%40memoreru-red?logo=youtube&logoColor=white" alt="YouTube" /></a>
  <a href="https://discord.gg/zWDdMXtMzF"><img src="https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white" alt="Discord" /></a>
</p>

<p align="center">
  Blog posts, data management, and visualization — Everyone's knowledge, unified with no code.
</p>

<p align="center">
  <a href="https://memoreru.com">Website</a> · <a href="https://memoreru.com/guide">Guide</a> · <a href="https://memoreru.com/api/docs">API Docs</a> · <a href="https://github.com/memoreru/memoreru-cli">CLI</a> · <a href="https://github.com/memoreru/memoreru/issues">Issues</a>
</p>

<p align="center">
  <a href="README.ja.md">日本語</a>
</p>

<p align="center"><a href="https://memoreru.com"><img src=".github/assets/hero-en.png" alt="Memoreru" /></a></p>

## 🎨 About

Memoreru is a content knowledge base where you write articles, manage structured data, and visualize it — all in one platform.

## 💡 Why Memoreru?

**🪄 Build databases with no code** — Create not just pages and slides, but tables too. Drag and drop from 30+ column types to build flexible databases.

**⚡ Input to visualization, all connected** — Use your tables as a data source to visualize with views and graphs, and combine in a dashboard. No need to switch between tools.

**🌱 Grows with every use** — A stock-type platform where content accumulates and improves over time, instead of flowing away in a timeline.

## 🚀 Getting Started

1. Visit [memoreru.com](https://memoreru.com) and create an account (free plan is free forever, no credit card required)
2. Start creating — pages, tables, slides, or anything else
3. For API/CLI access, generate a key at **Settings > Security > API Keys** (14-day free trial available)

## ✨ Features

#### Content Types

| Type | Description |
|---|---|
| **Page** | Write articles in Markdown with images and live preview |
| **Table** | Build structured databases with 30+ column types (string, number, date, etc.) |
| **Slide** | Create presentations from Markdown with built-in presentation mode |
| **View** | Filter and aggregate table data for focused display |
| **Graph** | Visualize table data as bar, line, pie, scatter charts, and more |
| **Dashboard** | Combine multiple content types in a grid layout |

#### Content Creation
- [x] Create articles, structured data, and visuals — all in one place.
- [x] Set thumbnails, emoji, references, language, and more.
- [x] Create views, graphs, and dashboards from a table. Update the source data and everything reflects the change automatically.
- [x] Import data into tables from CSV. Export to CSV, JSON, or Excel.

#### Publishing & Social
- [x] Set each content to public, team, or private.
- [x] Bookmarks, reposts, likes, comments, follows, profiles, and notifications.
- [x] Manage drafts and scheduled posts from My Page.

#### Search & Discovery
- [x] Organize content in folder hierarchies. Drag and drop to move.
- [x] Categories, labels, and tags give you multiple paths to the same content.
- [x] Set metadata (when, where, who) and browse by tag, date, location, or person.

#### AI Collaboration
- [x] AI assistants help you write content, design tables, create slides, and more.
- [x] Hybrid search combines keyword, semantic, and AI. Cross-content AI search included.
- [x] AI chat understands the application — ask questions and get support.

#### Integration
- [x] [REST API](https://memoreru.com/api/docs) for full CRUD on all content types, with batch and upsert operations.
- [x] [CLI](https://github.com/memoreru/memoreru-cli) syncs local Markdown and CSV files both ways. Manage versions like Git and publish with push.
- [x] MCP server lets AI agents like Claude Code read and write your data directly.

#### Administration
- [x] Multi-tenant workspaces — isolated environments for each organization.
- [x] Tenants, depts, and teams to manage members and permissions.
- [x] White labeling — customize system name, logo, and categories.

#### Platform
- [x] OAuth login with Google, GitHub, and X. Two-factor authentication (TOTP) and magic links supported.
- [x] English and Japanese. Dark mode included.
- [x] Mobile-friendly (PWA) with haptic feedback.

#### Security
- [x] Data isolated per tenant at the database level (Row Level Security).
- [x] Fine-grained permissions per content and table — control read, edit, row operations, and more.
- [x] All communication encrypted with HTTPS/TLS. HSTS enforced.
- [x] Cloudflare Turnstile (CAPTCHA), account lockout, and rate limiting to prevent unauthorized access.
- [x] API keys stored as SHA-256 hashes with scoped permissions and expiration.

## 🎯 Use Cases

| | |
|---|---|
| **Personal** | Journals, reading logs, study notes — freely organize and accumulate personal knowledge |
| **Team** | Project management, meeting notes, idea sharing — collaborate with your team |
| **Business** | Customer info, case management, internal wiki — a secure knowledge base for your company |

## 🛠️ Tech Stack

| | |
|---|---|
| **Frontend** | Next.js, React, TypeScript, Tailwind CSS, Radix UI |
| **Backend** | Supabase (PostgreSQL), Drizzle ORM, Hono, Better Auth |
| **Services** | Vercel, Cloudflare R2, Stripe, Resend, OpenAI API |

See [version info](https://memoreru.com/about) for details.

## 💬 Feedback

- [Report a Bug](https://github.com/memoreru/memoreru/issues/new?template=bug.yml)
- [Request a Feature](https://github.com/memoreru/memoreru/issues/new?template=feature.yml)

## 🔗 Links

[Website](https://memoreru.com) · [Guide](https://memoreru.com/guide) · [API Docs](https://memoreru.com/api/docs) · [CLI](https://github.com/memoreru/memoreru-cli) · [Pricing](https://memoreru.com/landing#pricing)

## 🛸 License

© 2026 Memoreru. All rights reserved.
