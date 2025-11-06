---
description: >-
  Welcome to the Smart Search documentation and developer guide. This Gitbook
  provides comprehensive information about Smart Search's architecture and its
  components.
icon: torii-gate
---

# Introduction

#### What is Smart Search?

Smart Search is a unified search solution that simplifies how users find information across different data sources.\
Unlike traditional keyword-based search, Smart Search connects multiple systems — from web search to internal knowledge and third-party applications like Google Drive, Gmail, Google Calendar, and GitHub — into one consistent search experience.

It focuses on delivering relevant, structured, and easily retrievable results through a single text-based query interface.



#### Key Features

Smart Search provides a unified set of capabilities that enable seamless information retrieval across web and third-party sources.

* **Web Search Integration**
  * `get_web_search_results`: Retrieve summarized web search results for general queries.
  * `get_web_search_urls`: Return a structured list of relevant URLs based on search intent.
  * `get_web_page`: Fetch and extract content from a specific web page.
  * `get_web_page_snippets`: Retrieve key text snippets from web content.
  * `get_web_page_keypoints`: Generate concise key points from a given web page.
* **Third-Party Application Search**
  * `search_github`: Find repositories, issues, or code references in GitHub.
  * `search_google_calendar`: Retrieve events or meeting details from Google Calendar.
  * `search_google_drive`: Search files and documents within Google Drive.
  * `search_google_mail`: Locate emails and related content from Gmail.

Together, these capabilities allow Smart Search to serve as a centralized search layer that connects data from both public and private sources.



### Navigating this Documentation

This Gitbook is structured to provide a comprehensive understanding of Smart Search, including its architecture and its components.



### Get Started

API documentation can be accessed [here](https://search-docs.gdplabs.id/openapi)



