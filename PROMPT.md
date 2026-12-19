# GST desk: build prompt

This file records the prompts used to build the GST reconciliation dashboard, in the order they were given, followed by the prompts the dashboard itself sends to Claude.

---

## 1. User story

> As a GST accountant, I want to automate the extraction, consolidation and reconciliation of sales and purchase registers, so that I can reduce manual Excel operations, save time and minimize data-entry errors.

### Acceptance criteria

1. The system should allow users to upload sales and purchase registers in Excel or CSV formats.
2. The system should automatically compare invoices using GSTIN, invoice number, taxable value and GST amount without requiring manual Excel formulas.
3. The system should generate a downloadable reconciliation report highlighting matched, unmatched, duplicate and mismatched invoices.

### Request

> Make a dashboard that has prompt-based extraction and processing, and also a request feature that can request files from other departments related to GST filing.

---

## 2. Proposed dashboard features

> Make it a simple dashboard, very structured, with the features below, and also use prompt-based processing.

| Feature | What it does | Business value |
|---|---|---|
| Centralised data upload | Upload purchase and sales registers in Excel/CSV | Eliminates scattered files |
| Automated reconciliation | Automatically matches invoices using GSTIN, invoice number, date and tax amount | Reduces manual matching |
| Mismatch identification | Highlights missing, duplicate and incorrect invoices | Faster error detection |
| GST summary dashboard | Shows total invoices, matched invoices and mismatches | Provides quick visibility |
| Exception management | Allows accountants to assign and track unresolved mismatches | Improves accountability |
| Downloadable reports | Generates reconciliation reports in Excel/PDF | Reduces manual report preparation |
| Filing status tracker | Tracks GST return preparation, review and filing status | Prevents missed activities |

---

## 3. How each requirement is met

| Requirement | Where in the dashboard |
|---|---|
| Upload Excel or CSV registers | **2. Upload & reconcile**: drag-and-drop for each side; header row and columns detected automatically, with manual override |
| Match on GSTIN, invoice number, date, taxable value, GST | Exact key on GSTIN + invoice number, then date, taxable value and GST compared within a ₹ tolerance; smart pass catches invoice-number typos, GSTIN typos and IGST vs CGST+SGST swaps |
| Matched / mismatched / missing / duplicate | **3. Mismatches**: one row per invoice with a plain-language reason |
| GST summary | **1. Overview**: invoice counts, GST on each side, net difference, ITC at risk |
| Exception management | **4. Exceptions**: owner, status (Open, In progress, Resolved, Ignored) and note per unresolved invoice |
| Excel/PDF reports | **7. Reports**: Excel workbook with one sheet per result, PDF summary with open exceptions, CSV copy |
| Filing status | **5. Filing tracker**: GSTR-1, GSTR-3B and both reconciliations per period, with stages Not started → Data collection → Preparation → Review → Filed |
| File requests to departments | **6. File requests**: raise, track, receive an upload and load it straight into reconciliation |
| Prompt-based processing | Prompt bar on every section; prompt-based extraction of invoices from pasted text in section 2 |

---

## 4. Prompts the dashboard sends to Claude

These run only in the claude.ai version, where the page can call Claude. The Vercel version falls back to keyword matching.

### 4.1 Assistant prompt (prompt bar)

Sent with every instruction typed in the prompt bar. Values in `{braces}` are filled in from the current data.

```text
You are the assistant inside a GST compliance dashboard used by an Indian GST accountant.
Sections: overview, upload, results (mismatch table), exceptions (owner + status per
unresolved invoice), filing (return activities with stages Not started > Data collection >
Preparation > Review > Filed), requests (file requests to other departments), reports.

Reconciliation: "{left register}" (left, side A) vs "{right register}" (right, side B),
matched on GSTIN + invoice number, then date, taxable value and GST within ₹{tolerance}.
Statuses: matched, mismatch, onlyA, onlyB, duplicate; "unmatched" means onlyA+onlyB.
Exception statuses: Open, In progress, Resolved, Ignored.

Selected return period: {period}. Today: {date}. Current user: {name}.
Counts: {counts}. GST left ₹{gstA}, right ₹{gstB}, value differences ₹{diff}.

Use tools for every fact and every change; never guess numbers. To show invoices, call
show_in_table. For assignment requests, call update_exceptions with a filter. Resolve
relative dates (e.g. "by Friday") against today. Reply in plain text, no markdown, at most
110 words, amounts in ₹ with Indian grouping, and say exactly what you changed.

Instruction: {what the user typed}
```

Tools Claude can call from the page:

| Tool | What it does |
|---|---|
| `query_invoices` | Counts, totals and up to 25 invoices matching a filter |
| `group_by_party` | Top 15 parties by GST at stake |
| `show_in_table` | Filters the Mismatches table and opens it |
| `set_settings` | Changes tolerance, smart matching or date checking and re-runs |
| `update_exceptions` | Assigns owner, status or note to every matching exception |
| `get_filing_status` | Reads the filing tracker for the period |
| `update_filing` | Changes stage, owner, due date, ARN or notes of one filing activity |
| `create_request` | Raises a file request to a department |
| `list_requests` | Lists file requests and their status |
| `go_to` | Opens a section of the dashboard |

### 4.2 Extraction prompt (pasted text → invoices)

```text
Extract every GST invoice from the text below. Return ONLY a JSON array; each item:
{"gstin": string (15-char GSTIN of the supplier/customer or ""), "party": string,
 "invoice_no": string, "invoice_date": "YYYY-MM-DD" or "", "taxable_value": number,
 "igst": number, "cgst": number, "sgst": number, "cess": number}.
Numbers without commas. If only total GST is given: IGST if it says IGST or the state codes
differ, else half CGST and half SGST. Never invent invoices; return [] if none.

TEXT:
{pasted text}
```

### 4.3 Example instructions

- Show mismatches where GST differs by more than ₹1,000
- Assign all missing-in-2B invoices to Priya
- Which suppliers have the most ITC at risk?
- Mark GSTR-1 as in review, owner Rahul
- What is still pending before filing GSTR-3B?
- Request the purchase register from Accounts payable by Friday
