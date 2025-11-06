# Get Authentication Emails

Retrieve a paginated list of authentication-related emails stored by Smart Search.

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

</details>

***

### Initialize the Auth Email Client

```python
from smartsearch.authentication_email.client import SmartSearchAuthEmailClient

client = SmartSearchAuthEmailClient(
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

Retrieve authentication emails with pagination options such as `page` and `items_per_page`.

```python
result = client.get_authentication_emails(
    page=1,
    items_per_page=10
)
```

**Parameters:**

<table><thead><tr><th width="180">Key</th><th width="150">Type</th><th>Description</th></tr></thead><tbody><tr><td><code>page</code></td><td>int</td><td>The page number of results to retrieve</td></tr><tr><td><code>items_per_page</code></td><td>int</td><td>The number of records per page</td></tr></tbody></table>

**Returns:**

A list of authentication email records for the specified page.

***

### Full Code Snippet

```python
from smartsearch.authentication_email.client import SmartSearchAuthEmailClient

client = SmartSearchAuthEmailClient(
    base_url=os.getenv("SMARTSEARCH_BASE_URL"),
    cache_manager=cache_manager
)
await client.authenticate(token=os.getenv("SMARTSEARCH_TOKEN"))

result = client.get_authentication_emails(page=1, items_per_page=10)
```
