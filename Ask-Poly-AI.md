## Request Flow

```mermaid
flowchart LR

Student --> AskPolyAI

AskPolyAI --> API

API --> Response

AskPolyAI --> Offline

Offline --> JSON

Offline --> Markdown

Offline --> LessonHTML
```