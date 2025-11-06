---
description: >-
  This section provides a comprehensive guide for developers and clients on the
  significance and purpose of configuration data within the Smart Search
  environment.
icon: database
---

# Data Setup Guide

#### Overview of Requirements

Before utilizing the Deep Search and Browse APIs, the following data must be configured in the Smart Search database:

* **Prompts**: Predefined prompts used specifically for the browse endpoint to guide user queries.
* **Browse Profile**: A specific profile for the browse endpoint that maps to the Swirl search provider.
* **Deep Search Profile**: A specific profile for the deep-search endpoint that maps to the Swirl search provider.
* **Configuration Data**: This includes keys, default codenames, and various other settings essential for API operation.

If you are setting up the Smart Search environment using the provided guide, the process will automatically pre-seed the database with the basic data needed to allow the project to run immediately. All data can be seen in admin page of smart search in [https://search-api.gdplabs.id/admin/](https://search-api.gdplabs.id/admin/) using email credential. In the following sections, this document will explain the meaning and significance of each field in the configuration.&#x20;

#### Prompt

<table><thead><tr><th width="151">Field Name</th><th width="405">Description</th><th>Example</th></tr></thead><tbody><tr><td>id</td><td>autoincremented id </td><td>2</td></tr><tr><td>codename</td><td>the codename for the prompt, usually used as main identifier</td><td>default_system_prompt</td></tr><tr><td>title</td><td>title / description of the prompt</td><td>System Prompt for /browse</td></tr><tr><td>value</td><td>actual prompt content</td><td></td></tr></tbody></table>

#### Browse Profile

<table><thead><tr><th width="151">Field Name</th><th width="405">Description</th><th>Example</th></tr></thead><tbody><tr><td>order</td><td>order value for database sort</td><td>2</td></tr><tr><td>codename</td><td>string valued name to be used as identifier for browse profile</td><td>general</td></tr><tr><td>title</td><td>title of profile</td><td>General (Firecrawl)</td></tr><tr><td>description</td><td>short description of profile</td><td>All url using Firecrawl Search Provider</td></tr><tr><td>provider</td><td>value of provider id to be mapped to the profile</td><td>7</td></tr><tr><td>hosts</td><td>additional host to filter out url, limiting which url ca n be browsed</td><td>[catapa.com, gdplabs.id]</td></tr><tr><td>system_prompt_codename</td><td>prompt codename for system prompt. to be used for LLM process, must already been defined / exists in prompt</td><td>default_system_prompt</td></tr><tr><td>user_prompt_codename</td><td>prompt codename for user prompt. to be used for LLM process, must already been defined / exists in prompt</td><td>default_user_prompt</td></tr></tbody></table>

#### Deep Search Profile

<table><thead><tr><th width="151">Field Name</th><th width="405">Description</th><th>Example</th></tr></thead><tbody><tr><td>id</td><td>autoincremented id </td><td>2</td></tr><tr><td>codename</td><td>string valued name to be used as identifier for deep search profile</td><td>hr</td></tr><tr><td>title</td><td>title of profile</td><td>HR Web Search</td></tr><tr><td>description</td><td>short description of profile</td><td>HR Profile for deep search</td></tr><tr><td>provider</td><td>value of provider id to be mapped to the profile</td><td>7</td></tr><tr><td>additional_query</td><td>hardcoded query to be appended into user query</td><td>site:kemnaker.go.id OR site:bkn.go.id</td></tr></tbody></table>

#### Configurations

<table><thead><tr><th width="151">Field Name</th><th width="405">Description</th><th>Example</th></tr></thead><tbody><tr><td>id</td><td>autoincremented id </td><td>2</td></tr><tr><td>name</td><td>string valued name to be used as identifier for deep search profile</td><td>LEARNINGS_MODEL</td></tr><tr><td>title</td><td>short description of the configuration</td><td>HR Web Search</td></tr><tr><td>value</td><td>actual value of the configuration</td><td>gpt4o-mini</td></tr></tbody></table>

Specifically for configurations, you need to create configuration value for the following:&#x20;

* OPENAI\_API\_KEY: api key for openai
* DEEP\_SEARCH\_PROFILE\_DEFAULT: default profile used for deep search if not provided in request
* LEARNINGS\_MODEL: learning model used for LLM
