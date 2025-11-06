# Connector Search

The **Connector** capability lets Smart Search access third-party data sources such as **Google Drive**, **Google Mail**, **Google Calendar**, and **GitHub**.\
It enables searching, connecting, and disconnecting these integrations from your application through a single, consistent interface.

***

### Setup

Define the following environment variables:

```bash
SMARTSEARCH_BASE_URL=<your-smartsearch-api-base-url>
SMARTSEARCH_TOKEN=<your-smartsearch-auth-token>
BOSA_TOKEN=<optional-bosa-token>
```

Then in your Python environment:

```python
from dotenv import load_dotenv
load_dotenv()

from smart_search_sdk.connector.client import ConnectorClient

client = ConnectorClient(base_url=os.getenv("SMARTSEARCH_BASE_URL"))
await client.authenticate(token=os.getenv("SMARTSEARCH_TOKEN"))
```

***

### BOSA Token Authentication

Connector access requires a **BOSA token** for secure authorization.

You have **two options**:

1. **Use the BOSA Token provided by Smart Search**
   * This token is handled automatically based on the authentication used in Smart Search.
   * You can simply omit the `BOSA_TOKEN` environment variable.
2. **Bring your own BOSA Token**
   * If you generate and pass your own token, it **must be created using the same registered Client BOSA API Key** that Smart Search recognizes for that user.
   * If the key differs, Smart Search will reject connector authentication.

> ⚠️ **Important:**
>
> * The only registered Client BOSA API Key currently recognized by Smart Search is **GLChat**.
> * The BOSA API Key used in Smart Search is the same as the one registered for GLChat.
> * Therefore, if you bring your own token, ensure it was generated under the GLChat BOSA API Key; otherwise connector calls will fail.

Example:

```python
bosa_token = os.getenv("BOSA_TOKEN", "")  # Leave empty to use Smart Search’s token
```

***

### 1.  Connector Search

Performs a search across a specific connector (e.g., Google Drive, Gmail, Calendar, GitHub).

```python
from smart_search_sdk.connector.models import ConnectorRequest, AppName

request = ConnectorRequest(query="Find all Smart Search emails")

result = client.search_connector(
    app_name=AppName.GOOGLE_CALENDAR,
    bosa_token=os.getenv("BOSA_TOKEN", ""),
    request=request,
)

print(json.dumps(result, indent=4))
```

| Parameter    | Type      | Description                                                             |
| ------------ | --------- | ----------------------------------------------------------------------- |
| `query`      | `str`     | The search query text.                                                  |
| `app_name`   | `AppName` | Target connector (e.g., `AppName.GOOGLE_MAIL`, `AppName.GOOGLE_DRIVE`). |
| `bosa_token` | `str`     | Optional; omit to use Smart Search’s managed token.                     |

***

### 2.  Connector Connect

Starts a connection (OAuth or similar) to a third-party app.

```python
from smart_search_sdk.connector.models import ConnectorConnectRequest, AppName

request = ConnectorConnectRequest(
    callback_url="https://search-api.gdplabs.id/health-check"
)

result = client.connect_connector(
    app_name=AppName.GOOGLE_CALENDAR,
    bosa_token=os.getenv("BOSA_TOKEN", ""),
    request=request,
)

print(json.dumps(result, indent=4))
```

| Parameter      | Type      | Description                                |
| -------------- | --------- | ------------------------------------------ |
| `callback_url` | `str`     | URL to receive the authorization callback. |
| `app_name`     | `AppName` | The connector to connect.                  |
| `bosa_token`   | `str`     | Optional; token for authorization.         |

***

### 3.  Connector Disconnect

Disconnects a connector previously linked to Smart Search.

```python
from smart_search_sdk.connector.models import AppName

result = client.disconnect_connector(
    app_name=AppName.GOOGLE_CALENDAR,
    bosa_token=os.getenv("BOSA_TOKEN", "")
)

print(json.dumps(result, indent=4))
```

| Parameter    | Type      | Description                                    |
| ------------ | --------- | ---------------------------------------------- |
| `app_name`   | `AppName` | The connector to disconnect.                   |
| `bosa_token` | `str`     | Optional; token for authenticated disconnects. |

***

### Full Example

```python
import os, json, asyncio
from dotenv import load_dotenv
from smart_search_sdk.connector.client import ConnectorClient
from smart_search_sdk.connector.models import (
    ConnectorRequest, ConnectorConnectRequest, AppName
)

load_dotenv()

async def main():
    client = ConnectorClient(base_url=os.getenv("SMARTSEARCH_BASE_URL"))
    await client.authenticate(token=os.getenv("SMARTSEARCH_TOKEN"))
    bosa_token = os.getenv("BOSA_TOKEN", "")

    # Search
    req = ConnectorRequest(query="Find all Smart Search emails")
    search = client.search_connector(AppName.GOOGLE_CALENDAR, bosa_token, req)
    print(json.dumps(search, indent=4))

    # Connect
    connect_req = ConnectorConnectRequest(callback_url="https://search-api.gdplabs.id/health-check")
    connect = client.connect_connector(AppName.GOOGLE_CALENDAR, bosa_token, connect_req)
    print(json.dumps(connect, indent=4))

    # Disconnect
    disconnect = client.disconnect_connector(AppName.GOOGLE_CALENDAR, bosa_token)
    print(json.dumps(disconnect, indent=4))

asyncio.run(main())
```

***

### Supported Connectors

| App             | Enum                      | Description                                     |
| --------------- | ------------------------- | ----------------------------------------------- |
| Google Drive    | `AppName.GOOGLE_DRIVE`    | Search and manage files in Drive.               |
| Google Mail     | `AppName.GOOGLE_MAIL`     | Search messages and attachments in Gmail.       |
| Google Calendar | `AppName.GOOGLE_CALENDAR` | Search calendar events and schedules.           |
| GitHub          | `AppName.GITHUB`          | Search repositories, issues, and pull requests. |
