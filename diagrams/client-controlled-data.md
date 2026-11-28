# Original diagram — why hidden fields are not trusted

```mermaid
flowchart LR
    A[HTML form in browser] --> B[User can inspect or change fields]
    B --> C[HTTP request reaches server]
    C --> D{Does server verify identity and permission?}
    D -->|Yes| E[Use trusted session identity]
    D -->|No| F[Client may choose another owner ID]
```

A hidden input is hidden from the normal page view, not protected from the person using the browser.
