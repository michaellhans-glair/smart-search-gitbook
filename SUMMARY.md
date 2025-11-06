# Table of contents

## Getting Started

* [Welcome to Smart Search](README.md)

***

* [Introduction](introduction.md)
* [Architecture](architecture.md)
* [Quick Start Guide](quick-start-guide.md)
* [Smart Search SDK](smart-search-sdk/README.md)
  * [v1](smart-search-sdk/v1/README.md)
    * [Get Authentication Emails](smart-search-sdk/v1/get-authentication-emails.md)
    * [Search](smart-search-sdk/v1/search.md)
    * [Deep Research](smart-search-sdk/v1/deep-research.md)
    * [Run Example](smart-search-sdk/v1/run-example.md)
  * [v2](smart-search-sdk/v2/README.md)
    * [Web Search](smart-search-sdk/v2/web-search.md)
    * [Connector Search](smart-search-sdk/v2/connector-search.md)
* [Smart Search MCP](smart-search-mcp.md)
* [Smart Search API](openapi/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: smartsearchbyurl
    ```

## Technical Setup

* [Installation & Deployment](technical-setup/installation-and-deployment.md)
* [Data Setup Guide](technical-setup/data-setup-guide.md)

## Authentication & Access Control

* [Authentication Flow](authentication-and-access-control/authentication-flow.md)
* [Authentication](authentication-and-access-control/authentication/README.md)
  * [Master Authentication](authentication-and-access-control/authentication/master-authentication.md)
  * [Client and User Creation](authentication-and-access-control/authentication/client-and-user-creation.md)
  * [Token Generation](authentication-and-access-control/authentication/token-generation.md)
  * [User Access for Staging/Production](authentication-and-access-control/authentication/user-access-for-staging-production.md)
  * [Security Considerations](authentication-and-access-control/authentication/security-considerations.md)
* [Admin Control Panel (AdminCP)](authentication-and-access-control/admin-control-panel-admincp/README.md)
  * [Client Management](authentication-and-access-control/admin-control-panel-admincp/client-management.md)
  * [User Management](authentication-and-access-control/admin-control-panel-admincp/user-management.md)
  * [Token Management](authentication-and-access-control/admin-control-panel-admincp/token-management.md)
