# AI-Powered Requirements Generator

> **Portfolio Prototype · 02** — Paste raw stakeholder notes, get a structured Business Requirements Document in seconds.

![Status](https://img.shields.io/badge/status-prototype-blue) ![Build](https://img.shields.io/badge/build-2026.06-green) ![Version](https://img.shields.io/badge/version-0.1-lightgrey)

---

## Overview

A single-page tool that transforms messy stakeholder meeting notes into a formatted **Business Requirements Document (BRD)** — complete with prioritized functional requirements, non-functional requirements, risk register, traceability matrix, and acceptance criteria.

Works fully offline using a built-in rule-based NLP engine, or switch to **Live AI Mode** to use the Claude API for more nuanced extraction.

---

## Demo

Open `index.html` directly in your browser — no build step, no server needed.

---

## Features

- **Automated entity extraction** — identifies stakeholders, goals, constraints, and risks from free-form notes
- **MoSCoW prioritization** — classifies requirements as Must Have / Should Have / Could Have
- **Structured BRD output** with 10 sections:
  - Executive Summary
  - Stakeholders
  - Scope (in / out)
  - Assumptions & Constraints
  - Functional Requirements
  - Non-Functional Requirements
  - Acceptance Criteria
  - Risks & Mitigations
  - Traceability Matrix
  - Glossary
- **Live AI Mode** — optional Claude API integration for generative drafting (API key stays in-browser memory only, never stored)
- **Export options** — copy as Markdown or Save as PDF (browser print)
- **Pipeline stepper** — visual progress indicator as each extraction stage completes

---

## How to Use

1. Open `index.html` in a browser
2. Paste stakeholder notes into the left panel (or click **Load sample notes** to try it)
3. Click **Generate BRD →**
4. Review the generated document on the right
5. Export via **Copy as Markdown** or **Save as PDF**

### Live AI Mode (optional)

Toggle **Live AI Mode** and enter your Claude API key (`sk-ant-api03-...`). Your key is held only in the current browser tab's memory — it is never saved, logged, or sent anywhere except directly to `api.anthropic.com`.

---

## Project Structure

```
ai-requirements-generator/
├── index.html                        # Main application (self-contained)
├── ai-requirements-generator-proto   # Prototype assets / notes
└── README.md
```

---

## Tech Stack

| Layer | Detail |
|---|---|
| UI | Vanilla HTML/CSS/JS — zero dependencies |
| Fonts | Space Grotesk, Fraunces, JetBrains Mono (Google Fonts) |
| NLP engine | Rule-based extraction (regex + paragraph heuristics) |
| AI engine | Anthropic Claude API (`claude-sonnet-4-6`) — optional |

---

## Limitations (v0.1 prototype)

- Rule-based engine works best with structured meeting notes; highly informal text may reduce extraction quality
- No persistent storage — refreshing the page clears the document
- Live AI Mode requires a valid Anthropic API key with sufficient quota
- Franchise-owned store locations and admin web portal are explicitly out of scope for v1

---

## Roadmap

- [ ] Referral bonus feature support
- [ ] Export to `.docx`
- [ ] Save / load sessions
- [ ] Admin web portal

---

## License

Portfolio prototype — not intended for production use.
