# QA context – extra docs and app data

Use this folder to give the QA Agent extra context. The agent reads everything here when analyzing requirements, gaps, and regression.

## What to put here

- **PRDs, specs, design docs** – PDF, Word, or Markdown
- **App structure / web page data** – e.g. exported from Playwright CLI (sitemaps, flows, recorded pages, JSON/MD)
- **Screenshots or flow diagrams** – if you use them to describe areas or user journeys
- **Notes on high-level areas** – e.g. “Checkout”, “Auth”, “User profile” and which URLs or flows they cover

## Playwright CLI

If you capture app structure or flows with Playwright CLI, save the output into this folder (or a subfolder, e.g. `qa-context/playwright/`). The agent will use it to:

- Ask implementation/impact questions (e.g. “Is the checkout flow affected?”)
- List high-level areas and scenarios for regression
- Align requirements with known pages and user journeys

Playwright CLI may also create **its own folder** in the repo (e.g. `.playwright`, `playwright-report`) with YML/JSON files. The agent reads that folder and those YML files for app structure when working in a Playwright repo.

## Test grouping (Playwright repo)

The agent can **analyze your Playwright tests** and group them by functionality (using app context from qa-context and Playwright CLI). It writes:

- **`qa-context/test-groups-by-functionality.yml`** – tests grouped by functionality (e.g. Checkout, Auth, User profile). The agent uses this to **list tests related to each regression area** when you ask what tests to run for a regression.

Ask: *"Analyze our Playwright tests and group them by functionality"* to generate or refresh this file.

You can also @-mention files or attach them in chat; the agent uses those too.
