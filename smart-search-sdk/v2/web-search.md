# Web Search

The **Web Search** module enables you to perform searches across the web, retrieve URLs, fetch page content, and extract structured insights such as snippets or keypoints.\
It provides a unified interface for integrating external search and content retrieval into your application.

***

### Setup

Before using the Web Search SDK, ensure the following environment variables are configured:

```bash
export SMARTSEARCH_BASE_URL="https://your-smartsearch-endpoint"
export SMARTSEARCH_TOKEN="your-access-token"
```

Install the SDK and dependencies:

```bash
pip install smart-search-sdk
```

Initialize the client:

```python
import asyncio
import json
import os

from smart_search_sdk.web.client import WebSearchClient
from smart_search_sdk.web.models import (
    GetWebSearchResultsRequest,
    GetWebSearchUrlsRequest,
    GetWebPageRequest,
    GetWebPageSnippetsRequest,
    GetWebSearchKeypointsRequest,
)

client = WebSearchClient(base_url=os.getenv("SMARTSEARCH_BASE_URL"))
await client.authenticate(token=os.getenv("SMARTSEARCH_TOKEN"))
```

***

### 1. Perform a Basic Web Search

Retrieve search results containing snippets, keypoints, or summaries from the web.

```python
request = GetWebSearchResultsRequest(
    query="What is cloud computing?",
    result_type="snippets",
    size=5
)
result = client.search_web(request)
print(json.dumps(result, indent=4))
```

#### Parameters

| Parameter     | Type  | Description                                                                                                                                                                                    |
| ------------- | ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `query`       | `str` | The text query to search for.                                                                                                                                                                  |
| `result_type` | `str` | Type of output format. Supported values: • `"snippets"` – short excerpts from web pages.• `"keypoints"` – summarized highlights from results.• `"summary"` – condensed summary across sources. |
| `size`        | `int` | Number of results to return.                                                                                                                                                                   |

***

### 2. Retrieve Web Search Keypoints

Extract summarized keypoints directly from top web search results.

```python
request = GetWebSearchResultsRequest(
    query="Python programming best practices",
    result_type="keypoints",
    size=3
)
result = client.search_web(request)
print(json.dumps(result, indent=4))
```

#### Parameters

Same as above — `result_type` can be set to `"keypoints"` to focus on summarized insights instead of raw snippets.

***

### 3. Get Web Search URLs

Return a list of URLs that match the given query.

```python
request = GetWebSearchUrlsRequest(
    query="Python programming tutorials",
    size=5
)
result = client.search_web_urls(request)
print(json.dumps(result, indent=4))
```

#### Parameters

| Parameter | Type  | Description                   |
| --------- | ----- | ----------------------------- |
| `query`   | `str` | The text query to search for. |
| `size`    | `int` | Number of URLs to return.     |

***

### 4. Fetch a Web Page

Retrieve the content of a specific web page, either as raw HTML or structured text.

```python
request = GetWebPageRequest(
    source="https://docs.python.org/3/tutorial/",
    return_html=False
)
result = client.fetch_web_page(request)
print(json.dumps(result, indent=4))
```

#### Parameters

| Parameter     | Type   | Description                                                                |
| ------------- | ------ | -------------------------------------------------------------------------- |
| `source`      | `str`  | The URL of the web page to fetch.                                          |
| `return_html` | `bool` | Whether to return the page as raw HTML (`True`) or cleaned text (`False`). |

***

### 5. Extract Snippets from a Web Page

Extract relevant text snippets from a single web page based on a query.

```python
request = GetWebPageSnippetsRequest(
    query="Python tutorial",
    source="https://docs.python.org/3/tutorial/",
    size=3,
    snippet_style="paragraph"
)
result = client.get_web_page_snippets(request)
print(json.dumps(result, indent=4))
```

#### Parameters

