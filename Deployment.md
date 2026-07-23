# Deployment

```mermaid
flowchart LR

Developer

Developer --> GitHub

GitHub --> Cloudflare

Cloudflare --> DDNS

DDNS --> Users
```