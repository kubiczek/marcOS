# marcOS — Personal Business Operating System

marcOS is a local, file-based operating system for running two business areas:

- **Archway Estates** — acquisition, renovation, and resale of secondary-market apartments
- **Archway Storeroom** — buying and trading used video games

It is not software. It is a structured folder system, a set of Markdown documents, templates, and workflows that together create a consistent operating environment for business decisions.

---

## Core Philosophy

> Standardization beats memory. Structure beats effort.

marcOS prioritizes:
1. Consistent file naming and project IDs over ad-hoc naming
2. Frontmatter-enriched Markdown records over spreadsheets
3. Reusable templates over one-off documents
4. Comparative analysis across projects over isolated project views
5. Operational usefulness over theoretical completeness

---

## Folder Structure

```
marcOS/
├── 00_Inbox/              Raw captures, unprocessed notes, inbound items
├── 01_System/             OS-level configuration, templates, schemas, commands
│   ├── Prompts/           Reusable AI prompts and system behavior definitions
│   ├── Templates/         Master file templates (copy before use)
│   ├── Schemas/           Naming conventions, frontmatter standards, taxonomies
│   └── Command-Library/   Documented commands and workflows
├── 02_Areas/              Active business areas
│   ├── Archway-Estates/   Real estate investment operations
│   └── Archway-Storeroom/ Used games trading operations
├── 03_Knowledge/          Accumulated business knowledge by domain
│   ├── Finance/
│   ├── Negotiation/
│   ├── Renovation/
│   ├── Sales/
│   └── Operations/
├── 04_Reports/            Periodic business reports
│   ├── Weekly/
│   ├── Monthly/
│   └── Quarterly/
└── 05_Archive/            Completed projects, deprecated files
```

---

## Area Structure (Archway Estates)

```
Archway-Estates/
├── 00_Dashboard/          Live index of all active projects and KPIs
├── 01_Projects/           One folder per property project (ID: AE-YYYY-NNN)
├── 02_Portfolio/          Cross-project tables, benchmarks, comparisons
├── 03_Analysis/           Deal analysis, market research, scenario models
├── 04_Templates/          Property-specific templates (cloned per project)
└── 05_Reference/          Cost categories, KPI definitions, revenue types
```

## Area Structure (Archway Storeroom)

```
Archway-Storeroom/
├── 00_Dashboard/          Live overview of inventory, batches, P&L
├── 01_Batches/            Batch acquisition records (ID: AS-YYYY-NNN)
├── 02_Inventory/          Active listings and sold items log
├── 03_Analysis/           Profitability by platform, genre, batch
├── 04_Templates/          Storeroom-specific templates
└── 05_Reference/          Platform fees, title taxonomy, pricing guides
```

---

## How to Use marcOS Operationally

### Starting a new property project
1. Create folder `/02_Areas/Archway-Estates/01_Projects/AE-YYYY-NNN/`
2. Copy the project template from `/02_Areas/Archway-Estates/04_Templates/`
3. Fill in YAML frontmatter and initial acquisition data
4. Register the project in `/02_Areas/Archway-Estates/00_Dashboard/index.md`
5. Add a row to `/02_Areas/Archway-Estates/02_Portfolio/all-investments-table.md`

### Starting a new storeroom batch
1. Create file `/02_Areas/Archway-Storeroom/01_Batches/AS-YYYY-NNN.md`
2. Copy the batch template from `/02_Areas/Archway-Storeroom/04_Templates/`
3. Record all acquired titles and purchase prices
4. Update `/02_Areas/Archway-Storeroom/02_Inventory/active-listings.md`

### Capturing raw input
- Dump unprocessed ideas, notes, photos, or documents into `/00_Inbox/`
- Process inbox items during weekly review
- Move processed items to the correct area or archive

### Running a weekly review
- See command: `/review:weekly` in `/01_System/Command-Library/available-commands.md`

---

## Project ID Conventions

| Area | Format | Example |
|---|---|---|
| Archway Estates | `AE-YYYY-NNN` | `AE-2025-001` |
| Archway Storeroom | `AS-YYYY-NNN` | `AS-2025-001` |

NNN is a zero-padded sequential number per year, per area.

---

## Commands and Templates

Commands are documented workflows described in `/01_System/Command-Library/available-commands.md`. They are not automated scripts — they are human-executable procedures structured as checklists.

Templates live in two places:
- `/01_System/Templates/` — master templates, do not edit directly
- `/02_Areas/[Area]/04_Templates/` — area-specific templates, copy per use

---

## File Conventions

All conventions are defined in `/01_System/Schemas/file-conventions.md`.
All frontmatter standards are defined in `/01_System/Schemas/frontmatter-standard.md`.
