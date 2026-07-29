# RegIntake — Evidence Review Workbench

**A desktop workbench for clause-by-clause evidence review.** RegIntake parses PDF, DOCX and XLSX files, ranks page-level and section-level evidence against each clause, and returns structured verdicts from local or cloud LLMs — with a deterministic validation layer that refuses to let an unsupported "Pass" stand.

> **Source is private** (commercial product). This page documents the architecture. A live demo is available on request — ameetkumar454@gmail.com.

## Why it exists

Reviewing evidence against requirements or checklists is slow, and pure-LLM reviews are unauditable: the model says "Pass" and nobody can trace why. RegIntake makes the verdict *structured and challengeable* — every verdict carries its evidence, unsupported verdicts are automatically downgraded, and a human reviewer always has the last word.

## Architecture

```mermaid
flowchart LR
    A[PDF / DOCX / XLSX] --> B[Parser]
    B --> C[TF-IDF cosine ranking<br/>page and section level]
    C --> D[LLM clause review<br/>local or cloud]
    D --> E[Structured verdict:<br/>Pass / Gap / N.A.]
    E --> F[Deterministic citation validation]
    F -->|evidence supports verdict| G[Verdict stands]
    F -->|unsupported| H[Downgraded to Unverified]
    G --> I[Reviewer override + e-sign-off]
    H --> I
    I --> J[Audit history]
```

## What makes it trustworthy

- **Deterministic citation validation** — unsupported Pass and Gap verdicts are downgraded to Unverified by rule, not by another model's opinion
- **Reviewer overrides with audit history** — the human decision and its trail are first-class records
- **Electronic sign-off** — review sessions end in an attributable record
- **Local-only privacy mode** — IndexedDB storage with local LLMs via Ollama; nothing leaves the machine
- **Local or cloud LLMs** — same workbench, swappable inference

## Stack

React · Electron · Supabase · IndexedDB · TF-IDF retrieval · Ollama (local) / cloud LLMs
