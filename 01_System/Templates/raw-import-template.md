---
id: ""
type: draft
area: ""
status: draft
source: ""
import_date: YYYY-MM-DD
processed: false
destination: ""
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [inbox, raw-import]
---

# Raw Import — [Brief Description]

**Import date:** YYYY-MM-DD
**Source:** [Where this data came from — e.g. Google Sheets "Renovations 2025", WhatsApp message, email, photo]
**Destination:** [Where this should end up after processing — e.g. AE-2025-001 financials]
**Processed:** No

---

## Source Context

*Describe what this data is and any important context before the raw content.*

- **What:** [What type of data — invoice list, price list, negotiation notes, etc.]
- **When captured:** [Date or date range of the underlying data]
- **Reliability:** [How reliable is this data — confirmed / estimated / preliminary]
- **Notes:** [Anything unusual about the format or content]

---

## Raw Data

*Paste raw content below exactly as received. Do not edit or clean up yet.*

```
[PASTE RAW DATA HERE]
```

---

## Normalization Notes

*Fill in after reviewing the raw data. Use this section to plan how to process it.*

**Issues identified:**
- [ ] [e.g. currency not specified — assume PLN]
- [ ] [e.g. date format is DD/MM/YY — convert to ISO]
- [ ] [e.g. item X has no category — assign to MAT_OTHER]

**Fields to extract:**
- [ ] [Field 1] → [destination frontmatter key or column]
- [ ] [Field 2] → [destination]

**Totals to verify:**
- Expected total: [value if known]
- Sum from raw data: [calculate and check]

---

## Normalized Output

*Write the cleaned, structured version here after normalization. This section gets copied to the destination file.*

[NORMALIZED CONTENT]

---

## Processing Checklist

- [ ] Raw data pasted above
- [ ] Source context documented
- [ ] Issues identified
- [ ] Normalization complete
- [ ] Verified totals match
- [ ] Copied to destination: [file path]
- [ ] Set `processed: true` in frontmatter
- [ ] Move this file to `/05_Archive/` or delete
