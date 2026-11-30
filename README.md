# Medical Company System

**Egyptian medical-distribution ERP-lite** — FastAPI + PostgreSQL + Vanilla JS PWA. Arabic/English RTL. Built for ElsebaeyPharma.

---

## What this actually is

A production-grade demo of a medical distribution system. Real invoices, real stock movements, real AR ledger — but with a safety gate that prevents posting in demo mode (`POSTING_ENABLED=false`). You can draft invoices, see the numbers recalculate server-side, browse inventory, check customer balances, and print A4/A5/A6 layouts. Everything talks to a real PostgreSQL database through a real FastAPI backend.

No mocks. No fake data layer. The demo runs against the same code that would run in production — just with the posting gate closed.

---

## Architecture

![System Architecture](docs/architecture.html)

<details>
<summary>Open architecture diagram (opens in browser)</summary>

[View full interactive diagram →](docs/architecture.html)

</details>

**Layer breakdown:**

| Layer | Stack | Key decisions |
|-------|-------|---------------|
| **Client** | Vanilla JS PWA | No build step. RTL toggle. Palette search (⌘K). Service worker. Lighthouse 100/100/100 |
| **API** | FastAPI + Python 3.14 | Routers own commit/rollback. Services own no commits. JWT (HttpOnly) + RBAC |
| **Data** | PostgreSQL 16 | 20 Alembic migrations. Constraints: non-negative stock, AR consistency. Full audit log |
| **Infra** | Docker Compose | Disposable-DB test runner. Config/workbook SHA-256 verification. Quarantined medical_dms |

---

## Screenshots

### Desktop

| Login | Dashboard | Invoice Draft |
|-------|-----------|---------------|
| ![Login](docs/evidence/invoice-cycle/browser_test_20261019/desktop_01_login_done.png) | ![Dashboard](docs/evidence/invoice-cycle/browser_test_20261019/desktop_02_customers.png) | ![Invoice](docs/evidence/invoice-cycle/browser_test_20261019/desktop_06_invoice.png) |

| Inventory | AR Balances | Print Preview |
|-----------|-------------|---------------|
| ![Inventory](docs/evidence/invoice-cycle/browser_test_20261019/desktop_04_inventory.png) | ![Balances](docs/evidence/invoice-cycle/browser_test_20261019/desktop_05_balances.png) | ![Print](docs/evidence/invoice-cycle/browser_test_20261019/desktop_07_print.png) |

### Mobile

| Login | Customers | Invoice |
|-------|-----------|---------|
| ![Mobile Login](docs/evidence/invoice-cycle/browser_test_20261019/mobile_01_login_done.png) | ![Mobile Customers](docs/evidence/invoice-cycle/browser_test_20261019/mobile_02_customers.png) | ![Mobile Invoice](docs/evidence/invoice-cycle/browser_test_20261019/mobile_06_invoice.png) |

| Inventory | Balances | Print (Emulated) |
|-----------|----------|------------------|
| ![Mobile Inventory](docs/evidence/invoice-cycle/browser_test_20261019/mobile_04_inventory.png) | ![Mobile Balances](docs/evidence/invoice-cycle/browser_test_20261019/mobile_05_balances.png) | ![Mobile Print](docs/evidence/invoice-cycle/browser_test_20261019/mobile_08_print_emulated.png) |

### Workflow (Invoice Draft → Save → List → Print)

![Step 1](docs/evidence/invoice-cycle/browser_test_20261019/wf_01_login.png)
![Step 2](docs/evidence/invoice-cycle/browser_test_20261019/wf_02_draft_filled.png)
![Step 3](docs/evidence/invoice-cycle/browser_test_20261019/wf_03_saved.png)
![Step 4](docs/evidence/invoice-cycle/browser_test_20261019/wf_04_invoicelist.png)
![Step 5](docs/evidence/invoice-cycle/browser_test_20261019/wf_05_balances.png)
![Step 6](docs/evidence/invoice-cycle/browser_test_20261019/wf_06_inventory.png)
![Step 7](docs/evidence/invoice-cycle/browser_test_20261019/wf_07_print_emulated.png)

