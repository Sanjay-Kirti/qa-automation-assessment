# QA & Automation Developer — Skills Assessment
**Submitted by:** Sanjay Kirti  
**Date:** June 2, 2026

---

## Overview

This repository contains all deliverables for the Automation & QA Developer take-home assessment. The role focuses on keeping AI-built web apps running smoothly and building/maintaining automation workflows in n8n.

---

## Task 1 — Web App QA & Debug Report

**Target app:** [https://demo.realworld.show](https://demo.realworld.show) (Conduit — Angular RealWorld demo)

I manually tested the application across its main user flows — browsing, registration, login, and article interaction — using Chrome DevTools (Network tab, Console) and direct API inspection.

**5 bugs documented:**
| # | Bug | Severity |
|---|---|---|
| 1 | API routes return HTML instead of JSON — server proxy misconfigured | Critical |
| 2 | Registration fails silently — no feedback on error | Critical |
| 3 | Login form submits with empty fields — no client-side validation | High |
| 4 | "Your Feed" tab is blank with no empty-state message | Medium |
| 5 | Page title never updates on navigation | Medium |

**Root-cause analysis** is included for Bug #1 — the most critical issue.

📄 [Full Bug Report](task1/Task1_QA_Report_SanjayKirti.md)

---

## Task 2 — n8n API Integration Workflow

**Workflow:** HackerNews Top Stories Digest  
**Trigger:** Schedule (every 1 hour)  
**APIs used:** HackerNews Firebase API (two endpoints — top story IDs + item details)  
**Output:** Discord webhook

The workflow fetches the top 500 story IDs, slices the first 5, enriches each with full details (title, score, author, URL), sorts by score, then routes via an IF node:
- Score > 500 → 🔥 Hot Alert
- Score ≤ 500 → 📰 Normal Digest

Error handling: Continue On Fail on all HTTP nodes + Error Trigger fallback.

📄 [Workflow README](task2/README.md)  
📦 [Workflow JSON](task2/task2_workflow_SanjayKirti.json)  
🖼️ [Canvas Screenshot](task2/task2_canvas.png)  
🖼️ [Execution Screenshot](task2/task2_execution.png)

---

## Bonus Task — Uptime Monitor

**Workflow:** Uptime Monitor for demo.realworld.show  
**Trigger:** Schedule (every 5 minutes)  
**Logic:** Pings the site → analyzes HTTP response → alerts Discord only if genuinely unreachable (network error like `ECONNREFUSED` or `ETIMEDOUT`)

Designed to avoid false positives: JSON parse errors (expected since the site returns HTML) are treated as "site is up." Only true network failures trigger an alert.

📄 [Monitor README](bonus/README.md)  
📦 [Workflow JSON](bonus/Bonus_Workflow_SanjayKirti.json)  
🖼️ [Canvas Screenshot](bonus/bonus_canvas.png)  
🖼️ [Execution Screenshot](bonus/bonus_execution.png)

---

## Repository Structure

```
.
├── README.md
├── task1/
│   └── Task1_QA_Report_SanjayKirti.md
├── task2/
│   ├── README.md
│   ├── task2_workflow_SanjayKirti.json
│   ├── task2_canvas.png
│   └── task2_execution.png
└── bonus/
    ├── README.md
    ├── Bonus_Workflow_SanjayKirti.json
    ├── bonus_canvas.png
    └── bonus_execution.png
```
