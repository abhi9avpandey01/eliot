# Eliot Architecture

## Overview

Eliot is an AI Prompt Optimizer that enhances prompts before they are sent to Large Language Models (LLMs).

---

## Architecture

```
User
 │
 ▼
Popup UI
 │
 ▼
Content Script
 │
 ▼
Website Adapter
 │
 ▼
Prompt Pipeline
 │
 ├── Parser
 ├── Intent Detector
 ├── Context Analyzer
 ├── Token Analyzer
 │
 ▼
Optimization Engine
 │
 ├── Rule Engine
 ├── AI Engine
 │
 ▼
Formatter
 │
 ▼
Website Adapter
 │
 ▼
Updated Prompt
```

---

## Design Patterns

- Adapter Pattern
- Strategy Pattern
- Factory Pattern
- Pipeline Pattern

---

## Current Sprint

Sprint 0 - Project Setup
