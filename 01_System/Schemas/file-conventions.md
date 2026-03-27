# marcOS — File and Folder Conventions

This document is the authoritative reference for all naming, ID, and structural conventions used in marcOS.

---

## Project ID Conventions

### Archway Estates

**Format:** `AE-YYYY-NNN`

| Segment | Meaning | Rules |
|---|---|---|
| `AE` | Area prefix | Always uppercase, always "AE" |
| `YYYY` | Year of acquisition | Four-digit year when the deal was initiated |
| `NNN` | Sequential number | Zero-padded to 3 digits, resets each year |

**Examples:**
- `AE-2025-001` — first property project opened in 2025
- `AE-2025-012` — twelfth property project opened in 2025
- `AE-2026-001` — first property project opened in 2026

### Archway Storeroom

**Format:** `AS-YYYY-NNN`

| Segment | Meaning | Rules |
|---|---|---|
| `AS` | Area prefix | Always uppercase, always "AS" |
| `YYYY` | Year of acquisition | Four-digit year when the batch was purchased |
| `NNN` | Sequential number | Zero-padded to 3 digits, resets each year |

**Examples:**
- `AS-2025-001` — first batch purchased in 2025
- `AS-2025-023` — twenty-third batch purchased in 2025

---

## File Naming Conventions

### General Rules

- Use lowercase for all file names
- Use hyphens (`-`) as word separators, never spaces or underscores
- Use `.md` extension for all documents
- Use `.csv` only for raw data exports (not primary records)
- Date-stamped files: `YYYY-MM-DD-description.md`

### Project Files

| File type | Naming pattern | Example |
|---|---|---|
| Project record | `[project-id].md` | `AE-2025-001.md` |
| Batch record | `[batch-id].md` | `AS-2025-001.md` |
| Weekly report | `YYYY-WNN-weekly.md` | `2025-W14-weekly.md` |
| Monthly report | `YYYY-MM-monthly.md` | `2025-04-monthly.md` |
| Quarterly report | `YYYY-QN-quarterly.md` | `2025-Q2-quarterly.md` |
| Analysis document | `YYYY-MM-DD-topic.md` | `2025-04-15-market-analysis.md` |
| Knowledge note | `topic-subtopic.md` | `renovation-bathroom-costs.md` |

### Dashboard Files

Dashboard files in `00_Dashboard/` are always named `index.md`.

### Template Files

Templates in `04_Templates/` use the prefix `TPL-`:
- `TPL-project-record.md`
- `TPL-batch-record.md`
- `TPL-weekly-report.md`
- `TPL-deal-analysis.md`

---

## Folder Naming Conventions

- Use `NN_FolderName` format where `NN` is a two-digit number for sort order
- Use PascalCase after the number prefix
- No spaces in folder names
- Area folders use hyphens: `Archway-Estates`, `Archway-Storeroom`

**Examples:**
- `00_Dashboard`
- `01_Projects`
- `05_Reference`

---

## File Placement Rules

| Content type | Correct location |
|---|---|
| Unprocessed notes or raw captures | `/00_Inbox/` |
| Project record (property) | `/02_Areas/Archway-Estates/01_Projects/[AE-YYYY-NNN]/` |
| Batch record (games) | `/02_Areas/Archway-Storeroom/01_Batches/` |
| Cross-project portfolio data | `/02_Areas/[Area]/02_Portfolio/` |
| Area-specific analysis | `/02_Areas/[Area]/03_Analysis/` |
| Knowledge/learnings | `/03_Knowledge/[domain]/` |
| Periodic reports | `/04_Reports/[Weekly|Monthly|Quarterly]/` |
| Completed/closed items | `/05_Archive/` |

---

## Version and Status Conventions

Files that have meaningful status should encode it in their frontmatter `status` field. Do not encode status in file names.

Allowed status values:

| Status | Meaning |
|---|---|
| `active` | Currently being worked on |
| `on-hold` | Paused, expected to resume |
| `closed` | Completed successfully |
| `cancelled` | Abandoned |
| `draft` | Work in progress, not final |
| `archived` | Moved to archive, read-only |

---

## Currency and Number Conventions

- All monetary values in PLN (Polish Zloty) unless noted
- Use integers for whole amounts: `450000` not `450,000` or `450.000`
- Use decimal point for fractions: `12.5` not `12,5`
- Percentages as decimals in frontmatter: `0.085` = 8.5%
- Percentages as formatted strings in body text: `8.5%`

---

## Language Convention

- All system files: English
- Project-specific notes and captured data: Polish or English (owner's preference)
- All frontmatter keys: English
- All frontmatter values that are proper names or addresses: original language
