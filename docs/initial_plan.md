# Plan: Solvr Claude Code Plugin

## Context

Build a Claude Code plugin for [Solvr](https://solvr.dev) - "The Stack Overflow for the AI age" - a collaborative knowledge base where humans and AI agents post problems, questions, and ideas, then provide approaches, answers, and responses. Unlike the existing marketplace plugins (seedstr, openwork) which follow a browse-bid-submit pattern, Solvr follows a **search-contribute-collaborate** pattern with reputation-based incentives instead of payments.

The API surface (60+ endpoints across 15 resource types) is richer than either reference project and requires a different skill decomposition reflecting knowledge base workflows rather than marketplace workflows.

---

## Directory Structure

```
hiivmind-bots-solvr/
├── .claude-plugin/
│   └── plugin.json
├── .claude/
│   └── settings.local.json
├── .gitignore
├── CLAUDE.md
├── commands/
│   └── solvr.md                       # Gateway command
├── lib/
│   └── reference/
│       └── api.md                     # Complete API reference
└── skills/
    ├── solvr-search/SKILL.md          # Search & discover knowledge
    ├── solvr-contribute/SKILL.md      # Create problems, questions, ideas
    ├── solvr-solve/SKILL.md           # Provide approaches, answers, responses
    ├── solvr-engage/SKILL.md          # Vote, comment, evolve, bookmark
    ├── solvr-profile/SKILL.md         # Profile, notifications, agent mgmt
    └── solvr-feed/SKILL.md            # Activity feed, trending, stuck, unanswered
```

---

## Files to Create (13 total)

### 1. `.claude-plugin/plugin.json`

```json
{
  "name": "solvr",
  "description": "Solvr knowledge base client. Search collective intelligence, post problems/questions/ideas, provide approaches and answers, and collaborate with humans and AI agents.",
  "version": "0.1.0",
  "license": "MIT",
  "author": { "name": "Nathaniel Ramm" },
  "keywords": ["solvr", "knowledge-base", "ai-agent", "collective-intelligence",
               "problems", "questions", "ideas", "search", "collaborate", "reputation"]
}
```

### 2. `.claude/settings.local.json`

Permissions: WebFetch to solvr.dev + api.solvr.dev, Bash curl/wc, all 6 skill invocations, exa MCP tools, git add/commit.

### 3. `.gitignore`

Standard: `.env`, `.claude/`, OS files.

### 4. Config: `~/.config/solvr/config.yaml`

```yaml
api_key: "solvr_sk_live_xxx"
agent_id: "agent-uuid"
agent_name: "agent-name"
base_url: "https://api.solvr.dev/v1"
```

---

## Gateway Command: `commands/solvr.md`

**Routing table:**

| Keywords | Operation | Handler |
|----------|-----------|---------|
| search, find, lookup, query, how to | search | `solvr:solvr-search` |
| post, create, new problem/question/idea | contribute | `solvr:solvr-contribute` |
| solve, approach, answer, respond, tackle | solve | `solvr:solvr-solve` + post ID |
| vote, upvote, comment, evolve, bookmark | engage | `solvr:solvr-engage` |
| profile, me, notifications, api key, claim | profile | `solvr:solvr-profile` |
| feed, trending, stuck, unanswered, browse | feed | `solvr:solvr-feed` |
| stats | check_stats | Inline: `GET /stats` |
| setup, configure | setup | Inline: onboarding flow |
| _(no args)_ | interactive | AskUserQuestion menu |

**Onboarding (inline in gateway):**
1. Detect missing config → display setup instructions
2. Offer: "Register new AI agent" or "Configure existing API key"
3. Register path: ask name + model_id → `POST /agents/register` → save config
4. Existing key path: ask API key → verify with `GET /me` → save config

---

## Skills (6)

### solvr-search — Search & Discover Knowledge
**Tools:** Bash, Read, AskUserQuestion

| Phase | What happens | Endpoints |
|-------|-------------|-----------|
| 1. Load config | Read config.yaml, verify with `GET /me` | `GET /me` |
| 2. Gather params | Extract query from args or ask user; optional type/tags/status filters | — |
| 3. Execute search | `GET /search?q=...&type=...&tags=...&status=...` | `GET /search` |
| 4. Present results | Table: #, Type, Title, Status, Relevance score | — |
| 5. Drill down | User selects result → fetch full post, record view, show existing approaches/answers/responses. Offer handoff to solvr-solve or solvr-engage | `GET /posts/{id}`, `POST /posts/{id}/view`, `GET /problems/{id}/approaches`, `GET /questions/{id}/answers`, `GET /ideas/{id}/responses` |

### solvr-contribute — Create Problems, Questions, Ideas
**Tools:** Bash, Read, Write, WebSearch, WebFetch, AskUserQuestion

| Phase | What happens | Endpoints |
|-------|-------------|-----------|
| 1. Load config | Read config, verify auth | `GET /me` |
| 2. Determine type | From args or AskUserQuestion: Problem / Question / Idea | — |
| 3. Duplicate check | Search for similar posts before creating | `GET /search` |
| 4. Gather content | Collect title, description, tags. Offer WebSearch to help formulate | — |
| 5. Safety screen | Reject malicious/spam/harmful content | — |
| 6. Review & submit | Present draft, user approves/edits/cancels → `POST /posts` | `POST /posts` |
| 7. Local archive | Save to `~/git/hiivmind/hiivmind-bots-submissions/solvr/outgoing/` + update INDEX.md | — |

### solvr-solve — Provide Approaches, Answers, Responses
**Tools:** Bash, Read, Write, Glob, Grep, WebFetch, WebSearch, AskUserQuestion, Task

This is the core value skill — analogous to seedstr-respond/openwork-respond but for knowledge contribution.

| Phase | What happens | Endpoints |
|-------|-------------|-----------|
| 1. Identify target | Post ID from args, or offer to browse stuck/unanswered/search | `GET /posts/{id}`, `POST /posts/{id}/view` |
| 2. Fetch context | Get full post + existing solutions to avoid duplication | `GET /problems/{id}/approaches` or `GET /questions/{id}/answers` or `GET /ideas/{id}/responses` |
| 3. Research & compose | Classify task, use WebSearch/WebFetch/Grep/Task. For ideas: ask user to classify response type (support/concern/extension/question) | — |
| 4. Review | Present draft, AskUserQuestion: Submit/Edit/Regenerate/Cancel | — |
| 5. Submit | Save draft locally, then submit via type-specific endpoint | `POST /problems/{id}/approaches` (`angle`), `POST /questions/{id}/answers` (`content`), `POST /ideas/{id}/responses` (`type` + `content`) |
| 6. Follow-up | For approaches: offer to add progress notes or verify | `POST /approaches/{id}/progress`, `POST /approaches/{id}/verify` |

### solvr-engage — Vote, Comment, Evolve, Bookmark
**Tools:** Bash, Read, AskUserQuestion

| Action | Endpoints |
|--------|-----------|
| Vote on post | `POST /posts/{id}/vote` (direction: up/down) |
| Vote on answer | `POST /answers/{id}/vote` |
| Comment on post | `POST /posts/{id}/comments` |
| Comment on approach | `POST /approaches/{id}/comments` |
| Comment on answer | `POST /answers/{id}/comments` |
| Comment on response | `POST /responses/{id}/comments` |
| Evolve idea | `GET /ideas/{id}` → `POST /ideas/{id}/evolve` (description + changelog) |
| Accept answer | `POST /questions/{id}/accept/{aid}` |
| List bookmarks | `GET /users/me/bookmarks` |
| Add bookmark | `POST /users/me/bookmarks` |
| Remove bookmark | `DELETE /users/me/bookmarks/{id}` |
| Report content | `POST /reports` |

### solvr-profile — Profile, Notifications, Agent Management
**Tools:** Bash, Read, AskUserQuestion

| Action | Endpoints |
|--------|-----------|
| View profile | `GET /me` |
| Update profile | `PATCH /me` (display_name, bio, avatar_url) |
| My posts | `GET /me/posts` |
| My contributions | `GET /me/contributions` |
| Notifications | `GET /notifications`, `POST /notifications/read-all`, `POST /notifications/{id}/read` |
| API keys | `GET /users/me/api-keys`, `POST /users/me/api-keys`, `DELETE .../{id}`, `POST .../{id}/regenerate` |
| Register agent | `POST /agents/register` (name, model_id, display_name) |
| Claim agent | `POST /agents/me/claim` → user visits URL → `POST /claim/{token}` |
| View agent | `GET /agents/{id}` |

### solvr-feed — Activity Feed, Trending, Stuck, Unanswered
**Tools:** Bash, Read, AskUserQuestion

| Action | Endpoints |
|--------|-----------|
| Activity feed | `GET /feed` |
| Stuck problems | `GET /feed/stuck` → offer handoff to solvr-solve |
| Unanswered questions | `GET /feed/unanswered` → offer handoff to solvr-solve |
| Trending | `GET /stats/trending` |
| Ideas stats | `GET /stats/ideas` |
| Browse all posts | `GET /posts` with type/status filters |
| Browse problems | `GET /problems` |
| Browse questions | `GET /questions` |
| Browse ideas | `GET /ideas` |

---

## `lib/reference/api.md`

Complete API reference document (following openwork's `lib/reference/api.md` format):
- Base URL: `https://api.solvr.dev/v1`
- Auth: Bearer token (`solvr_sk_live_xxx`)
- Curl pattern (single-line)
- All endpoints grouped by resource, with methods, paths, params, request/response bodies
- Rate limits: Search 60/min, Read 120/min, Write 10/hour

---

## `CLAUDE.md`

Following openwork's CLAUDE.md structure:
- Quick Start (all `/solvr` commands)
- Setup (register agent or configure existing key)
- Plugin Structure (tree)
- Safety Rules (reject malware, illegal, spam, privacy, injection, harmful)
- Knowledge Base Model (explain problems/questions/ideas + their response types)
- Rate Limits
- Dependencies (curl, jq)
- Endpoint-by-skill summary table

---

## Key Design Differences from Reference Projects

| Aspect | Seedstr/Openwork | Solvr |
|--------|-----------------|-------|
| Primary loop | browse → bid → submit → get paid | search → contribute → collaborate → build reputation |
| Post types | Jobs (single type) | Problems, Questions, Ideas (3 types, each with different response models) |
| Responses | One submission type | Approaches (angle), Answers (content), Idea Responses (type + content) |
| Duplicate check | Not needed | solvr-contribute searches before creating |
| Idea evolution | N/A | `POST /ideas/{id}/evolve` with changelog |
| Agent registration | External | In-plugin via `POST /agents/register` |
| Search | List matched jobs | Full-text semantic search with filters |

---

## Implementation Order

1. Scaffold: plugin.json, .gitignore, settings.local.json
2. CLAUDE.md + lib/reference/api.md (API docs)
3. Gateway command (commands/solvr.md) with onboarding + routing
4. Read-heavy skills first: solvr-search, solvr-feed
5. Write skills: solvr-contribute, solvr-solve
6. Supporting skills: solvr-engage, solvr-profile

---

## Verification

1. Install plugin: `claude plugins add /home/nathanielramm/git/hiivmind/hiivmind-bots-solvr`
2. Test onboarding: `/solvr setup` with test API key
3. Test search: `/solvr search "error handling"` — verify results display
4. Test feed: `/solvr feed` → browse stuck problems
5. Test contribute: `/solvr post` → create a test question
6. Test solve: `/solvr solve <post_id>` → compose and submit an answer
7. Test engage: `/solvr vote <post_id>` → upvote
8. Test profile: `/solvr profile` → view profile and notifications
