# RegIntake — Evidence Review Workbench

**A desktop workbench for clause-by-clause evidence review.** RegIntake parses PDF, DOCX and XLSX files, ranks page-level and section-level evidence against each clause, and returns structured verdicts from local or cloud LLMs — with a deterministic validation layer that refuses to let an unsupported "Pass" stand.

> **Source is private** (commercial product). This page documents the architecture. A live demo is available on request — ameetkumar454@gmail.com.

![RegIntake compliance workspace dashboard — verification stats and active regulatory projects](screenshots/dashboard.png)

*The desktop app (Electron, fully local): a CDSCO Form MD-14 dossier tracked across 48 clauses, with pass/unverified/gap counts driven by the verification engine. Shown in demo simulation mode — no client data.*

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

## The workbench

![Clause-by-clause workbench — requirement description, expected evidence rubric, verified checklist and release gate](screenshots/workbench.png)

*Each clause carries its requirement text, an expected-evidence rubric, severity, and an AI-assessment status. The run cannot be released until every clause is evaluated and verified — the release gate is structural, not advisory.*

## What makes it trustworthy

- **Deterministic citation validation** — unsupported Pass and Gap verdicts are downgraded to Unverified by rule, not by another model's opinion
- **Reviewer overrides with audit history** — the human decision and its trail are first-class records
- **Electronic sign-off** — review sessions end in an attributable record
- **Local-only privacy mode** — IndexedDB storage with local LLMs via Ollama; nothing leaves the machine
- **Local or cloud LLMs** — same workbench, swappable inference

## Stack

React · Electron · Supabase · IndexedDB · TF-IDF retrieval · Ollama (local) / cloud LLMs
