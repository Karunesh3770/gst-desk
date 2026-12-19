# GST desk: product document

| | |
|---|---|
| **Product** | GST desk: GST register reconciliation dashboard |
| **Owner** | [@Karunesh3770](https://github.com/Karunesh3770) |
| **Status** | v1 live: <https://gst-desk-woad.vercel.app> |
| **Code** | <https://github.com/Karunesh3770/gst-desk> |
| **Build prompts** | [PROMPT.md](PROMPT.md) (full text also in [section 11](#11-the-prompts-this-product-was-built-from)) |

---

## 1. Summary

GST accountants spend the first weeks of every month matching their own sales and purchase registers against GSTR-1 and GSTR-2B in Excel. It is slow, formula-heavy and error-prone, and the follow-up (chasing suppliers, asking other departments for files, tracking which return is ready to file) lives in email and memory.

GST desk replaces that with one dashboard: upload two registers, get every invoice classified as matched, mismatched, missing or duplicate, assign the exceptions to people, track each return from preparation to filing, and download a report. A plain-language prompt bar lets the accountant work the data without building filters.

---

## 2. Problem

| Pain today | Effect on the business |
|---|---|
| Registers arrive as scattered Excel/CSV files from different departments | Time lost collecting files; wrong or stale versions used |
| Matching is done with VLOOKUP/XLOOKUP on GSTIN + invoice number | Hours per return period; formulas break on formatting differences |
| Typos (invoice number formats, GSTIN errors, IGST vs CGST+SGST) look like missing invoices | False alarms, or real gaps missed |
| No owner for each unresolved mismatch | Exceptions are forgotten; input tax credit (ITC) lost |
| Filing status is tracked informally | Missed or late GSTR-1 / GSTR-3B filings, late fees |
| Reports are rebuilt by hand for reviewers | More manual work at the busiest time of the month |

---

## 3. Users

| Persona | Goal | What they need from GST desk |
|---|---|---|
| **GST accountant** (primary) | Reconcile and file on time with no ITC lost | Fast upload, reliable matching, clear reasons, exception list |
| **Tax manager / reviewer** | Know the filing is safe to submit | Summary numbers, filing status, PDF for sign-off |
| **Department contact** (Sales, Purchase, AP, Finance) | Hand over the right file with little back-and-forth | A clear request with period, due date and format |

---

## 4. Goals and success measures

| Goal | Measure | Target for v1 (proposed) |
|---|---|---|
| Cut manual reconciliation time | Time from receiving both registers to a reviewed mismatch list | Under 30 minutes per return period |
| Reduce data-entry errors | Mismatches found that a manual check missed; false "missing" flags caused by formatting | Formatting differences auto-matched, not flagged as missing |
| No exception left without an owner | Share of open exceptions with an owner | 100% before filing |
| No missed filings | Returns filed after due date | Zero |
| Less report preparation | Time to produce a reviewer-ready report | One click |

Targets are proposals to validate with users, not measured results.

---

## 5. Scope

### In scope for v1

| # | Feature | What it does | Business value |
|---|---|---|---|
| 1 | Centralised data upload | Upload purchase and sales registers, GSTR-1 or GSTR-2B in Excel/CSV; header row and columns detected automatically | Eliminates scattered files |
| 2 | Automated reconciliation | Matches on GSTIN + invoice number, then compares date, taxable value and GST within a ₹ tolerance; smart pass for invoice-number typos, GSTIN typos and tax-head swaps | Reduces manual matching |
| 3 | Mismatch identification | Every invoice shown as matched, mismatched, missing (either side) or duplicate, with the reason | Faster error detection |
| 4 | GST summary dashboard | Totals, matched share, GST on each side, net difference, ITC at risk, biggest gaps by party | Quick visibility |
| 5 | Exception management | Owner, status (Open, In progress, Resolved, Ignored) and note per unresolved invoice | Accountability |
| 6 | Downloadable reports | Excel workbook (summary + one sheet per result), PDF for sign-off, CSV copy | Less manual report preparation |
| 7 | Filing status tracker | GSTR-1, GSTR-3B and both reconciliations per period, with stages and due dates | Prevents missed activities |
| 8 | Department file requests | Raise, track and receive files from other departments; load them straight into reconciliation | Fewer chasers by email |
| 9 | Prompt-based processing | Plain-language instructions to filter, total, assign, update filings and raise requests; extraction of invoices from pasted text | Work the data without building filters |

### Out of scope for v1

- Direct connection to the GST portal or GSP/ASP APIs (files are downloaded and uploaded by the user)
- Filing returns from the dashboard
- Automatic email or chat notifications (the dashboard produces a note to copy)
- Multi-GSTIN or multi-entity consolidation in one view
- Quarterly (QRMP) due-date logic (dates are editable instead)

---

## 6. User stories and acceptance criteria

**Core story**
> As a GST accountant, I want to automate the extraction, consolidation and reconciliation of sales and purchase registers, so that I can reduce manual Excel operations, save time and minimize data-entry errors.

| # | Acceptance criterion | Status in v1 |
|---|---|---|
| AC1 | Users can upload sales and purchase registers in Excel or CSV | Done: .xlsx, .xls, .csv; title rows above the header are skipped |
| AC2 | Invoices are compared on GSTIN, invoice number, taxable value and GST amount without manual Excel formulas | Done: plus invoice date, with configurable tolerance |
| AC3 | A downloadable report highlights matched, unmatched, duplicate and mismatched invoices | Done: Excel and PDF |

**Supporting stories**

| As a… | I want to… | So that… |
|---|---|---|
| GST accountant | assign each unresolved mismatch to a person | nothing is forgotten before filing |
| GST accountant | ask for a register from another department with a due date | I get the right file on time |
| Tax manager | see each return's stage and due date | I know what is at risk this month |
| Tax manager | download a PDF of totals and open exceptions | I can review and sign off |
| GST accountant | type "show mismatches above ₹1,000" | I don't have to build filters |
| GST accountant | paste an invoice email and have the invoices extracted | I don't retype them |

---

## 7. How it works

1. **Collect**: upload both registers, or request them from a department and load the file it uploads.
2. **Reconcile**: exact match on GSTIN + invoice number; compare date, taxable value and GST; smart second pass for near-matches.
3. **Review**: overview numbers, then the mismatch table with a reason on every row.
4. **Act**: assign owners and track exceptions; move each return through Not started → Data collection → Preparation → Review → Filed.
5. **Report**: Excel or PDF for review and audit.

---

## 8. Release and environments

| Environment | URL | What works | Limits |
|---|---|---|---|
| **Public web (Vercel)** | <https://gst-desk-woad.vercel.app> | Upload, reconciliation, mismatches, exceptions, filing tracker, requests, Excel/PDF reports, keyword prompts | Tracking data is saved per browser (not shared between users); Claude-powered prompts and text extraction are unavailable |
| **claude.ai artifact** | Shared from claude.ai by the owner | Everything above, plus shared tracking between colleagues, file uploads on requests, and Claude-powered prompts | Users need access to the artifact in claude.ai |

Deployments are manual: `vercel deploy --prod --yes` from the project folder after pushing to GitHub.

---

## 9. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Unusual register layouts break column detection | Manual column mapping on every upload |
| False matches from the smart pass | Smart matches are shown as mismatched with the reason, never silently matched; smart mode can be switched off |
| Sensitive tax data on a public website | Files are processed in the browser and never sent to a server; nothing is stored server-side on the Vercel version |
| Tracking lost when a browser's data is cleared (Vercel version) | Use the claude.ai version for shared, persistent tracking; export reports regularly |
| Incorrect due dates for quarterly filers | Due dates are editable per activity |

---

## 10. Next steps (candidates)

1. Shared backend for the public version, so exceptions, filings and requests are shared across users outside claude.ai.
2. Prompt processing on the public version through the Anthropic API.
3. GSTR-2B JSON import, not only Excel.
4. Email or chat notifications for file requests and overdue filings.
5. Multi-GSTIN view for groups with several registrations.
6. Automatic deploys from GitHub to Vercel.

---

## 11. The prompts this product was built from

These are the requests given during the build, word for word apart from spelling. The prompts the dashboard itself sends to Claude are in [PROMPT.md](PROMPT.md#4-prompts-the-dashboard-sends-to-claude).

**Prompt 1: user story**

> User Story: As a GST accountant, I want to automate the extraction, consolidation and reconciliation of sales and purchase registers, so that I can reduce manual Excel operations, save time and minimize data-entry errors.
>
> Acceptance Criteria:
> 1. The system should allow users to upload sales and purchase registers in Excel or CSV formats.
> 2. The system should automatically compare invoices using GSTIN, invoice number, taxable value and GST amount without requiring manual Excel formulas.
> 3. The system should generate a downloadable reconciliation report highlighting matched, unmatched, duplicate and mismatched invoices.
>
> Make a dashboard that has prompt-based extraction and processing, and also a request feature that can request files from other departments related to GST filing.

**Prompt 2: proposed features**

> Make it a simple dashboard, very structured, with the features below, and also use prompt-based processing.
>
> | Feature | What it does | Business value |
> |---|---|---|
> | Centralised data upload | Upload purchase and sales registers in Excel/CSV | Eliminates scattered files |
> | Automated reconciliation | Automatically matches invoices using GSTIN, invoice number, date and tax amount | Reduces manual matching |
> | Mismatch identification | Highlights missing, duplicate and incorrect invoices | Faster error detection |
> | GST summary dashboard | Shows total invoices, matched invoices and mismatches | Provides quick visibility |
> | Exception management | Allows accountants to assign and track unresolved mismatches | Improves accountability |
> | Downloadable reports | Generates reconciliation reports in Excel/PDF | Reduces manual report preparation |
> | Filing status tracker | Tracks GST return preparation, review and filing status | Prevents missed activities |

**Prompt 3: release**

> Deploy this on Vercel so that I can share it.

> Convert the prompt into a markdown file and deploy this to my GitHub as well.

> Deploy to my GitHub with my prompt, project markdown from a product manager perspective.