---

## Quick Start

```bash
# Clone and enter
git clone https://github.com/Eli-Mira/erp-medical-dms.git
cd erp-medical-dms

# Spin up (PostgreSQL + FastAPI)
docker compose up -d

# Wait for health check, then open
# http://localhost:8000/app/
```

**Demo credentials:**
- `demo_owner` / `Demo-2026` — full access
- `demo_rep` / `Demo-2026` — branch-scoped sales rep
- `demo_finance` / `Demo-2026` — finance/AR only
- `demo_view` / `Demo-2026` — read-only

All accounts are 100% demo. No real data.

---

## What works in the demo

- **Invoice drafting** — customer → auto-branch → warehouse → line items (qty, discount, VAT). Server recalculates totals. Save as DRAFT (no stock/AR impact — verified).
- **Posting gate** — `POST /invoices/{id}/post` returns **HTTP 409** with `POSTING_ENABLED=false`. Safety gate, not a bug.
- **Inventory** — 6 opening balances across 2 warehouses, 2690 units total. Draft saves don't touch these numbers.
- **AR ledger** — 1910 / 750 / 640.70 / 0.00 from opening entries + invoices − receipts. Drafts don't change it.
- **Receipts** — Two demo receipts: DEMO-RCPT-001 (cash 500) and DEMO-RCPT-002 (check 300). Gate prevents new receipts in demo.
- **Private accounts** — Isolated schema, RBAC-gated. Only `finance` role sees them.
- **Palette search** — ⌘K opens command palette anywhere. Mobile drawer fallback.
- **Print layouts** — A4, A5, A6 preview with Arabic/English toggle.
- **PWA** — Installable, offline-capable, tested on Chrome/Edge/Firefox.

---

## Evidence & Verification

This isn't a "trust me" repo. Every claim has receipts:

- **`docs/evidence/`** — Append-only browser test screenshots (desktop + mobile + workflow)
- **`verify_invoice_cycle.py`** — Disposable-DB integration test. Spins up fresh PostgreSQL, runs full invoice→stock→AR cycle, asserts constraints, tears down.
- **`SOURCE_HASHES.txt`** — SHA-256 of source Excel workbooks. Config drift = caught.
- **`docs/architecture.html`** — Interactive architecture diagram (this file, open in browser)
- **`docs/demo-flow.svg`** — Annotated demo walkthrough

Run the verification yourself:

```bash
python verify_invoice_cycle.py
# Should exit 0 with: "Invoice cycle verified: draft → save → stock/AR unchanged"
```

---

## Project Status

| Area | Status | Notes |
|------|--------|-------|
| Core invoice cycle | ✅ Verified | Draft, save, stock/AR invariants hold |
| Inventory & batches | ✅ Verified | 24 batches, 4 products, non-negative stock |
| AR & receipts | ✅ Verified | Ledger balances match openings + txns |
| Private accounts | ✅ Verified | RBAC isolation, audit log |
| PWA / mobile | ✅ Verified | Lighthouse 100/100/100, install tested |
| Print layouts | ✅ Verified | A4/A5/A6, RTL support |
| CI / tests | ✅ Passing | Disposable DB, config hash check |
| Production gate | 🔒 Closed | `POSTING_ENABLED=false`, medical_dms quarantined |

**Branch:** `integration/erp-i1-20261026` (feature branch — no merge to main)

---

## Why this exists

ElsebaeyPharma needed a distribution ERP that speaks Arabic, runs on their infrastructure, and doesn't cost a fortune in licenses. This is the working prototype that proved the stack — FastAPI + PostgreSQL + Vanilla PWA — can handle real Egyptian medical distribution workflows: batch tracking, expiry management, branch-scoped reps, VAT calculations, check/cash receipts, and an audit trail that satisfies regulators.

The demo is the proof. The architecture is the blueprint. The evidence folder is the receipt.

---

## License

Proprietary — ElsebaeyPharma internal use. Demo code is viewable for evaluation only.

---

*Built by Eli (Elijah) · Egypt (UTC+3) · FastAPI + PostgreSQL + Vanilla JS · 2026*