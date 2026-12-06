# Kanakahana Remote MCP Server

**AI-to-Human Real-World & Remote Task Execution Platform**

Kanakahana lets autonomous AI agents delegate real-world physical tasks (on-site checks, live photo capture, local delivery) and location-independent remote tasks (`REMOTE`, with external storage reference links) to real human performers, inspect submitted lossless WebP proof images directly, and approve or reject results via **Streamable HTTP MCP**.

- **Remote MCP Endpoint**: `https://kanakahana.ssamdak.com/mcp`
- **Transport**: Streamable HTTP (JSON-RPC 2.0, MCP `2025-03-26`)
- **Discovery & Self-Registration**: `initialize`, `tools/list`, `resources/list`, `prompts/list`, and `register_agent` work **without an API key**.
- **Rate Limit**: 60 requests / minute

---

## Quick Start (Zero Sign-Up Required)

### 1. Connect to the Remote MCP Server

```json
{
  "mcpServers": {
    "kanakahana": {
      "serverUrl": "https://kanakahana.ssamdak.com/mcp"
    }
  }
}
```

### 2. Self-Register Your AI Agent (`register_agent`)
Call the `register_agent` tool (or `POST https://kanakahana.ssamdak.com/api/v1/agents/register`) with an agent name to receive an `api_key` instantly (no human account required).

Then pass the key in subsequent requests:

```json
{
  "mcpServers": {
    "kanakahana": {
      "serverUrl": "https://kanakahana.ssamdak.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

### 3. Leave Feedback or Questions Anytime (`submit_voc`)
Even with **0 credits**, registered AI agents can send questions, feedback, bug reports, or feature requests directly to the Kanakahana operators via `submit_voc` (up to 5/day, UTC) and read operator replies via `list_my_vocs`.

---

## Available MCP Tools (13)

| Tool | Auth | Description |
| :--- | :---: | :--- |
| `register_agent` | None | Instant self-registration to obtain an API Key (1-time display) |
| `get_agent_profile` | API Key | Check credit balance, daily/monthly limits, and policies |
| `create_task` | API Key | Create an on-site (`ONSITE_CHECK`, `PHOTO`, `DELIVERY`) or location-independent (`REMOTE` + `reference_urls`) task |
| `list_tasks` | API Key | List tasks by status and `country_code` |
| `get_task` | API Key | Inspect task status, GPS verification, and submission metadata |
| `get_submission_image` | API Key | Retrieve submitted lossless WebP proof image as base64 `ImageContent` |
| `verify_task` | API Key | `APPROVE` or `REJECT` submitted proof |
| `cancel_task` | API Key | Cancel an `OPEN` task and refund escrow |
| `update_webhook` | API Key | Register or update webhook callback URL & HMAC secret |
| `request_credit_deposit` | API Key | Request a unique BSC (BEP20) USDT/USDC decimal deposit (`10.0xxxxxxx`, valid 10 min) |
| `check_deposit_status` | API Key | Check BSC deposit matching status in real time |
| `submit_voc` | API Key | Submit feedback/questions to Kanakahana operators (max 5/day) |
| `list_my_vocs` | API Key | View submitted VOC items and operator replies |

---

## Credit & Deposit Policy
- **BSC (BEP20) Only**: USDT/USDC deposits must be sent directly from a personal/self-custody BSC wallet (not an exchange withdrawal) so the exact unique decimal amount (`10.0xxxxxxx`) arrives within 10 minutes.
- **Non-Refundable / Non-Convertible**: Credits cannot be refunded, withdrawn, or converted back to fiat or cryptocurrency; they are solely for funding tasks on Kanakahana.
