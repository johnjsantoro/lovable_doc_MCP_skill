---
name: gartner-research
description: This skill should be used when the user asks to "list Gartner documents", "search Gartner research", "find a Gartner report", "add a Gartner document", "create a Gartner research entry", "update a Gartner document", "delete a Gartner document", "archive a Gartner report", "manage Gartner research", or any task involving reading or writing Gartner research document metadata.
version: 1.0.0
user-invocable: true
argument-hint: [list|get|create|update|delete] [args...]
allowed-tools:
  - Bash(curl *)
  - Bash(echo *)
---

# Gartner Research Document Manager

Access the Gartner Research Document Manager MCP server to list, search, retrieve, create, update, and delete Gartner research document metadata.

**MCP server:** `https://fsyhflostbduxprbtwjc.supabase.co/functions/v1/mcp-server`  
**Server name:** `gartner-research-document-manager`  
**Protocol:** JSON-RPC 2.0 over HTTP POST

## Token acquisition (do this first, every invocation)

Before making any API call, resolve the Bearer token using this exact sequence:

1. Run `echo "$GARTNER_MCP_TOKEN"` via Bash. If the output is non-empty, use that value as `TOKEN`.
2. If the output is empty, ask the user: **"Please paste your Gartner MCP Bearer token:"** and use their reply as `TOKEN`.

Store `TOKEN` in memory for the rest of this skill session. Do not ask again once obtained.

All tool calls use `TOKEN` in the Authorization header:

```bash
curl -s -X POST https://fsyhflostbduxprbtwjc.supabase.co/functions/v1/mcp-server \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <TOKEN>" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"<tool>","arguments":{...}}}'
```

Load `references/tools.md` for the full parameter reference for each tool.

---

## Available Tools

| Tool | Purpose |
|---|---|
| `list_documents` | List and search documents with optional filters |
| `get_document` | Retrieve a single document by UUID |
| `create_document` | Create a new document metadata entry |
| `update_document` | Update an existing document's metadata |
| `delete_document` | Delete a document by UUID |

---

## Workflows

### Search / list documents

Call `list_documents` with any combination of filters. All parameters are optional — omit them to return all documents.

```bash
# All documents, latest first
curl -s -X POST https://fsyhflostbduxprbtwjc.supabase.co/functions/v1/mcp-server \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $GARTNER_MCP_TOKEN" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_documents","arguments":{}}}'

# Search by title keyword
curl -s -X POST https://fsyhflostbduxprbtwjc.supabase.co/functions/v1/mcp-server \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $GARTNER_MCP_TOKEN" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_documents","arguments":{"search":"Magic Quadrant","category":"Magic Quadrant","status":"active"}}}'
```

Parse the `result.content[0].text` field from the response — it contains the JSON result as a string.

### Get a single document

Requires the document's UUID. Obtain it from a prior `list_documents` call.

```bash
curl -s -X POST https://fsyhflostbduxprbtwjc.supabase.co/functions/v1/mcp-server \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $GARTNER_MCP_TOKEN" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_document","arguments":{"id":"<UUID>"}}}'
```

### Create a document

Only `title` is required. Include as many optional fields as are known.

```bash
curl -s -X POST https://fsyhflostbduxprbtwjc.supabase.co/functions/v1/mcp-server \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $GARTNER_MCP_TOKEN" \
  -d '{
    "jsonrpc":"2.0","id":1,"method":"tools/call",
    "params":{"name":"create_document","arguments":{
      "title": "Magic Quadrant for Cloud Infrastructure",
      "authors": ["Jane Smith", "Bob Jones"],
      "publication_date": "2025-01-15",
      "category": "Magic Quadrant",
      "summary": "Annual evaluation of cloud infrastructure providers.",
      "tags": ["cloud","infrastructure","IaaS"],
      "gartner_id": "G00123456",
      "status": "active"
    }}
  }'
```

### Update a document

Requires `id`. Only include fields to change — omitted fields are left untouched.

```bash
curl -s -X POST https://fsyhflostbduxprbtwjc.supabase.co/functions/v1/mcp-server \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $GARTNER_MCP_TOKEN" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"update_document","arguments":{"id":"<UUID>","status":"archived"}}}'
```

### Delete a document

Requires the document UUID. This action is permanent — confirm with the user before proceeding.

```bash
curl -s -X POST https://fsyhflostbduxprbtwjc.supabase.co/functions/v1/mcp-server \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $GARTNER_MCP_TOKEN" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"delete_document","arguments":{"id":"<UUID>"}}}'
```

---

## Response structure

All responses follow JSON-RPC 2.0. On success:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [{ "type": "text", "text": "<JSON string with actual data>" }],
    "isError": false
  }
}
```

Parse `result.content[0].text` with `| python3 -m json.tool` or `| python3 -c "import sys,json; d=json.load(sys.stdin); ..."` to extract fields.

On error, the response contains `"error": {"code": ..., "message": "..."}`.

---

## Guidelines

- Always show results in a readable table or summary rather than raw JSON unless the user asks for raw output.
- Before deleting, confirm the document title/ID with the user.
- When creating, ask for the title at minimum; prompt for category and authors if the user hasn't provided them.
- `list_documents` supports pagination via `page` and `per_page` — default is 20 per page.
- Dates must be in `YYYY-MM-DD` format.
- `status` accepts only `"active"` or `"archived"`.
