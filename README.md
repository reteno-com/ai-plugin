# Reteno plugin for Claude

Use your Reteno account in Claude. Version 0.5.1 ships eight Markdown skills. Claude calls Reteno over MCP for email editing, workflow edits, analytics and other account operations. Sign in to Reteno when Claude asks, then ask “Which Reteno organization am I connected to?” to check the connection.

## Skills

| Skill | What you can do |
| --- | --- |
| Email from reference | Create an editable email from a brief, supplied assets or an existing design. |
| Email model editor | Edit copy, links, images, layout and synced modules. Check desktop and mobile previews. |
| Reteno email editor | Translate a language variant, duplicate an email family or import a Fiteno template by slug. |
| Email deliverability | Check sending domains, DNS authentication, tracking domains and TLS. |
| Reteno analytics | Summarize messaging or event performance and count contacts matching an audience. |
| Segment designer | Inspect a saved segment or create and update a dynamic audience using account definitions. |
| Workflow designer | Inspect and edit a workflow, duplicate its graph or create a paused workflow. |
| Business Profile | Read and update brand information while preserving fields outside the request. |

## Data and external services

Reteno OAuth grants access to the selected organization. The skills read the requested account data and can save changes within the connected user's permissions. For preview and file requests, Claude may open a hosted link returned by Reteno. Deliverability checks query public DNS and TLS for the relevant domains from Reteno's service.

Reteno processes customer data under the applicable customer agreement and data processing terms. Retention can exceed 30 days. The AI client applies its own terms and settings to the content it receives. [Reteno privacy policy](https://reteno.com/privacy-policy) · [Data Processing Agreement](https://reteno.com/dpa)
