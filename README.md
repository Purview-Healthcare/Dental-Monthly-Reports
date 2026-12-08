# Dental Monthly Reports

Single-page, browser-only app that builds the monthly EV reports for:

- **Alpha Dental** — Monthly
- **Brambleton** — Monthly and Urgent
- **Great Falls** — Monthly and Urgent

Open `index.html` (or the GitHub Pages site), drop in the raw `.xlsx` files, tick the reports you want and click **Build reports**.
All processing happens in the browser; no file is uploaded anywhere. Do not commit raw or generated reports — they contain patient data.

## Two apps in one site
| Page | Who it is for | What it does |
|---|---|---|
| `index.html` | **Client** | Builds the monthly / urgent EV reports and the daily appointment sheets that go to the client. |
| `internal.html` | **Internal** | Production vs target, verifier performance, QA scores, sampling plan and data issues. Never sent out. |

Each page links to the other in its header. Both run entirely in the browser; no file is uploaded.

### Internal dashboard — how to use
The dashboard has two sections, switched at the top right: **Production** and **QA**.

**Production**
1. **Upload Production** — drop the daily production / appointment sheets (several at once is fine).
2. **Targets & Settings** — set the daily target per verifier before reading the dashboard.
3. **Production Dashboard** — production against target and verifier performance.
4. **Daily & Conso** — the row-by-row detail behind those numbers.
5. **Sampling Plan** — the rows to audit next, and the sample % per verifier.
6. **Data Issues** — anything that could not be read or matched.

**QA**
1. **Upload QA** — the audit file(s): one sheet with a Verifier column, or one sheet per verifier.
2. **QA Dashboard** — scores by verifier and auditor, and who is short on sample.
3. **QA Detail** — every audited row. **QA Issues** — rows a supervisor needs to correct.
4. **QA Settings** — supervisor email, minimum sample % and saved column layouts.

## Rules applied
- Notes drive Form Type: terminated / no active plan → Terminated + Not Eligible; patient or plan not found, no benefits, out of network → N/A.
- One Short Form / Full Form per patient + insurance per month; repeats become Recently Verified.
- Uniform styling on every cell (Aptos Narrow 11, thin borders, centred), canonical casing for Form Type / Status / Patient Type.
- Rows that need a human look (missing dates, unclear notes, etc.) are listed under **Needs review**.

## Development
`index.html` is generated: `src/app.src.html` + ExcelJS (inlined so the app works offline).
Run `npm i exceljs && node src/build.js` from the repo root (adjust paths in `build.js`).

## Decisions
- **Terminated but Eligible (Alpha Dental):** the app does not change the Status. The row is listed under **Needs review** so a person reads the notes. Ticking *force Not Eligible* in the app overrides this.
- **Nothing is deleted:** every row in the raw file appears in the report. Placeholder-looking names (digits in the name) are kept and flagged under **Needs review**.

## Daily appointments tab
Adds each patient's subscriber name and insurance details to the appointment list.
Drop the patient-details export and one or more appointment reports (CSV or Excel); the app tells them apart by their columns.
Each appointment file gets its own download (Excel or CSV) with Subscriber Name, Primary Insurance Carrier, Insurance State,
Eligibility Verified Status and a Match column added after the patient's name.
Matching is by first + last name and appointment date, then name only, then phone or email with first name. Unmatched rows are kept and marked.
