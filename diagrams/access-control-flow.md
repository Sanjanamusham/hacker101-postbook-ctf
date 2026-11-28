# Original diagram — server-side authorization

```mermaid
flowchart TD
    A[Browser sends request for a post] --> B[Server identifies logged-in user]
    B --> C[Server loads the requested post]
    C --> D{Is this user allowed to perform this action?}
    D -->|Yes| E[Read, edit, or delete the post]
    D -->|No| F[Reject the request]
```

The permission check must happen on the server for every read, update, and delete operation.
