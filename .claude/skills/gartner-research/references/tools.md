# Gartner Research MCP — Full Tool Reference

Base URL: `https://fsyhflostbduxprbtwjc.supabase.co/functions/v1/mcp-server`

All requests: `POST`, `Content-Type: application/json`, body shape:
```json
{"jsonrpc":"2.0","id":<int>,"method":"tools/call","params":{"name":"<tool>","arguments":{...}}}
```

---

## list_documents

List and search Gartner research documents with optional filters.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `category` | string | no | Filter by category (e.g. `"Magic Quadrant"`, `"Market Guide"`) |
| `status` | `"active"` \| `"archived"` | no | Filter by document status |
| `author` | string | no | Filter by author name (partial match) |
| `tag` | string | no | Filter by a single tag |
| `search` | string | no | Case-insensitive partial match on document title |
| `date_from` | string (YYYY-MM-DD) | no | Published on or after this date |
| `date_to` | string (YYYY-MM-DD) | no | Published on or before this date |
| `sort_by` | string | no | Column to sort by (default: `created_at`) |
| `sort_order` | `"asc"` \| `"desc"` | no | Sort direction (default: `"desc"`) |
| `page` | number | no | Page number (default: 1) |
| `per_page` | number | no | Items per page (default: 20) |

**Returns:** Array of document objects with pagination metadata.

---

## get_document

Retrieve a single document by its UUID.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string (UUID) | yes | Document UUID |

**Returns:** Full document object.

---

## create_document

Create a new document metadata entry.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `title` | string | yes | Document title |
| `authors` | string[] | no | List of author names |
| `publication_date` | string (YYYY-MM-DD) | no | Publication date |
| `category` | string | no | Document category |
| `summary` | string | no | Document summary/abstract |
| `tags` | string[] | no | Searchable tags |
| `gartner_id` | string | no | Gartner's own document ID (e.g. `"G00123456"`) |
| `status` | `"active"` \| `"archived"` | no | Document status (default: `"active"`) |

**Returns:** Created document object including its generated `id` (UUID).

---

## update_document

Update an existing document's metadata. Only supplied fields are updated.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string (UUID) | yes | Document UUID to update |
| `title` | string | no | New title |
| `authors` | string[] | no | Replace author list |
| `publication_date` | string (YYYY-MM-DD) | no | New publication date |
| `category` | string | no | New category |
| `summary` | string | no | New summary |
| `tags` | string[] | no | Replace tag list |
| `gartner_id` | string | no | New Gartner ID |
| `status` | `"active"` \| `"archived"` | no | New status |

**Returns:** Updated document object.

---

## delete_document

Permanently delete a document by UUID.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string (UUID) | yes | Document UUID to delete |

**Returns:** Confirmation message.

---

## Document object shape

```json
{
  "id": "uuid-v4",
  "title": "Magic Quadrant for Cloud Infrastructure",
  "authors": ["Jane Smith"],
  "publication_date": "2025-01-15",
  "category": "Magic Quadrant",
  "summary": "...",
  "tags": ["cloud", "IaaS"],
  "gartner_id": "G00123456",
  "status": "active",
  "created_at": "2025-01-20T10:00:00Z",
  "updated_at": "2025-01-20T10:00:00Z"
}
```