| Parameter       | Type  | Description                                                                                                                                                                         |
| --------------- | ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `query`         | `str` | The text to match against the web page content.                                                                                                                                     |
| `source`        | `str` | The URL of the web page.                                                                                                                                                            |
| `size`          | `int` | Number of snippets to extract.                                                                                                                                                      |
| `snippet_style` | `str` | Style of snippet extraction. Supported values: • `"paragraph"` – extracts full paragraphs containing the match.• `"sentence"` – extracts individual sentences related to the query. |

***

### 6. Extract Keypoints from a Web Page

Generate key points summarizing the content of a given web page.

```python
request = GetWebSearchKeypointsRequest(
    query="Python programming concepts",
    source="https://docs.python.org/3/tutorial/",
    size=3
)
result = client.get_web_page_keypoints(request)
print(json.dumps(result, indent=4))
```

#### Parameters

| Parameter | Type  | Description                               |
| --------- | ----- | ----------------------------------------- |
| `query`   | `str` | The focus topic for extracting keypoints. |
| `source`  | `str` | The web page URL to analyze.              |
| `size`    | `int` | Number of keypoints to return.            |

***

### Summary

| Capability               | Method                            | Description                                                          |
| ------------------------ | --------------------------------- | -------------------------------------------------------------------- |
| `get_web_search_results` | `client.search_web()`             | Perform a web search and retrieve snippets, keypoints, or summaries. |
| `get_web_search_urls`    | `client.search_web_urls()`        | Retrieve a list of relevant web URLs.                                |
| `get_web_page`           | `client.fetch_web_page()`         | Fetch the full content of a web page.                                |
| `get_web_page_snippets`  | `client.get_web_page_snippets()`  | Extract snippets from a specific web page.                           |
| `get_web_page_keypoints` | `client.get_web_page_keypoints()` | Generate keypoints summarizing a web page.                           |

***

### Full Code Snippet

<details>

<summary>Search</summary>

```python
import os
import json
import asyncio
from smartsearch_sdk import (
    WebSearchClient,
    GetWebSearchResultsRequest,
    GetWebSearchUrlsRequest,
    GetWebPageRequest,
    GetWebPageSnippetsRequest,
    GetWebSearchKeypointsRequest
)

async def main():
    client = WebSearchClient(base_url=os.getenv("SMARTSEARCH_BASE_URL"))
    await client.authenticate(token=os.getenv("SMARTSEARCH_TOKEN"))

    # 1. Web Search (Snippets)
    request = GetWebSearchResultsRequest(
        query="What is cloud computing?",
        result_type="snippets",
        size=5
    )
    result = client.search_web(request)
    print("=== Web Search (Snippets) ===")
    print(json.dumps(result, indent=4))

    # 2. Web Search (Keypoints)
    request = GetWebSearchResultsRequest(
        query="Python programming best practices",
        result_type="keypoints",
        size=3
    )
    result = client.search_web(request)
    print("\n=== Web Search (Keypoints) ===")
    print(json.dumps(result, indent=4))

    # 3. Web Search URLs
    request = GetWebSearchUrlsRequest(
        query="Python programming tutorials",
        size=5
    )
    result = client.search_web_urls(request)
    print("\n=== Web Search URLs ===")
    print(json.dumps(result, indent=4))

    # 4. Fetch Web Page
    request = GetWebPageRequest(
        source="https://docs.python.org/3/tutorial/",
        return_html=False
    )
    result = client.fetch_web_page(request)
    print("\n=== Fetch Web Page ===")
    print(json.dumps(result, indent=4))

    # 5. Web Page Snippets
    request = GetWebPageSnippetsRequest(
        query="Python tutorial",
        source="https://docs.python.org/3/tutorial/",
        size=3,
        snippet_style="paragraph"
    )
    result = client.get_web_page_snippets(request)
    print("\n=== Web Page Snippets ===")
    print(json.dumps(result, indent=4))

    # 6. Web Page Keypoints
    request = GetWebSearchKeypointsRequest(
        query="Python programming concepts",
        source="https://docs.python.org/3/tutorial/",
        size=3
    )
    result = client.get_web_page_keypoints(request)
    print("\n=== Web Page Keypoints ===")
    print(json.dumps(result, indent=4))

asyncio.run(main())
```

</details>
