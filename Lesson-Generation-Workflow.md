# Lesson Generation Workflow

```mermaid
flowchart LR

A[Syllabus PDF]

A --> B[Extract Modules]

B --> C[Create Lesson Content]

C --> D[Generate Diagrams]

D --> E[Generate HTML]

E --> F[Test]

F --> G[Publish]

G --> H[GitHub]

H --> I[Website]
```