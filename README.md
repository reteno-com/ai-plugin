# Reteno AI Plugin

Use your Reteno account in Claude Code or Codex. GitHub release 0.5.2 ships eight Markdown skills. The client calls Reteno over MCP for email editing, workflow edits, analytics and other account operations. The plugin requires no local Python, Node.js or browser installation.

## Install or update

- **Claude Code** — Run `claude plugin marketplace add reteno-com/ai-plugin` and `claude plugin install reteno@reteno-plugins`. For an existing install, run `claude plugin marketplace update reteno-plugins` and `claude plugin update reteno@reteno-plugins`, then start a new session. Open `/mcp` to sign in to Reteno if prompted.
- **Codex** — Run `codex plugin marketplace add reteno-com/ai-plugin` and `codex plugin add reteno@reteno-plugins`, or use the plugin marketplace in the app. For an existing installation, refresh the marketplace and install the updated plugin. Start a new session and complete Reteno sign-in if prompted.
- **Connection** — In version 0.5.2, both clients connect to `https://mcp.reteno.com/` for the full tool list, including image generation, image editing and image job status. If you configured MCP manually, use this URL and refresh the tool list. Ask “Which Reteno organization am I connected to?” to check the connection.

The separate Claude Directory package uses version 0.5.1 at `https://mcp.reteno.com/claude` and excludes the three image tools. [Directory package](https://github.com/reteno-com/ai-plugin/tree/claude-v0.5.1)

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

Reteno OAuth grants access to the selected organization. The skills read the requested account data and can save changes within the connected user's permissions. For preview and file requests, the client may open a hosted URL returned by Reteno. Deliverability checks query public DNS and TLS for the relevant domains from Reteno's service.

Reteno processes customer data under the applicable customer agreement and data processing terms. Retention can exceed 30 days. The AI client applies its own terms and settings to the content it receives. [Reteno privacy policy](https://reteno.com/privacy-policy) · [Data Processing Agreement](https://reteno.com/dpa)
