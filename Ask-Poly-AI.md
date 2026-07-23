# Ask Poly AI

## Overview

Ask Poly AI is an AI assistant integrated into POLY PMNA.

---

## Features

- Answer student questions
- Explain concepts
- Search lesson notes
- Work with API
- Offline fallback

---

## Offline Knowledge Base

The system can search

- JSON files
- Markdown files
- Lesson HTML
- FAQ

when API is unavailable.

---
User Question
        │
        ▼
 Ask Poly AI
        │
 ┌──────┴──────┐
 │             │
API Online   API Offline
 │             │
 ▼             ▼
AI Model   Local Knowledge Base
                  │
      ┌───────────┼────────────┐
      ▼           ▼            ▼
   JSON      Markdown      HTML Lessons


## Future Plans

- Voice Support
- OCR
- Malayalam Support
- Image Understanding