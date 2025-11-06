# Search

Smart Search SDK allows you to perform semantic, lexical, and vector-based queries on your connected data sources. This section covers both the current and deprecated search methods.

<details>

<summary>Initialization</summary>

### Environment Setup

Make sure your environment variables are configured correctly in the `.env` file:

Update your environment configuration file as shown below:

```plaintext
SMARTSEARCH_BASE_URL=<your-api-url>
SMARTSEARCH_TOKEN=<your-auth-token>
BOSA_TOKEN=<your-bosa-token>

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

</details>

***

### Initialize the Search Client

```python
from smartsearch.search.client import SmartSearchSearchClient

client = SmartSearchSearchClient(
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

**1.  Perform a Search (Recommended)**

Execute a query by specifying a `search_profile_name`, search string, and optional pagination parameters.

```python
result = client.search(
    SmartSearchKeyPointsRequest(
        query="Time Tracking Report",
        search_profile_names=["google_drive"],
        size=10
    )
)
```

**Parameters:**

<table><thead><tr><th width="191.5703125">Name</th><th width="150">Type</th><th>Description</th></tr></thead><tbody><tr><td><code>search_profile_names</code></td><td>string</td><td>data sources (current choices between <code>github</code>, <code>google_calendar</code>, <code>google_drive</code>, <code>google_mail</code>,  <code>general</code>)</td></tr><tr><td><code>query</code></td><td>string</td><td>The user's search input</td></tr><tr><td><code>size</code></td><td>int</td><td><em>(Optional)</em> Number of results to return</td></tr></tbody></table>

***

### Full Code Snippet

<details>

<summary>Search</summary>

```python
from smartsearch.search.client import SmartSearchSearchClient, SmartSearchKeyPointsRequest

client = SmartSearchSearchClient(
    base_url=os.getenv("SMARTSEARCH_BASE_URL"),
    cache_manager=cache_manager
)
await client.authenticate(token=os.getenv("SMARTSEARCH_TOKEN"))

request = SmartSearchKeyPointsRequest(
    query="Time Tracking Report",
    search_profile_names=["google_drive"],
    size=10
)

result = client.search(request)
```

</details>
