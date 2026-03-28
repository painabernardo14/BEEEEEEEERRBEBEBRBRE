```mermaid
    graph TD
        A[Client] -->|Sends request| B[Load Balancer]
        B --> C[Web Server]
        C --> D[Application Server]
        D --> E[Database]
        E --> D
        D --> C
        C --> B
```
