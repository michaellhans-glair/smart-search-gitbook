# Deep Research

Smart Search SDK supports advanced deep research using the **Sonar** and **Assafelovic** engines, with both **POST** and **WebSocket** interfaces. These methods allow asynchronous, long-form, or real-time research execution.

<details>

<summary>Initialization</summary>

### Environment Setup

Make sure your environment variables are configured correctly in the `.env` file:

Update your environment configuration file as shown below:

```plaintext
SMARTSEARCH_BASE_URL=<your-api-url>
SMARTSEARCH_TOKEN=<your-auth-token>

REDIS_HOST=<your-redis-host>
REDIS_PORT=<your-redis-port>
REDIS_PASSWORD=<your-redis-password>
REDIS_DB=<your-redis-db-index>
REDIS_TLS_ENABLED=<your-redis-tls-enabled>
```

These environment variables help establish the necessary configurations for using the Smart Search SDK features.

### Redis Cache Initialization

To enable response caching across the SDK clients, initialize the cache manager using environment variables:

```python
from gllm_datastore.cache_data_store.redis_cache_data_store import RedisCacheDataStore
import os

cache_manager = RedisCacheDataStore(
    host=os.getenv("REDIS_HOST", "localhost"),
    port=int(os.getenv("REDIS_PORT", 6379)),
    password=os.getenv("REDIS_PASSWORD", None),
    db=int(os.getenv("REDIS_DB", 0)),
    ssl=os.getenv("REDIS_TLS_ENABLED", "false").lower() == "true",
)
```

> ✅ Use this `cache_manager` instance when initializing all SmartSearch clients.

### Web Socket Initialization

Before using the **Web Socket Function**, ensure that you have initialized a `DummyWebSocket` or your own WebSocket implementation. The WebSocket is crucial for receiving real-time data from the engine. Here's an outline of what you need to do:

* **Initialize a WebSocket instance**: Create an instance of `DummyWebSocket` or your custom WebSocket class.
* **Pass the WebSocket to the research client**: When invoking the `deep_research` method, include this WebSocket instance in the `input_data`.

Here is the sample code for Dummy Web Socket. Ensure your web socket align with this structure.

```python
class DummyWebSocket:
    def __init__(self):
        self.sent_messages = []

    async def send(self, message):
        print(f"[DummyWebSocket] Sent: {message}")
        self.sent_messages.append(message)

    async def recv(self):
        print("[DummyWebSocket] Receiving dummy message...")
        return json.dumps(
            {
                "status": "success",
                "message": "This is a dummy response.",
                "data": {"query": "Simulated Deep Research Result"},
            }
        )

    async def close(self):
        print("[DummyWebSocket] Closed.")
```

</details>

***

### Initialize the Deep Research Client

```python
from smartsearch.deep_research.client import SmartSearchDeepResearchClient

client = SmartSearchDeepResearchClient(
    base_url=os.getenv("SMARTSEARCH_BASE_URL"),
    cache_manager=cache_manager
)
```

***

### Authenticate with Token

```python
await client.authenticate(token=os.getenv("SMARTSEARCH_TOKEN"))
```

> Must be called once before making any search requests.

***

### Usage

1. **Sonar Deep Research (POST)**

Perform deep research via the **Sonar** engine using a standard `POST` request.

```python
from smartsearch.deep_research.client import ResearchType

result = await client.deep_research(input_data={
    "type": ResearchType.POST_SONAR,
    "query": "Detailed Analysis"
})
```

**Parameters:**

| Key     | Type   | Description                      |
| ------- | ------ | -------------------------------- |
| `type`  | enum   | Use `ResearchType.POST_SONAR`    |
| `query` | string | The topic or question to analyze |

***

2. &#x20;**Sonar Deep Research (WebSocket)**

Enable real-time result streaming using **Sonar** via WebSocket.

```python
from smartsearch.deep_research.client import ResearchType
websocket = DummyWebSocket()

await client.deep_research(input_data={
    "type": ResearchType.WS_SONAR,
    "query": "Real-time Analysis",
    "websocket": websocket
})
```

