# Life Tracker

A single-user, capture-first life-tracking web app: tasks, notes, money, books, and habits, all in one dark-themed dashboard, with a lightweight RPG layer that turns "did I actually do the things" into levels, streaks, and achievements.

This is the **frontend** (Next.js). The API and persistence layer lives in a separate repo.

---

## Contents

- [Repositories](#repositories)
- [The Problem It Solves](#the-problem-it-solves)
- [Why I Built It](#why-i-built-it)
- [Design principles](#design-principles)
- [Features](#features)
- [Chrome extension](#chrome-extension)
- [MCP server](#mcp-server)
- [Demos](#demos)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)

---

## Repositories

Life Tracker is split across two repos. This is the frontend; the API lives in the other one.

| Repo | What it is |
|---|---|
| [life-tracker](https://github.com/ChrApostolidis/life-tracker) | This repo. Next.js frontend, every screen and the RPG engine |
| [life-tracker-api](https://github.com/ChrApostolidis/life-tracker-api) | Spring Boot + SQLite, the REST API and all persistence |

---

## The Problem It Solves

Keeping track of your own life is spread across a handful of separate places. A to-do site in one browser tab. A notes tool in another. A spreadsheet or a budgeting site for what you spend. Somewhere online for the books you meant to read. Habits usually get nothing at all, just a vague memory of being better at them last year. Every one of them works fine on its own. Together they don't work at all.

That is the normal outcome, because each of those tools is built on the assumption that it is the only one you use. Each wants its own account and its own login, each has its own idea of what a day looks like, and each has its own place to put a thought. None of them know the others exist, so the only thing holding the pieces together is you remembering where everything went.

- **The thought is gone before the page has loaded.** Writing something down means picking the right tool, finding the tab, signing in again, and filling in a form. Most thoughts do not survive that, so they never get written down.
- **Nothing ever sees the whole day.** Your tasks, your spending and your habits all happened on the same Tuesday, but there is no single screen anywhere that can show you that Tuesday.
- **The history stops being yours.** Years of notes, purchases and finished books sit inside five different companies' accounts, in five different shapes, behind five sets of export buttons. Getting any of it back out is a project of its own.
- **Tracking is work with no payoff.** Logging things is a daily chore and the reward is a dashboard nobody opens voluntarily, so eventually the logging quietly stops.

Life Tracker is the one place instead. It opens in a browser, on a laptop or a phone, and anything you want to record goes in through the same shortcut or the same spoken sentence, in seconds, without choosing where it belongs first. Once it's in, the same day can be read as a timeline, a week, a month or a whole year at a glance, because every screen is a different view of one shared history rather than a different product. Tasks, money, habits, books, films and journal entries all sit together, so the question "what was I actually doing in March" has an answer. And because everything you log feeds a running score, with levels, streaks and milestones to unlock, keeping it up to date becomes something you want to do rather than something you owe.

---

## Why I Built It

I built this for exactly one person: me. That is a deliberate choice and not a limitation I forgot about. Because there is only ever one user, I could make decisions that a real product could not, and I would rather be honest about that than dress it up as a startup.

The idea came from a rule I set for myself. Every time I caught myself about to sign up for yet another site or install yet another tool for some corner of my life, I would build it as a section of this one instead. That is where the money log came from, and the book shelf, the habit checklist, the film and series tracker, and the journal. It grew the way my actual needs did, one refusal to open another account at a time.

It turned out to be a good project for two reasons. First, I use it every day, so I find out within a week when a decision was wrong, which is a much better teacher than a tutorial whose result I would never open again. Second, it is more involved than it looks from the outside: several different kinds of information, four different time scales over the same data, repeating events, a score calculated from your whole history, and every screen needing to work just as well in a phone browser as on a laptop.

These are the things I set out to get better at:

- **Designing the information and the rules behind it myself.** I decided what a task, a habit, a note and a purchase actually are, how one repeating task turns into all the days it shows up on, and what should happen when something is deleted and later wanted back. Nobody handed me those answers.
- **Building and running the whole thing end to end.** The screens, the part that stores everything, and the database underneath are all mine, and so is every decision about how they talk to each other. When something breaks there is nobody else's layer to blame it on.
- **Hosting it myself, on my own hardware.** It runs on a small machine in my apartment rather than a paid service, which meant setting that up, keeping it running, and being able to reach it from my phone without leaving it open to the whole internet.

It went from an empty folder to something I open every morning, and I can explain why every part of it is the way it is.

---

## Design principles

Two ideas shape every screen, and they are why this is one app instead of five:

- **Capture-first**: getting a thought out of your head should take one keystroke (`Cmd/Ctrl+K`) or one sentence spoken into a mic, not a form.
- **Time-aware**: the same underlying data (tasks, money, habits) is just viewed through a different lens at Day / Week / Month / Year zoom, instead of each screen owning its own siloed logic.

The RPG layer (`/stats`, with levels, XP, streaks, attributes, achievements) exists because plain analytics dashboards are boring to open voluntarily. Turning "3-day streak" into something that visibly levels up a character made me actually want to check the app.

---

## Features

- **Today / Week / Month / Year** views over the same task data, each with its own layout (timeline, 7-column grid, month calendar, year-in-pixels heatmap)
- **Quick-capture** (`Cmd/Ctrl+K`) and **voice capture** (Web Speech API, English + Greek): speak or type, confirm the parsed fields, done
- **Recurring tasks** (daily / weekly / monthly), expanded entirely server-side
- **Inbox** for anything captured without a date, with schedule/expand/discard shortcuts
- **Notes**: a standalone note stream, plus per-book "thoughts" entries
- **Money log**: expense/income tracking with a piggy-bank balance, category breakdowns, and a 30-day spend strip (parses Greek decimal input like `3,50`)
- **Book library**: search via Open Library (no API key), a wishlist → owned → reading → finished pipeline with auto-stamped start/finish dates
- **Movie & series tracker**: search via TMDB (key stays server-side, behind Next.js Route Handlers), a watchlist → watched pipeline with genre labels, plus per-episode tracking for series that auto-completes a show on its final episode
- **Habits**: binary daily checklists, checkable from Home, Today, or a dedicated `/habits` page, with a rolling streak strip
- **Gym tracker**: log workouts set by set and get a suggested weight for every exercise, from double-progression rules (add weight once the top of the rep range is reached, hold off on big dumbbell jumps until the reps earn them, deload after three misses). Rep ranges follow a training style you pick once (Strength, Strength + size, Hypertrophy), with isolation work kept in higher reps
- **Projects**: a project manager for side projects, grouped as Ideas, Ongoing and Finished. An idea moves to Ongoing by itself once its first card goes into In progress. Each project has a Kanban board (To do / In progress / Done / Blocked) with drag and drop that works by mouse, touch and keyboard, an Overview of its links, tech stack, tags and progress, and a dated Updates log. Projects are tagged, and each pool can be filtered by tag. Ideas can be talked through by voice (English or Greek) when you capture them and again later in the description
- **Sleep log**: a Home card that asks when you went to bed and woke up, then shows the night's hours and a 7-night strip
- **Day journal**: one free-form entry per day with a 1 to 5 star rating, saved on blur and folded into the reflection streak
- **Journal**: one browsable timeline over both the daily logs and longer tagged entries, with filter chips, search and a month jumper, so nothing written ever gets lost
- **Stats / RPG engine** (`src/lib/game.ts`): a pure, stateless replay of your history into XP, levels, per-domain streaks, a 4-axis attribute radar, and achievements. Nothing is stored server-side for this; it's recomputed from the same rows every other screen already shows
- **Skeleton loading**: every page draws placeholder blocks shaped like the content it's fetching, so nothing jumps when the data lands

---

## Chrome extension

`extension/` holds a small Manifest V3 extension for working with the tracker from anywhere in the browser, without opening the app first. It has two surfaces:

- **Popup** (`Ctrl+Shift+K`): one input for a quick task, saved to the Inbox, Today or Tomorrow, with the same Greek/English dictation as the web app. It stays open after a save, so several things can be captured in a row.
- **Side panel** (`Alt+Shift+T`): a Tasks tab with today's overdue, unscheduled and scheduled tasks, which you can tick off, expand, rename or reschedule in place, and a Journal tab for writing today's entries, with `#hashtags` turned into tags.

Captures made while the server is unreachable are queued and retried every minute, and the toolbar badge counts what's overdue or still open today.

It is loaded unpacked (`chrome://extensions`, Developer mode, Load unpacked, pick the `extension/` folder) rather than installed from the Chrome Web Store. No build step, no dependencies, no bundler.

Two decisions worth knowing:

- **Every network call happens in the service worker**, where a host permission lifts Chrome's own CORS check. The backend still checks the `Origin` header itself, though, so the extension's origin is on the API's allow-list. Its ID is pinned by a public key in the manifest, so that entry keeps matching wherever the folder lives on disk.
- **The backend address is entered on the options page**, stored in the browser, and never committed. Saving it asks Chrome for permission to call that one host, so the extension holds no blanket access to every site you visit.
- **You log in on the options page too.** The password is sent once and only the session token the API answers with is kept, sent as a Bearer header on every call. When the session runs out, a capture keeps its text with a link to log in, and anything already waiting in the offline queue goes out the moment you do.

---

## MCP server

`mcp/` is a small [Model Context Protocol](https://modelcontextprotocol.io) server that lets Claude (Claude Code, Claude Desktop, claude.ai and the phone app) use the tracker through typed tools: "what's on today", "plan tomorrow", "add this to the Life Tracker board" in the middle of a coding session, or a weekly review across tasks, habits, sleep, gym, journal and money.

- **25 tools**: 13 that read (one `get_day` answers "how's today" in a single call) and 12 that write. There are no delete tools. Projects, habits and exercises are named, not addressed by id, and a name that doesn't match exactly one thing comes back as a list of candidates rather than a guess.
- **4 prompts**: `plan-tomorrow`, `weekly-review`, `inbox-triage`, `evening-journal`. Each one proposes changes as a list and waits for a yes before writing anything.
- **One database.** The server is just another API client, like the extension. It always talks to the real backend; a local dev API is an explicit setting, and every answer from one is marked `[dev: …]`.
- **Works while the server is off**: new tasks, journal entries, notes, expenses, board items and project updates wait on disk and go out on the next call once the API is back. Ticks, edits and moves are never queued, since replayed later they could undo a change made in the app meanwhile.

There are [two clips of it working](#claude-through-the-mcp-server) further down.

### What Claude can do with it

| Area | Read | Write |
|---|---|---|
| Today and tasks | `get_day`, `list_tasks`, `list_overdue`, `list_inbox` | `add_task`, `edit_task`, `set_task_done` |
| Projects and boards | `list_projects`, `get_project` | `add_project_item`, `move_project_item`, `add_project_update` |
| Habits | `get_habits` | `check_habit` |
| Journal and notes | `search_journal` | `write_journal_entry`, `write_day_log`, `add_note` |
| Money | `get_money` | `log_money` |
| Sleep | `get_sleep` | `log_sleep` |
| Gym | `list_workouts`, `get_exercise` | none |
| Connection | `status` | none |

Because these sit next to whatever else Claude can do, the useful requests are often the ones that mix them:

- **In the middle of coding**: "add this bug to the Life Tracker board as urgent", without leaving the terminal.
- **Research into a plan**: "look into this, pick an option, and add the work to the board with your reasoning on the card".
- **Planning a day**: "what's overdue, and what should move to tomorrow?", through the `plan-tomorrow` prompt.
- **Looking back**: "how did this week go?", read across tasks, habits, sleep, gym, journal and money through `weekly-review`.

### How a request travels

1. Claude picks a tool from what you asked and calls the MCP server, locally over stdio or through the hosted endpoint below.
2. The server checks the input, turns any names into ids, and calls the same REST API the web app uses.
3. The API writes to the one SQLite database, so the change is there the next time the app or the extension loads it.
4. The answer goes back to Claude as plain text with ids in it, so a follow-up call can address the same row.

### Rules built into the tools

The tools are deliberately stricter than the API, so a misread request can't quietly do damage:

- **Recurring tasks are protected.** `set_task_done` refuses a repeating task unless it's told which day, since otherwise it would act on the whole series. `edit_task` can only rename one, because its schedule belongs to the app.
- **The future stays empty.** Habits, the day log and sleep refuse future dates.
- **Nothing gets overwritten.** `write_day_log` adds to the day's entry by default and keeps its rating, rather than replacing what's there.
- **A queued write says so.** Anything that's waiting for the server starts its answer with `Queued:`, so Claude can't report it as saved.

### Setup

Once:

```bash
cd mcp && npm install && npm run build
npm run login
claude mcp add --scope user life-tracker -- node <repo>/mcp/dist/index.js
```

Claude starts it on its own from then on. `npm run login` asks for the password once and keeps only the session token.

### Hosted, for claude.ai and the phone

claude.ai and the phone app run on Anthropic's servers, so they can't start a program on a PC. The same tools also run as an always-on container on the home server, reached through the Cloudflare tunnel over Streamable HTTP. It's added once as a custom connector, using the server's `/mcp` URL.

- **Its own small OAuth server.** Connectors log in over OAuth 2.1, and with a single user there's no need for an identity provider. Claude registers itself, then opens a password page that looks like the web app's login.
- **The password is never stored.** The page sends it to the API, which answers with a session. The MCP server issues its own short-lived tokens and keeps only their hashes, each mapped to that session.
- **Locked down by default.** Only Anthropic's callback addresses can register, PKCE is required, login codes are single-use and expire in 60 seconds, and refresh tokens rotate on every use. Without a token, `/mcp` answers `401`. If the API ends the session, the connector has to log in again.
- **No offline queue here.** If the home server is down, the hosted server is down with it, and Claude shows an error. The local server above keeps its queue, so both can run side by side against the same database.

---

## Demos

There's no hosted demo. This runs on hardware in my apartment, not the cloud, so instead of a link that might time out on you, here's what it actually does.

The tasks, projects and other entries in these clips are demo data, not my real tracker.

### Quick capture

![Quick capture demo](docs/media/quick-capture.gif)

Adding a task to today's schedule, then ticking it off.

### New project

![New project demo](docs/media/new-project.gif)

Creating a project with a pitch and tags, then filtering the pool by one of them.

### Project board

![Project board demo](docs/media/project-board.gif)

Adding a card and dragging work across the Kanban columns, with the counts following along.

### Watchlist

![Watchlist demo](docs/media/watchlist.gif)

Finding a series through TMDB, adding it, and ticking off episodes.

### Voice capture

![Voice capture demo](docs/media/voice-capture.gif)

Speaking a task instead of typing it: same Quick Capture flow, voice input.

### Claude, through the MCP server

These are real Claude Code sessions making real tool calls, with Claude on the left and the app on the right. Nothing in the replies is scripted. Only the waiting on the model is cut, and the app is refreshed to show each change, since it reads the data when it loads. See [MCP server](#mcp-server) for how it works.

**A quick request.** Claude adds a task at a set time, then reads back what's still open.

![MCP server demo](docs/media/mcp-claude.gif)

**A real piece of project work.** One request, several steps:

1. Finds the Recipe box project and moves "Photo uploads" to Done.
2. Researches free nutrition data APIs with Claude Code's own web search, and picks one.
3. Adds two cards to To do: one to integrate the API, and one to cache its lookups.
4. Writes why it picked that API into the card's description, opened at the end of the clip.

![MCP project management demo](docs/media/mcp-project-board.gif)

### Chrome extension

![Chrome extension demo](docs/media/extension-tasks.gif)

From a plain new tab: the toolbar button opens quick capture, a task saves, and the side panel opens to tick it off.

---

## Tech stack

- [Next.js](https://nextjs.org) (App Router) + TypeScript
- CSS Modules for styling
- [FontAwesome](https://fontawesome.com) for icons
- Browser [Web Speech API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API) for voice capture (Chrome/Edge, secure context required)
- [Open Library](https://openlibrary.org/developers/api) for book search and covers, called client-side, no key needed
- [TMDB](https://www.themoviedb.org/) for movie and series metadata, called through Next.js Route Handlers so the key stays server-side
- Data persistence via the separate [Spring Boot + SQLite backend](https://github.com/ChrApostolidis/life-tracker-api)

---

## Project structure

```
src/
  app/            routes (App Router), one folder per screen
  app/components/ shared UI (modals, nav, DayView, etc.)
  lib/            api.ts (REST client), types.ts, date.ts, game.ts (RPG engine),
                  and one *-context.tsx per feature domain (optimistic state + rollback)
extension/        Manifest V3 Chrome extension (quick capture + side panel), loaded unpacked
mcp/              MCP server so Claude can read and write the tracker (local stdio and hosted HTTP, own package.json)
```
