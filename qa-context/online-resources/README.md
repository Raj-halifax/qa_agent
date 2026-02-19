# Online resources – central list of links for the agent

Use this folder to **centralize online doc links** (Confluence, JIRA, etc.). The QA Agent reads the list here and uses **Atlassian MCP** to fetch content from those URLs when analyzing requirements, gaps, or test requirements. You don’t need to paste the same links in every chat.

## How it works

1. **Add links** to the list file (see below).
2. When you ask the agent to analyze requirements, identify gaps, or generate test requirements, it:
   - Reads `qa-context/online-resources/links.yml` (or the configured list file).
   - Uses **Atlassian MCP** to fetch each Confluence/JIRA URL in that list.
   - Uses the fetched content as context (together with qa-context files and JIRA tickets).

One place to maintain links; the agent pulls them automatically.

## Link list file

**File:** `qa-context/online-resources/links.yml`

Use this file to list all online resources the agent should fetch via Atlassian MCP. The agent looks for this file when gathering context.

### Format

```yaml
# Online resources – Confluence, JIRA, etc. Agent fetches these via Atlassian MCP.
online_resources:
  - title: Product overview
    url: https://your-domain.atlassian.net/wiki/spaces/PROD/pages/123456/Product+Overview
    type: confluence
    purpose: Main product context for requirements and gap analysis
  - title: Checkout flow spec
    url: https://your-domain.atlassian.net/wiki/spaces/PROD/pages/789012/Checkout
    type: confluence
    purpose: Checkout feature spec
  - title: JIRA board – current sprint
    url: https://your-domain.atlassian.net/jira/software/c/projects/PROJ/boards/1
    type: jira
    purpose: Current sprint scope (optional; agent may use for context)
```

- **title** – Short label (for your reference and agent summaries).
- **url** – Full URL (Confluence page, JIRA board/filter/issue, etc.).
- **type** – `confluence` or `jira` (helps the agent choose the right MCP call).
- **purpose** – Optional; when this doc is used (e.g. “requirements”, “regression context”).

You can also use a **simple list** if you prefer:

```yaml
online_resources:
  - https://your-domain.atlassian.net/wiki/spaces/PROD/pages/123456/Product+Overview
  - https://your-domain.atlassian.net/wiki/spaces/PROD/pages/789012/Checkout
```

The agent will still fetch each URL via Atlassian MCP; the long form allows better labels and filtering.

## Requirements

- **Atlassian MCP** must be configured and available so the agent can fetch Confluence/JIRA content.
- Links must be accessible with the credentials used by Atlassian MCP (same Atlassian site/account).

## Tips

- Put **product-level and feature-level** Confluence pages here so they’re always in context.
- Update `links.yml` when you add or retire docs; no need to change anything else.
- Keep the list focused (e.g. 5–15 key pages) so context stays relevant and responses stay fast.
