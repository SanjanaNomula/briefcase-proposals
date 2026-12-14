# Briefcase

A focused proposal workspace for independent consultants. Claude drafts proposals through MCP; a person reviews, edits, and decides what to publish. The app contains no AI model, key, or model call.

## Run it

Requires Node.js 20 or later. No dependencies to install.

```sh
npm start
```

Open http://localhost:3000. The app creates `data/proposals.json` on first run and stores proposals there.

## Connect Claude Desktop

Add this to the Claude Desktop MCP configuration, replacing the path with the full path to `server.js`:

```json
{
  "mcpServers": {
    "briefcase": {
      "command": "node",
      "args": ["C:/path/to/briefcase/server.js"],
      "env": { "BRIEFCASE_BASE_URL": "http://localhost:3000" }
    }
  }
}
```

Restart Claude Desktop. Available MCP tools: `get_business_profile`, `list_proposals`, `create_proposal`, `update_proposal`, and `publish_proposal`. Drafts stay private until published.

## Deploy it

Deploy as a Node 20+ web service and attach persistent disk storage at the `data/` directory. Set `PORT` if required and set `BRIEFCASE_BASE_URL` to the public HTTPS URL. `render.yaml` is a Render starting point. The app serves its MCP endpoint at `/mcp` and published proposal pages at `/p/{id}`.

This starter has no sign-in or access control. Keep the service private and use fictional sample data until authentication is added before handling real client proposals.

## Included

- Create, search, filter, edit, delete, and export proposals.
- Track draft, sent, accepted, and declined statuses.
- Publish read-only share pages and copy share links.
- Print or save a proposal to PDF from the browser.
- MCP tools for Claude to read the business profile and manage proposals.
- Sample proposals use fictional names and `.example` email addresses.
