# Taski: personal growth dashboard

## What it is
A personal "life dashboard" for Windows, not a task manager. One place that shows my
progress across the things I care about:

- **Gym:** workouts, weights, sets/reps, progress over time
- **Projects:** my personal projects, their progress, goals and due dates
- **Courses:** what I'm studying and how far along I am (e.g. AWS Cloud Practitioner)
- **Finances:** personal spending, not stocks. How much I spent this month, how much I can spend next month
- **Job applications:** which jobs I applied to and their status

## The core problem it solves
Every tracker app I've tried dies because I have to feed it by hand. I won't open an
app just to log things, and typing stats takes more time than it's worth.

**Design rule: data should fill itself in, or take seconds to add.**
For every section, ask "how does this fill itself?"

| Section | How data gets in |
|---|---|
| Projects | Pull from GitHub (commits, issues) |
| Finances | Parse my bank's email alerts so each purchase logs itself |
| Job applications | Detect "thanks for applying" emails in my inbox |
| Gym | Voice notes: "bench, 60 kilos, three by eight" → transcribed and logged |
| Anything | One **universal inbox**: I paste or speak free text, a model figures out which section it belongs to and files it |

Bonus: expose the app as an **MCP server**, so I can tell Claude
"I did legs today and spent 10,000 pesos on lunch" and it writes straight into the app.

## How it looks and feels
- A lightweight **desktop widget**: move the mouse to the **right edge of the screen**
  and a panel slides out showing what matters. It stays hidden otherwise.
- **Apple / macOS-inspired design:** rounded corners, soft shadows, frosted-glass blur,
  clean spacing. Not the default Windows look.
- Lock screen widget: skipped. Windows doesn't really allow custom lock screen widgets.
- Hold-to-talk hotkey for voice input.

## Performance is a hard requirement
It must use almost no resources while sitting in the background.
- Native app, **no web view** (no Electron or Tauri)
- Event-driven: sleep until something happens, no polling loops
- Fetch external data (GitHub, email) on a schedule, e.g. a few times a day, not constantly
- Load the speech model **only while the hotkey is held**, unload it after a short idle
  time so it doesn't sit in VRAM (I game on this PC)

## Stack (planned)
- **Language:** Rust
- **UI:** Slint (native, light; reportedly ships a Cupertino/Apple-like style; verify)
- **Window blur:** the `window-vibrancy` crate (verify it works with Slint on Windows)
- **Storage:** SQLite (local, one file)
- **Speech-to-text:** whisper.cpp via the `whisper-rs` crate, on my GPU (RTX 5070).
  Model: Whisper large-v3-turbo, good with mixed Spanish and English
- **Sorting the universal inbox:** a small local model through Ollama (e.g. Qwen),
  so personal and financial data never leaves my PC
- **Claude integration:** an MCP server built into the app
- **Platform:** Windows first. Rust keeps a Linux version possible later

Notes for AI agents: pin the Slint version and keep its docs in the repo, because AI often
writes outdated Slint syntax.

## How I'm building it
Unlike my other project (Relay, which I code by hand to relearn fundamentals), **Taski is
AI-built ("vibe coded")**. AI writes most of the code; I make the product decisions,
review, and test.

- **Main builder:** Claude Code. Opus 5.6 at medium effort for features, high for nasty
  bugs, Sonnet or low effort for small tweaks. `opusplan` mode = Opus plans, Sonnet codes.
- **Second opinion / reviewer:** Antigravity (Gemini Neon, medium; high when stuck;
  try Helium for small edits). Codex can review too.
- **Skills:** the Rust skill lives in this repo at `.claude/skills/rust-best-practices/`
  (Taski rules + Apollo GraphQL guide + rust-skills rules). Use it for all Rust work.
  For visual design, use a design skill (e.g. `frontend-design`) with Apple's Human
  Interface Guidelines as the direction.
- **Don't use the `guideme-learn` skill in this repo.** That's for my hand-coded projects;
  here, write the code directly.
- Commits follow Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`…).

## Git workflow for agents
Commit in small steps as you work. Never one giant commit at the end.
- **One commit per logical change:** a working piece you could describe in one line
  (e.g. "add slide-out panel window", "add SQLite schema for gym entries"). Roughly
  every finished sub-step, typically a few dozen to a couple hundred lines.
- **Commit only when it builds:** run `cargo build` (and `cargo test` once tests exist)
  before each commit. Don't commit broken code.
- **Separate concerns:** don't mix a refactor, a new feature and formatting in one commit.
  Dependency or config changes get their own `chore:` or `build:` commit.
- **Messages:** Conventional Commits, imperative and lowercase, with a scope when useful:
  `feat(panel): slide out from right screen edge`. Add a short body if the why isn't obvious.
- **Show me the plan of commits** when proposing a multi-step change, so I can see how it
  will be split.
- **Branches:** never work directly on `main`. Do each feature on its own branch
  (e.g. `feat/slide-out-panel`) and make the small commits there.
- **Pushing and merging:** commit freely on the branch, but ask me before pushing.
  When a feature is working and clean, I merge it into `main` with a squash merge
  (one tidy commit per feature on `main`; the detailed history stays in the pull request).

## Repo history
This repo started as a web app (TypeScript, Express, Drizzle, React/Vite, pnpm + Turbo).
That version is preserved on the `archive/web-app` branch. `main` is the Rust rewrite.

## Plan
1. Set up the Rust + Slint project, with the slide-out panel from the right screen edge (empty).
2. Build **one section end to end** first: finances or gym, whichever I'd check most.
3. Add the universal text inbox with local-model sorting.
4. Add voice input (hold-to-talk + Whisper).
5. Add the other sections one at a time, each with its automatic data source.
6. Add the MCP server so Claude can write into it.

## Open decisions
- Which section first: finances or gym?
- Email access: Gmail API vs IMAP, and which emails my Chilean bank actually sends
- How long the speech model stays loaded after use

## Ideas for later
- **Investing:** a decision journal (log *why* I buy or sell, then see how each decision
  played out) and a morning watchlist briefing built from free sources (SEC EDGAR filings,
  yfinance prices, news RSS), summarized by AI.
- Discord or Telegram bot as another quick input channel.
