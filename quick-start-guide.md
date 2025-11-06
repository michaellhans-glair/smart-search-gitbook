---
description: >-
  This guide provides a straightforward usage instructions for the Smart Search
  project, enabling users to search internal knowledge or other searchable
  sources.
icon: play
---

# Quick Start Guide

***

### Quick Start Guide

#### Overview

You can interact with **Smart Search** in three different ways, depending on your integration needs:

1. **SDK** – Use the official Smart Search SDK for a ready-to-use Python interface.
2. **MCP** – Integrate Smart Search into any MCP-compatible system.
3. **API** – Access Smart Search directly via HTTP endpoints for maximum flexibility.

Before using any of these options, you must **authenticate** and obtain a valid **Smart Search Token**.\
This token is required for all SDK, MCP, and API requests.

***

#### 1. Authentication

Before making any request, generate a **Smart Search Token** by following the instructions in the 👉 [**Generate Access Token**](authentication-and-access-control/authentication/token-generation.md).\
Once obtained, store it securely and include it in the `Authorization` header of every request.

**Example:**

```bash
curl -X GET "https://search-api.gdplabs.id/api/v2/web-search?query=jakarta%20hari%20ini" \
--header 'Authorization: Bearer YOUR_SMART_SEARCH_TOKEN'
```

***

#### 2. Service Availability

Before using Smart Search, ensure that the service is running and accessible.

**Check Smart Search Service**

```bash
curl -X GET "https://search-api.gdplabs.id/health-check"
```

Expected response:

```json
{"message":"I'm alive"}
```

If you receive this response, Smart Search is available and ready for use.

***

#### 3. Choose Your Integration Method

**Option 1 — Use the SDK**

Use the **Smart Search SDK** to interact with Smart Search through Python.\
It supports all major capabilities, including:

* Web search (`get_web_search_results`, `get_web_page_keypoints`, etc.)
* Connector integrations (Google Drive, Gmail, Calendar, GitHub)

See full examples in the [Smart Search SDK](https://chatgpt.com/sdk/) section.

***

**Option 2 — Use MCP**

Use the **Smart Search MCP** integration to connect Smart Search with MCP-compatible systems.\
Each capability (web search, connector search, etc.) is exposed as a modular MCP tool.

See the [Smart Search MCP](https://chatgpt.com/mcp/) page for supported tools and configuration details.

***

**Option 3 — Use the API Directly**

You can also call Smart Search APIs directly via HTTP if you prefer a lightweight or language-agnostic setup.

**Example:**

```bash
curl -X GET "https://search-api.gdplabs.id/api/v2/web-search?query=smart%20search%20sdk" \
--header 'Authorization: Bearer YOUR_SMART_SEARCH_TOKEN'
```

This approach is ideal for quick integrations, custom dashboards, or system-to-system connections.

***

#### Summary

<table><thead><tr><th width="177">Integration Option</th><th>Description</th></tr></thead><tbody><tr><td><strong>SDK</strong></td><td>Ideal for developers integrating Smart Search in Python applications.</td></tr><tr><td><strong>MCP</strong></td><td>Ideal for agentic systems and MCP-compatible tools.</td></tr><tr><td><strong>API</strong></td><td>Ideal for direct, language-independent access via HTTP.</td></tr></tbody></table>

Before starting, ensure that:

1. The **Smart Search service** is operational (`/health-check` returns “I’m alive”).
2. You have a valid **Smart Search Token** for authentication.
