---
name: confluence-page-export
description: Export one or more Confluence pages into standalone HTML files with embedded images and Confluence controls, navigation, metadata, comments, headers, and footers removed. Use for Confluence migration, offline page copies, documentation preservation, or reusable page snapshots.
---

# Confluence page export

Use the repository-local exporter in `tools/confluence-export`.

## Workflow

1. Install the tool dependencies:
   - `npm install --prefix tools/confluence-export`
2. Copy `confluence-export.config.example.json` to a local ignored config only when non-secret export settings need customising.
3. Authenticate with environment variables; never commit credentials:
   - `CONFLUENCE_DOMAIN`
   - `CONFLUENCE_USERNAME`
   - `CONFLUENCE_API_TOKEN`
4. Export a page:
   - `npm run confluence:export -- --url <url> --output <file.html>`
5. Validate that the output contains only the title and page body, and inspect the log for image embedding warnings.

## Content-only guarantees

- Embed remote images as data URIs.
- Remove buttons, navigation, breadcrumbs, page metadata, reactions, comments, related-content cards, sidebars, scripts, and Confluence controls.
- Preserve the page title and content body.
- Convert relative links to absolute links.
- Do not include a generated export footer.

## Security

Never place an Atlassian API token in a tracked configuration file. The exporter reads credentials from environment variables and treats them as secrets.