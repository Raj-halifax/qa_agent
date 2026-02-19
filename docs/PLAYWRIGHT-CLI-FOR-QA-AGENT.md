# Playwright CLI for QA Agent – Research and How It Works

This document explains what **Playwright CLI** (`@playwright/cli`) provides and **how the QA Agent can support user prompts** like “get page snapshot”, “screenshot”, or anything else the CLI offers—**using only the QA Agent** (rules + terminal), without adding a separate MCP server.

---

## 1. What is Playwright CLI?

There are two different things often called “Playwright CLI”:

| What | Package / Command | Purpose |
|------|-------------------|---------|
| **Playwright Test CLI** | `npx playwright test`, `npx playwright codegen` | Run tests, generate code, view reports/traces. Part of `@playwright/test`. |
| **Playwright CLI (skills)** | `playwright-cli` from `@playwright/cli` (microsoft/playwright-cli) | **Token-efficient CLI for agents**: open page, snapshot, screenshot, PDF, type, click, trace, video, etc. Designed for coding agents. |

For **QA Agent** use cases (page snapshot, screenshot, “anything playwright-cli provides”), the relevant one is **`@playwright/cli`** (the second row). It exposes a single long-lived browser session and many **subcommands** the agent (or user) can run from the terminal.

---

## 2. What Playwright CLI (`@playwright/cli`) Provides

Relevant commands for “get page snapshot”, “screenshot”, and related QA tasks:

### Core: open, navigate, snapshot

| User intent / prompt | Command | Notes |
|----------------------|---------|--------|
| Open a page / analyze app at URL | `playwright-cli open [url]` | Optional: `--headed` to see browser. |
| Get **page snapshot** | `playwright-cli snapshot` | Captures current page state. |
| Get page snapshot to a specific file | `playwright-cli snapshot --filename=path/to/file.yml` | Saves snapshot as YML (e.g. in `qa-context/`). |
| Navigate to URL (browser already open) | `playwright-cli goto <url>` | |

By default, **snapshots** are written to a timestamped file under the CLI’s own folder (e.g. `.playwright-cli/page-<timestamp>.yml`). With `--filename=` you can send the snapshot to `qa-context/` so the agent always knows where to find it.

### Save as: screenshot, PDF

| User intent / prompt | Command | Notes |
|----------------------|---------|--------|
| **Screenshot** (full page) | `playwright-cli screenshot` | Current page. |
| Screenshot to specific file | `playwright-cli screenshot --filename=path/to/image.png` | e.g. `qa-context/screenshot-<name>.png`. |
| Screenshot of an element (by ref) | `playwright-cli screenshot [ref]` | Use element ref from a previous snapshot. |
| **Save page as PDF** | `playwright-cli pdf` | |
| PDF to specific file | `playwright-cli pdf --filename=path/to/page.pdf` | e.g. `qa-context/page.pdf`. |

### Recording and inspection

| User intent / prompt | Command | Notes |
|----------------------|---------|--------|
| **Start trace** | `playwright-cli tracing-start` | Records trace. |
| **Stop trace** | `playwright-cli tracing-stop` | Saves trace (location depends on config). |
| **Start video** | `playwright-cli video-start` | |
| **Stop video** | `playwright-cli video-stop [filename]` | Saves video to file. |
| Run Playwright code snippet | `playwright-cli run-code \`...\`` | Execute arbitrary Playwright script in the page. |

### Other useful commands

- **Navigation:** `go-back`, `go-forward`, `reload`
- **Interactions:** `click`, `type`, `fill`, `check`, `select`, `hover`, `drag`, etc.
- **Tabs:** `tab-list`, `tab-new`, `tab-close`, `tab-select`
- **Storage:** `state-save`, `state-load`, `cookie-*`, `localstorage-*`, `sessionstorage-*`
- **DevTools:** `console`, `network`
- **Sessions:** `playwright-cli list`, `playwright-cli close-all` (multiple named sessions with `-s=name`)

So: **“get page snapshot”, “screenshot”, and “anything playwright-cli provides”** are all covered by these CLI commands. The agent’s job is to map **user prompts** → **the right command(s)** and, where useful, **where to save output** (e.g. `qa-context/`).

---

## 3. Where does Playwright CLI write output?

- **Default:** It uses its **own folder** (e.g. `.playwright-cli/`) and timestamped filenames (e.g. `page-2026-02-14T19-22-42-679Z.yml` for snapshots).
- **Config:** In `playwright-cli.json` you can set **`outputDir`** so all outputs go to one directory (e.g. `qa-context/`).
- **Per command:** For snapshot/screenshot/pdf, **`--filename=<path>`** overrides the default and writes to that path (e.g. `qa-context/snapshot-home.yml`, `qa-context/screenshot-login.png`).

So the agent can:
- Either instruct/run commands with `--filename=qa-context/<name>.<ext>`, **or**
- Rely on config so the CLI’s default folder is `qa-context/` (or the rule says “read from CLI’s folder + qa-context”).

