# LexPact MCP Server

[![M8ven Score](https://m8ven.ai/badge/mcp/idadabhai-lexpact-mcp-server-tdg2e3?v=8d650c7c66eb5560116aee9259ca64fc)](https://m8ven.ai/mcp/idadabhai-lexpact-mcp-server-tdg2e3?s=readme)

MCP server for [LexPact](https://lexpact.co.uk), a self-service document-automation tool that generates
jurisdiction-aware UK contracts (NDA, service agreement, freelance agreement, recruiter terms of business,
IR35 agreement). It exposes three tools to any MCP client (Claude Desktop, Claude Code, Cursor, n8n and others):

| Tool | What it does |
|---|---|
| `list_contract_templates` | Lists the 5 contract types with required and optional fields. |
| `generate_contract` | Starts a contract generation job. Waits up to 45 seconds, then returns the finished contract or a job id. |
| `get_contract` | Fetches a contract by id. Returns `processing` while it runs and `completed` with the contract once done. |

It is a thin proxy: validation and generation happen server-side at `https://lexpact.co.uk/api/v1`, and the API's
structured error messages are passed through unchanged so an agent can correct its own request.

## Quick start (about 2 minutes)

Requirements: Node.js 18 or later and a LexPact API key.

1. Create an API key at <https://lexpact.co.uk/dashboard/api-keys> (sign up first; keys start with `lp_live_`).
   The free plan includes 10 generations per account, one-time. Paid plans are listed at <https://lexpact.co.uk/developers>.
2. Add the server to your MCP client config. For Claude Desktop that is `claude_desktop_config.json`
   (Settings, Developer, Edit Config):

   ```json
   {
     "mcpServers": {
       "lexpact": {
         "command": "npx",
         "args": ["-y", "lexpact-mcp-server"],
         "env": { "LEXPACT_API_KEY": "lp_live_your_key_here" }
       }
     }
   }
   ```

   Claude Code: `claude mcp add lexpact --env LEXPACT_API_KEY=lp_live_your_key_here -- npx -y lexpact-mcp-server`
3. Restart the client, then ask it: "Draft a mutual NDA between Acme Ltd and Beta Ltd under English law." The agent
   calls `list_contract_templates`, then `generate_contract`.

## Remote endpoint (no install)

Clients that support remote MCP over Streamable HTTP can connect to `https://lexpact.co.uk/api/mcp` and send the key as
`Authorization: Bearer lp_live_...` or `X-API-Key: lp_live_...`. The server is stateless and JSON-only (GET returns 405).
`initialize`, `tools/list` and `list_contract_templates` work without a key.

## Environment variables

| Var | Required | Purpose |
|---|---|---|
| `LEXPACT_API_KEY` | Yes | Your LexPact API key. The local (stdio) server exits at startup if it is not set. |
| `LEXPACT_API_BASE_URL` | No | Override the API base (default `https://lexpact.co.uk/api/v1`). Must start with `http://` or `https://`, otherwise it is ignored with a warning. |
| `LEXPACT_MAX_WAIT_MS` | No | How long `generate_contract` waits for a result before returning a job id (default `45000`). |

## How generation works (read this before building an agent loop)

Generation is asynchronous and takes roughly 1 to 3 minutes depending on the contract type.

1. `generate_contract` submits the job, then polls every 3 seconds for up to 45 seconds (sending MCP progress notifications).
2. If the contract is ready it is returned directly: `status: "completed"` with `content_markdown`.
3. If not, it returns `status: "processing"` and the contract `id`. Call `get_contract` with that id about every 30 seconds
   until `status` is `completed` (or `failed`).
4. With `output_format: "pdf"`, the 1-hour signed PDF URL is returned once, inline, by `generate_contract`. `content_markdown` is always available.

## Example call

```json
{
  "contract_type": "nda",
  "parties": [
    { "role": "party_a", "name": "Acme Ltd", "address": "1 High Street, London, EC1A 1AA" },
    { "role": "party_b", "name": "Beta Ltd", "address": "2 Low Road, Leeds, LS1 1AA" }
  ],
  "effective_date": "2026-12-01",
  "jurisdiction": "UK_ENGLAND_WALES",
  "scope_of_work": "Discussions about a possible software partnership.",
  "nda_type": "mutual",
  "duration_months": "36"
}
```

Required for every type: `contract_type`, `parties` (exactly two), `effective_date` (YYYY-MM-DD), `jurisdiction`
(`UK_ENGLAND_WALES`, `UK_SCOTLAND`, `UK_NORTHERN_IRELAND` or `INTERNATIONAL`, which also needs `jurisdiction_other`) and
`scope_of_work`. Type-specific fields (`payment`, `fee`, `deliverables`, `kill_fee_percentage` and so on) are listed by
`list_contract_templates`. Never invent party names, addresses, dates or amounts; ask the user.

## Errors and limits

- A validation error returns `error.suggestion` describing the fix. Read it and retry with a corrected request.
- `401`: missing or invalid key. `429`: a rate limit or your generation quota was reached (the response says which).
  Status polling has its own, higher limit than generation. Do not poll faster than every 3 seconds.
- Quota is per account across all of its keys. The free plan's 10 generations do not reset.

## Manual test

```bash
LEXPACT_API_KEY=lp_live_... npx -y lexpact-mcp-server
npx @modelcontextprotocol/inspector npx -y lexpact-mcp-server
```

## Links

- API docs: <https://lexpact.co.uk/developers> and OpenAPI spec <https://lexpact.co.uk/openapi.json>
- npm: <https://www.npmjs.com/package/lexpact-mcp-server>
- Generated contracts are drafts from a software tool, not legal advice.

Licence: MIT.
