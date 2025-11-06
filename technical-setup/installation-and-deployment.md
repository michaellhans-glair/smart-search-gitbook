---
description: >-
  Smart Search can be deployed locally for full control and customization. This
  page provides step-by-step instructions to set up Smart Search on your local
  environment.
icon: terminal
---

# Installation & Deployment

### Prerequisites

Before starting, ensure you have the following installed on your system:

* [**Docker**](https://www.docker.com/) – for containerized services
* [**Google Cloud SDK**](https://cloud.google.com/sdk?hl=en) – used for integrations or local emulation
* [**Redis Server**](https://redis.io/) – required for task queue (Celery)
* [**Poetry**](https://python-poetry.org/) – for Python dependency management

***

### Installation Steps

Clone the [repository](https://github.com/GDP-ADMIN/smart-search/tree/dev/applications/smart-search-backend).

You have two main options for local setup:

#### 1. Quick Start with Local Script

You can quickly set up both **Swirl** and **Smart Search** together by running the following script:

```bash
./local-start.sh
```

> 📂 This script is located in:\
> `applications/smart-search-backend/`

Running this command will launch all required services using Docker, including Smart Search, Redis, and Postgres — ideal for local testing or development.

#### 2. Manual (Makefile) Setup

Alternatively, you can use the provided `Makefile` commands for finer control:

- **Install dependencies** (one time):
  ```bash
  make install
  ```

- **Run dependencies** (start required Docker containers: Postgres, Redis, etc.):
  ```bash
  make run-dependencies
  ```

- **Start Smart Search backend** (in another terminal):
  ```bash
  make run
  ```

> Using these Makefile commands allows you to manage dependencies and the backend individually, which can be helpful for development, debugging, or advanced customization.

Choose the approach that best suits your workflow.
