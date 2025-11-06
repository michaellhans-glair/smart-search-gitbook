---
icon: lock
---

# Authentication Flow

Smart Search implements a secure and modular authentication system to manage access across clients, users, and environments.

The authentication documentation is divided into two main sections:

* [**Authentication** ](authentication/)– Covers the standard authentication process including client registration, user creation, token issuance, and access control logic.
* [**Admin Control Panel (AdminCP)**](admin-control-panel-admincp/) – Focuses on the administrative interface used to manage clients, users, and tokens via the Admin Control Panel.

Refer to the respective sections in the sidebar for detailed setup steps and best practices.

### &#x20;Authentication Flow Diagram

This diagram shows how a user obtains a token and accesses secured APIs:

```mermaid
flowchart TD
    A[Master User] --> B[POST /client - Create Client]
    A --> C[POST /user - Create User for fixed Client]
    C --> D[identifier + secret]
    E[External System or User] --> F[POST /token - Generate Token]
    F --> G[Bearer Token]
    G --> H[Access Secured API Endpoints]
```

***

### Entity Relationships

Visualize how clients, users, and tokens are structured:

```mermaid
graph TD
    Client[Client]
    Client --> User1[User: glchat_user]
    Client --> User2[User: catapa_user]
    Client --> User3[User: glair_user]

    User1 --> Token1A[Token 1]
    User1 --> Token1B[Token 2]

    User2 --> Token2A[Token 1]

    User3 --> Token3A[Token 1]
    User3 --> Token3B[Token 2]
```

* A **Client** can have multiple **Users**
* A **User** can have multiple active **Tokens**
* Only the **Master User** can create Clients and Users
