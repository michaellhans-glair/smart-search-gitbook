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

| Category                       | Function                   | Description                                                        |
|------------------------------- |--------------------------- |--------------------------------------------------------------------|
| **Web Search Integration**     | `get_web_search_results`   | Summarizes web search results for general queries.                  |
|                                | `get_web_search_urls`      | Provides a structured list of URLs relevant to your search.         |
|                                | `get_web_page`             | Fetches and extracts content from a specific web page.              |
|                                | `get_web_page_snippets`    | Retrieves key text snippets from web content.                       |
|                                | `get_web_page_keypoints`   | Generates concise key points from web pages.                        |
| **Third-Party App Search**     | `search_github`            | Finds repositories, issues, or code in GitHub.                      |
|                                | `search_google_calendar`   | Retrieves events or meeting details from Google Calendar.           |
|                                | `search_google_drive`      | Searches files and documents within Google Drive.                   |
|                                | `search_google_mail`       | Locates emails and related content from Gmail.                      |

Together, these capabilities allow Smart Search to serve as a centralized search layer that connects data from both public and private sources.



### Navigating this Documentation

This Gitbook is structured to provide a comprehensive understanding of Smart Search, including its architecture and its components.



### Get Started

API documentation can be accessed [here](https://search-docs.gdplabs.id/openapi)