---

## 4. How this works “using QA Agent only”

Here “**QA Agent only**” means: **no new MCP server**. Only:

1. **QA Agent rule** (`.cursor/rules/qa-agent.mdc`) – defines when and how to react to prompts.
2. **Terminal** – the agent (or the user following the agent) runs **`playwright-cli`** commands.

So the “tool” is:

- **Not** a new MCP tool.
- **Is** a **behavior defined in the rule** plus **invocation of the existing Playwright CLI** from the shell.

Concretely:

- User says: *“Get a page snapshot of https://example.com”* or *“Take a screenshot of the login page.”*
- The agent (following the rule):
  1. Interprets the intent (snapshot vs screenshot vs PDF vs trace, etc.).
  2. Chooses the right sequence of commands (e.g. `open` then `snapshot` or `screenshot`).
  3. Runs them (e.g. via Cursor’s “run command” / terminal), using `--filename=qa-context/...` when it wants output in one place.
  4. Optionally reads the generated file from `qa-context/` (or the CLI folder) and summarizes or uses it for later analysis.

So: **“Build tool for QA_agent”** = **add a section to the QA Agent rule** that:

- Lists **user intents** (page snapshot, screenshot, PDF, trace, video, etc.) and the corresponding **playwright-cli** commands.
- Says to run these from the project root (or Playwright repo), and to save artifacts under **`qa-context/`** when appropriate (so the agent and the user have a single place for QA context).
- Says the agent may **read** snapshot YML / screenshot paths from `qa-context/` for gap analysis, regression, or test grouping.

No extra services or MCPs are required; the only dependency is that **`playwright-cli` is installed** (globally or via `npx playwright-cli`) in the environment where the agent runs commands.

---

## 5. Mapping user prompts → Playwright CLI commands

A practical mapping the rule can encode:

| User prompt (examples) | Agent action (CLI) |
|------------------------|-------------------|
| “Get page snapshot” / “Capture snapshot” / “Snapshot the page” | Ensure page is open (`open <url>` if URL given), then `playwright-cli snapshot --filename=qa-context/snapshot-<descriptor>.yml`. |
| “Screenshot” / “Take a screenshot” / “Capture screenshot” | `playwright-cli screenshot --filename=qa-context/screenshot-<descriptor>.png`. Optionally `open <url>` first if URL given. |
| “Screenshot of [element]” | Use snapshot to get element ref, then `playwright-cli screenshot <ref> --filename=qa-context/...`. |
| “Save page as PDF” / “Export as PDF” | `playwright-cli pdf --filename=qa-context/<name>.pdf`. |
| “Record a trace” / “Start trace” | `playwright-cli tracing-start` (user does actions), then `playwright-cli tracing-stop`; optionally save to `qa-context/` if config or post-step allows. |
| “Record video” | `playwright-cli video-start` … (user or agent does actions) … `playwright-cli video-stop --filename=qa-context/<name>.webm`. |
| “Open [URL]” | `playwright-cli open <url>` (add `--headed` if user wants to see the browser). |

The rule can also state that:

- If the user only says “get page snapshot” or “screenshot” without a URL, the agent can either ask for a URL or use the **current** page (if a session is already open).
- Default artifact location for QA use is **`qa-context/`** so all QA-related outputs (snapshots, screenshots, PDFs, and the test-grouping YAML) live in one place.

---

## 6. Prerequisites (so the agent can do this)

1. **Playwright CLI installed** in the repo or globally:
   - `npm install -g @playwright/cli@latest` or
   - `npx playwright-cli` (no global install).
2. **Browsers** available for Playwright (e.g. `npx playwright install` in the repo if using same Playwright version).
3. **QA Agent rule** updated with the “Playwright CLI: snapshot, screenshot, and other commands” section (prompt → command mapping and `qa-context/` as default output).
4. **Optional:** `playwright-cli.json` with `outputDir: "qa-context"` so even commands without `--filename` write into `qa-context/`.

No MCP, no new server: just the rule + terminal + `playwright-cli`.

---

## 7. Summary

- **Playwright CLI** (`@playwright/cli`) already provides: **page snapshot** (YML), **screenshot**, **PDF**, **trace**, **video**, and many other commands.
- **“Using QA_agent only”** means: the QA Agent **rule** defines the behavior; the **tool** is the **playwright-cli** binary run from the terminal; no new MCP is needed.
- **Building the tool** = adding a section to the QA Agent rule that:
  - Maps prompts like “get page snapshot”, “screenshot”, “save as PDF”, etc., to the right **playwright-cli** commands.
  - Uses **`--filename=qa-context/...`** (or `outputDir`) so artifacts live in **qa-context** and the agent can refer to them for analysis, regression, and test grouping.

Once that section is in the rule, the agent can fulfill “get page snapshot”, “screenshot”, and anything else Playwright CLI provides, using only the QA Agent and the terminal.
