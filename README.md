# Automated Customer Support Ticket Classification System

A standalone, browser-based web application for automated ingestion, NLP preprocessing, probabilistic classification, priority scoring, and queue routing of customer support tickets. Designed to handle single-ticket demos as well as large-scale batch processing (100 to 10,000+ tickets) with zero default or pre-loaded data at startup.

## Features

- **Clean Empty Startup:** Initializes with zero sample tickets and zeroed KPIs—ready for fresh live testing.
- **Multi-Mode Ingestion:**
  - **Single Ticket:** Real-time classification with immediate pipeline tracing.
  - **Bulk Paste:** Multi-line paste with a live line counter for rapid batch testing.
  - **File Upload:** Drag-and-drop or browse support for `CSV`, `TSV`, `JSON`, and `JSONL` files with automatic column detection and manual column mapping.
- **Non-Blocking Chunked Processing:** Processes large batches in 250-item chunks using `requestAnimationFrame` with a live progress bar so the browser stays responsive.
- **Client-Side NLP & Classification Engine:**
  - Tokenization, stop-word removal, and stemming.
  - 5-class probability scoring: `billing`, `account_access`, `technical_bug`, `order_issue`, and `general`.
  - Rule-weighted priority prediction: `low`, `medium`, `high`, and `critical`.
- **Dynamic Routing & Escalation Gate:**
  - Adjustable **Confidence Escalation Threshold** slider.
  - Automatic `critical`-priority override rule that escalates urgent tickets to `human_triage_queue` regardless of confidence score.
  - Specialist destination queues: `billing_ops`, `iam_support`, `engineering_triage`, `fulfillment_ops`, and `general_support`.
- **Interactive Queue & Pipeline Trace:**
  - Clicking any ticket row loads its raw text, tokens, filtered terms, stems, 5-class probability distribution, priority, and routing decision in the **Live Classification Pipeline Trace** panel.
  - Status/category filters, configurable pagination (`25` to `250` rows/page), dark/light theme toggle, **Clear All**, and **CSV Export**.

## Queue Routing Architecture

| Predicted Category | Default Specialist Queue | Escalation Fallback |
| :--- | :--- | :--- |
| `billing` | `billing_ops` | `human_triage_queue` (if confidence less than threshold or priority = `critical`) |
| `account_access` | `iam_support` | `human_triage_queue` |
| `technical_bug` | `engineering_triage` | `human_triage_queue` |
| `order_issue` | `fulfillment_ops` | `human_triage_queue` |
| `general` | `general_support` | `human_triage_queue` |

## Quick Start

1. Clone this repository or download `index.html`.
2. Double-click `index.html` (or open it in Chrome, Edge, or Firefox).
3. No server, build step, or external dependencies are required.

## Sample Test Inputs

### Single Ticket
Two-factor authentication code is not working after I changed my phone

### Bulk Paste
Production checkout API is throwing 502 bad gateway for all users
Can you share invoice for my February renewal?
Strange glitch happened once when refreshing page

### File Upload (`tickets_sample.csv`)
ticket_id,ticket_text,customer_tier
T-101,Charged twice for my monthly subscription plan,pro
T-102,Dashboard charts do not load on Chrome browser,standard
T-103,Cannot log in to my account and reset link expired,enterprise
T-104,Database write timeout causing checkout 500 error,enterprise

## Future Scope

- Connect the UI to a **FastAPI + `joblib`** backend for serving trained `scikit-learn` / `nltk` pipelines.
- Add **SQLite** persistence for tickets, audit logs, and queue metrics.
- Support **human-in-the-loop overrides** to capture corrected labels for model retraining.
