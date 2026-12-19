# GST desk

A single-page dashboard for GST accountants to reconcile sales and purchase registers against each other or against GSTR-1 / GSTR-2B, track exceptions and filings, and download reports.

**Live:** https://gst-desk-woad.vercel.app

**Docs:** [PRODUCT.md](PRODUCT.md) (product document: problem, users, goals, scope, risks, roadmap and the original prompts) · [PROMPT.md](PROMPT.md) (requirements and the prompts the dashboard sends to Claude)

## Sections

1. **Overview**: invoice counts, GST summary, filing status, open exceptions, biggest GST gaps
2. **Upload & reconcile**: Excel or CSV upload for both registers, automatic column detection
3. **Mismatches**: every invoice with its result and the reason
4. **Exceptions**: assign an owner and track each unresolved invoice
5. **Filing tracker**: GSTR-1, GSTR-3B and reconciliation stages per period
6. **File requests**: ask other departments for files and load them straight in
7. **Reports**: Excel workbook, PDF summary, CSV copy

Matching uses GSTIN + invoice number, then compares invoice date, taxable value and GST within a tolerance you set. A smart pass catches invoice-number and GSTIN typos and IGST vs CGST+SGST swaps.

## How it runs

- Plain HTML, CSS and JavaScript in `index.html`; no build step.
- Libraries from cdnjs: [SheetJS](https://sheetjs.com/) 0.18.5 for Excel, [jsPDF](https://github.com/parallax/jsPDF) 2.5.1 and jsPDF-AutoTable 3.8.2 for PDF.
- Uploaded registers are processed in the browser and never sent to a server.
- On a normal web host, exceptions, filing stages and requests are saved in the browser's local storage, and the prompt bar uses keyword matching.
- Opened as a claude.ai artifact, the same page shares that data between users and the prompt bar and text extraction use Claude. See [PROMPT.md](PROMPT.md) for the requirements and the prompts used.

## Run locally

Open `index.html` in a browser, or serve the folder:

```powershell
npx serve .
```

## Deploy

```powershell
vercel deploy --prod --yes
```

Sample data in the dashboard is generated and fictional.
