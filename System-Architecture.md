# System Architecture

## Overall Architecture

```mermaid
flowchart TD

A[User]

A --> B[POLY PMNA Website]

B --> C[Revision 2026]

B --> D[Revision 2021]

B --> E[Revision 2015]

B --> F[Daily Quiz]

B --> G[Ask Poly AI]

B --> H[Engineering Tools]

G --> I[OpenAI API]

G --> J[Offline Knowledge Base]

J --> K[JSON Files]

J --> L[Lesson HTML]

J --> M[FAQs]
```