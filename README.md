# CSV Rescue — Offline CSV Cleaner & Duplicate Finder

Clean small CSV files without uploading them. Find duplicate rows, missing values and spreadsheet formula-like cells; preview your selected changes; download CSV, JSON or a summary report.

For freelancers, small businesses, researchers and people preparing annotation datasets. **No coding, account, paid service, AI API or installation required.**

**[Open CSV Rescue in your browser](https://mh1983-web.github.io/csv-rescue/)** — click **Try fictional sample** to begin. For offline use, follow the steps below.

## Start in one minute

1. On this repository, choose **Code → Download ZIP**.
2. Extract the ZIP. Double-click **index.html** to open it in Chrome, Edge, Firefox or Safari.
3. Click **Try fictional sample** to learn the workflow. Then use your own UTF-8 CSV or TSV file.
4. Click **Check data**, select changes, and click **Preview changes**.
5. Review the preview, tick the review box, and download a new copy.

The page works without internet after download. Your original file stays unchanged. No local server or command line is needed.

## What it does

| Problem | What CSV Rescue provides |
| --- | --- |
| Repeated customer or survey rows | Exact duplicate finder; optional removal keeps the first full row |
| Missing fields | Blank-cell counts by column and entirely blank row counts |
| Extra spaces | Optional trimming of data cells, before duplicate comparison |
| Different separators | Automatic detection or explicit comma, semicolon and tab choices |
| A file must be shared | Replace selected data columns with `[MASKED]` |
| Spreadsheet formulas in untrusted data | Detect risky prefixes; block CSV export or explicitly replace the values |
| CSV to JSON conversion | Export every value as a string, including leading zeros and large identifiers |
| Accountability for changes | Download counts and selected options as a JSON summary |

All data is handled in the page's memory. There are no external scripts, analytics, accounts, cookies, persistent browser storage or network requests from the application. A content security policy blocks connections. The hosting provider still receives ordinary page-load requests if you use a hosted copy; download the file and use it offline for sensitive work.

## Walk through the sample

The five fictional records contain one duplicate, one entirely blank row, missing cells, two cells with outside spaces, and a harmless `=1+1` formula example.

1. Click **Try fictional sample**: expect **5 data rows**, **1 duplicate row**, **5 blank cells** and **1 formula-like cell**.
2. Select trimming, blank-row removal and duplicate removal.
3. Select the `email` column for masking.
4. Change **CSV formula-like cells** to **Replace formula-like cells**.
5. Preview: expect **3 output rows**, **2 trimmed cells**, **1 blank row removed**, **1 duplicate removed**, **3 masked cells**, **1 formula-like cell replaced**.
6. Review the full exported copy before using it. Exporting does not certify that all sensitive information has been removed.

## Exact behavior and limits

- UTF-8 input only, up to **5 MiB**, **20,000 data rows**, and **100 columns**. This is a small-file utility, not a large-dataset pipeline.
- The first CSV record is the header. Nonblank, unique names are required, comparing trimmed names without letter case. Headers are not trimmed by the cleaning option.
- CSV supports quoted separators, escaped double quotes, multiline quoted cells, LF/CRLF and a UTF-8 BOM. Malformed quotes and uneven row widths produce an error rather than a guessed repair. Entirely empty physical records are treated as blank rows of the expected width.
- Automatic detection can be ambiguous or fail; choose the actual separator explicitly. Only comma, semicolon and tab are supported. CSV output always uses commas, quotes every field and uses CRLF record endings.
- Duplicate matching is **case-sensitive and uses every column**. Optional trim → remove blank rows → remove duplicates → mask columns → optional formula replacement happen in that order. First occurrences win. Masking can create new identical rows; the report counts those remaining duplicates.
- Masks replace all data cells in selected columns, including blank cells. They do not change the column names or find private details elsewhere.
- The email pattern is a basic signal that counts matching **cells**, not validated email addresses. No names, national identifiers, secrets, phone numbers or free-text personal details are comprehensively detected. **Masking is not anonymization.**
- Formula detection deliberately flags `=`, `+`, `-`, `@`, full-width equivalents, initial tab/line-break controls, and formulas following whitespace. Legitimate negative numbers and international phone numbers can be flagged.
- Formula-like cells in headers also count. Replacement changes the whole cell to `[FORMULA REMOVED]`. If header replacement would create duplicate names, export is refused until the original headers are renamed.
- No formula is evaluated. JSON preserves formula-like text as a string. CSV escaping alone is not a universal spreadsheet protection. Re-import and resave behavior varies between applications.
- Leading zeros are preserved in exported CSV text. Excel may still infer numbers or dates; use **Data → From Text/CSV** and import identifiers as text.
- The preview shows 20 rows. The report includes column names and counts, so treat sensitive column names accordingly. Closing/clearing the page does not delete files you downloaded.
- No semantic assessment, fuzzy deduplication, label quality scoring, legal certification, XLSX support or AI model training is included.

## How to test and contribute

Node.js 22 or 24 is needed only for development. The app itself needs only a modern browser.

```sh
node --test test.cjs
```

The tests exercise the **actual core script embedded in index.html**, including 150 deterministic randomized round trips. GitHub Actions runs the tests on Linux, macOS and Windows with Node 22 and 24. Tests do not claim complete browser compatibility or complete privacy detection.

Manual review checklist:

- Try the sample and verify the counts above.
- Confirm downloads require a preview and the review checkbox.
- Change an option after preview: downloads must lock until a new preview is reviewed.
- Leave `=1+1` unchanged: CSV must remain blocked; JSON must be available.
- Load a malformed quoted file: see a useful parsing error, with no stale download enabled.
- Use a narrow/mobile window and keyboard-only navigation.
- Click **Clear all**: data and previews disappear.

Contributions are welcome as issues or pull requests. Include **fictional minimal examples only**, expected behavior and actual behavior. Do not attach private datasets, credentials or employer/client materials. If reporting a security issue, describe it without posting real personal data or secrets.

## Why this project exists

Duplicate rows, fragile CSV imports and accidental spreadsheet formulas are practical data-handling problems. This project makes a focused set of checks accessible to people who do not code. It is independently implemented; the following references explain the problem area, not an endorsement of this tool:

- [Microsoft: filter unique values or remove duplicates](https://support.microsoft.com/en-us/excel/get-started/filter-for-unique-values-or-remove-duplicate-values)
- [Microsoft: import or export CSV and text files](https://support.microsoft.com/en-us/excel/get-started/import-or-export-text-txt-or-csv-files)
- [OWASP: CSV Injection](https://community.owasp.org/attacks/CSV_Injection)

Built by **Mohammad Muedul Haque**. MIT license.

## Explore related public projects

Choose by the task you want to practise. Each project documents its own prerequisites, evidence and limitations.

| Project | What you can do |
|---|---|
| [Learn Kali tools](https://github.com/MH1983-web/kali-linux-hands-on-labs) | 18 tool guides, 8 local labs and repeatable checks |
| [Analyse saved security evidence](https://github.com/MH1983-web/aidid-security-research-toolkit) | Offline Python SOC analysis and synthetic practice |
| [Practise Linux recovery](https://github.com/MH1983-web/aidid-linux-recovery-verifier) | Selected-file recovery, rollback and scoped verification |
| [Learn AI training freelance work](https://github.com/MH1983-web/ai-training-freelance-starter-kit) | Annotation, response evaluation and an offline workbook |
| [Study post-quantum cryptography](https://github.com/MH1983-web/pqc-tls-learning-lab) | A roadmap and experiment design; no invented measurements |
| [Fix Kali VM connectivity](https://github.com/MH1983-web/-kali-network-recovery-example-) | A Windows-host and VirtualBox diagnosis guide |
| [Plan a VirtualBox lab](https://github.com/MH1983-web/virtualbox-network-playbook) | Networking choices, snapshots and verification |

Found this useful? Star or share the project, and open an issue if a beginner step is unclear. Include the exact step, expected result and actual result using fictional data. Never post credentials, customer material or private repository content.
