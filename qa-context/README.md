# QA context – extra docs and app data

Use this folder to give the QA Agent extra context. The agent reads everything here when analyzing requirements, gaps, and regression.

## How to use qa-context

1. **Put files here** – Copy or export any docs the agent should use (PRDs, product docs, app structure, screenshots, Playwright snapshots, etc.) into `qa-context/` (or a subfolder like `qa-context/product-docs/`).
2. **Tell the agent** – When you ask the agent to analyze requirements, identify gaps, or generate test requirements, it is instructed to look in `qa-context/` and use everything it finds.
3. **Optional structure** – You can organize by topic, e.g.:
   - `qa-context/product-docs/` – product/feature specs (local files)
   - `qa-context/online-resources/` – **central list of online links** (Confluence, JIRA); agent fetches via Atlassian MCP (see below)
   - `qa-context/playwright/` – app snapshots, sitemaps, flows
   - `qa-context/snapshots/` – page snapshots (or keep at root)

You can also **attach files or @-mention** them in chat instead of (or in addition to) putting them in `qa-context/`; the agent uses those too.

## Online resources (central link list) – no paste every chat

If your product docs live **online** (e.g. Confluence) and you use **Atlassian MCP**, add a **central list of links** so the agent fetches them automatically:

- **Folder:** `qa-context/online-resources/`
- **Link list file:** `qa-context/online-resources/links.yml` – add Confluence page URLs (and optional JIRA links) here.
- The agent reads this file and uses **Atlassian MCP** to fetch content from each URL when analyzing requirements, gaps, or test requirements. You maintain links in one place and don’t need to paste them in every chat.

See **`qa-context/online-resources/README.md`** for the YAML format and examples.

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

## When your docs live in Confluence (or other wikis)

If you have **product-level documents in Confluence** (or similar), the agent cannot read Confluence directly unless you use an integration (e.g. Atlassian MCP for Confluence). To still use qa-context:

**Option A – Export and add to qa-context (recommended for ongoing use)**

1. From Confluence, export the relevant product/feature pages:
   - **PDF** – *Export* → *Export to PDF*, save to `qa-context/product-docs/` (e.g. `qa-context/product-docs/Product-X-spec.pdf`).
   - **Word** – Export to Word if you prefer; the agent can work with common formats.
   - **Copy to Markdown** – Copy the Confluence content and paste into a `.md` file in `qa-context/product-docs/` (e.g. `product-X-requirements.md`).
2. Keep the folder updated when Confluence pages change (e.g. before a release or when you run the QA agent).
3. When you ask the agent to analyze requirements or identify gaps, it will read these files from `qa-context/` and use them together with JIRA/PRDs.

**Option B – One-off: paste or attach in chat**

- Copy the Confluence content and paste it into the chat, or attach the exported PDF/Word file when you ask the agent to analyze. No need to put it in `qa-context/` for that conversation.

**Option C – Central link list (recommended with Atlassian MCP)**

- Use **`qa-context/online-resources/links.yml`** to list Confluence (and JIRA) URLs. The agent reads this file and uses **Atlassian MCP** to fetch those pages when gathering context. No need to paste links every chat; see **`qa-context/online-resources/README.md`** for format and examples. “Use the product doc from Confluence: [link]” and the agent uses the integration. For product-level context that the agent should always consider, you can still copy key docs into `qa-context/` so they’re always in the workspace.

**Suggested layout for product docs from Confluence**

```
qa-context/
  online-resources/       # Central list of online links (agent fetches via Atlassian MCP)
    links.yml             # Confluence / JIRA URLs
    README.md             # Format and usage
  product-docs/           # Local Confluence exports (optional if using online-resources)
    product-overview.md
    feature-spec-checkout.pdf
  snapshot-*.yml          # Playwright CLI snapshots (optional)
  test-groups-by-functionality.yml   # Generated by agent (Playwright repo)
```

You can also @-mention files or attach them in chat; the agent uses those too.
