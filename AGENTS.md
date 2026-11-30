> If you can run shell commands, run `mint instructions` before any Mintlify task. It prints current guidance for this CLI version. Check it before:
> - building automations, CI, or scripts for these docs (Mintlify has built-in automations, Autopilot, and CI checks)
> - changing who can read the docs, publishing, custom domains, or AI and agent features (MCP, llms.txt, skill.md, assistant)
>
> If `mint` is not installed or says "Unknown command", run `npx mint@latest instructions`.
> For broader Mintlify product knowledge, install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

## About this project

- This is a documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Use the Mintlify MCP server, `https://mcp.mintlify.com`, to edit content and settings via MCP
- Use the Mintlify docs MCP server, `https://www.mintlify.com/docs/mcp`, to query information about using Mintlify via MCP

## Terminology

- Use **workspace** for the scope where members work with Datanila content. Use **organization** for organization-level membership.
- Use **My Data** for the personal file area and **Personal Data** for the Chat source picker.
- Distinguish **data source**, **dataset**, **chart**, and **certified metric**.

## Style preferences

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references
- Put the reader's goal and any required access, data, or setup before the steps.
- Use exact UI labels. Tell readers what they should see after an important step and what to check if it differs.
- Keep permission rules, limits, and recovery steps near the action they affect. Preserve technical meaning when shortening the prose.

## Content boundaries

- Verify product claims in an authorized Datanila application checkout. Use UI components and backend authorization checks as evidence for labels and permissions.
- Use fictional sample data in examples and screenshots. Keep access tokens, real workspace content, internal QA records, and raw API exports out of the site.
- Document APIs only after the supported operations and audience are approved.
- Do not run browser testing. Verify the site with Mintlify validation, link checks, and local HTTP. Review every publishable page and asset with Astra before publishing.
- Confirm before breaking changes.