**Parameters:**

| Key         | Type           | Description                           |
| ----------- | -------------- | ------------------------------------- |
| `type`      | enum           | Use `ResearchType.WS_SONAR`           |
| `query`     | string         | Query for research                    |
| `websocket` | DummyWebSocket | An async-compatible WebSocket handler |

***

3. **Assafelovic Deep Research (POST)**

Run in-depth analysis using the **Assafelovic** engine through `POST`.

```python
from smartsearch.deep_research.client import ResearchType

result = await client.deep_research(input_data={
    "type": ResearchType.POST_ASSAFELOVIC,
    "query": "In-depth Analysis"
})
```

**Parameters:**

| Key     | Type   | Description                         |
| ------- | ------ | ----------------------------------- |
| `type`  | enum   | Use `ResearchType.POST_ASSAFELOVIC` |
| `query` | string | Query or topic to be researched     |

***

4. **Assafelovic Deep Research (WebSocket)**

Use WebSocket to stream live responses from the **Assafelovic** engine.

```python
from smartsearch.deep_research.client import ResearchType
websocket = DummyWebSocket()

await client.deep_research(input_data={
    "type": ResearchType.WS_ASSAFELOVIC,
    "query": "Live Analysis",
    "websocket": websocket
})
```

**Parameters:**

<table><thead><tr><th width="249">Key</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>type</code></td><td>enum</td><td>Use <code>ResearchType.WS_ASSAFELOVIC</code></td></tr><tr><td><code>query</code></td><td>string</td><td>Research query</td></tr><tr><td><code>websocket</code></td><td>DummyWebSocket</td><td>WebSocket implementation to receive live results</td></tr></tbody></table>

***

### Full Code Snippet

<details>

<summary>Sonar Deep Research (POST)</summary>

```python
from smartsearch.deep_research.client import ResearchType, SmartSearchDeepResearchClient

client = SmartSearchDeepResearchClient(
    base_url=os.getenv("SMARTSEARCH_BASE_URL"),
    cache_manager=cache_manager
)
await client.authenticate(token=os.getenv("SMARTSEARCH_TOKEN"))

result = await client.deep_research(input_data={
    "type": ResearchType.POST_SONAR,
    "query": "Detailed Analysis"
})
```

</details>

<details>

<summary>Sonar Deep Research (WebSocket)</summary>

```python
from smartsearch.deep_research.client import ResearchType, SmartSearchDeepResearchClient

websocket = DummyWebSocket()

client = SmartSearchDeepResearchClient(
    base_url=os.getenv("SMARTSEARCH_BASE_URL"),
    cache_manager=cache_manager
)
await client.authenticate(token=os.getenv("SMARTSEARCH_TOKEN"))

await client.deep_research(input_data={
    "type": ResearchType.WS_SONAR,
    "query": "Real-time Analysis",
    "websocket": websocket
})
```

</details>

<details>

<summary>Assafelovic Deep Research (POST)</summary>

```python
from smartsearch.deep_research.client import ResearchType, SmartSearchDeepResearchClient

client = SmartSearchDeepResearchClient(
    base_url=os.getenv("SMARTSEARCH_BASE_URL"),
    cache_manager=cache_manager
)
await client.authenticate(token=os.getenv("SMARTSEARCH_TOKEN"))

result = await client.deep_research(input_data={
    "type": ResearchType.POST_ASSAFELOVIC,
    "query": "In-depth Analysis"
})
```

</details>

<details>

<summary>Assafelovic Deep Research (WebSocket)</summary>

```python
from smartsearch.deep_research.client import ResearchType, SmartSearchDeepResearchClient

websocket = DummyWebSocket()

client = SmartSearchDeepResearchClient(
    base_url=os.getenv("SMARTSEARCH_BASE_URL"),
    cache_manager=cache_manager
)
await client.authenticate(token=os.getenv("SMARTSEARCH_TOKEN"))

await client.deep_research(input_data={
    "type": ResearchType.WS_ASSAFELOVIC,
    "query": "Live Analysis",
    "websocket": websocket
})
```

</details>
