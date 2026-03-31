# Review Feedback Format

## Template

```markdown
## Review Feedback for [DOCUMENT_NAME]

**Source**: [source file path]
**Translation**: [translation file path]
**Glossary**: [glossary file path]
**Reviewer**: [reviewer agent name]
**Date**: [date]

---

### Critical Issues (MUST fix before release)

These are errors that make the translation incorrect or unreliable.

1. [Location: Section X, Para Y / Table Z, Row N]
   **TYPE**: "problematic text in translation"
   — Source says: "对应原文"
   — Fix: "corrected translation"

### Major Issues (SHOULD fix)

These are errors that reduce quality but don't make the translation wrong.

1. [Location: Section X, Para Y]
   **TYPE**: "problematic text"
   — Issue: description of the problem
   — Fix: "suggested correction"

### Minor Issues (CONSIDER fixing)

These are style or register suggestions that would improve polish.

1. [Location: Section X, Para Y]
   **TYPE**: "current text"
   — Suggestion: "improved alternative"

---

### Statistics

| Metric | Value |
|--------|-------|
| Critical issues | N |
| Major issues | N |
| Minor issues | N |
| Fabricated content found | yes/no |
| Omitted content found | yes/no |
| Terminology compliance | N/M terms correct (X%) |
| Structure compliance | [N]/[N] tables match, [N] boundary violations |
| Overall assessment | pass / pass with fixes / fail |

---

### Issue Type Reference

Priority order (highest to lowest):

| Type | Severity | Description |
|------|----------|-------------|
| FABRICATION | Critical | Content in translation not present in source |
| OMISSION | Critical | Source content missing from translation |
| TERMINOLOGY | Major | Term doesn't match verified glossary |
| ACCURACY | Major | Numbers, dates, names don't match source |
| STRUCTURE | Critical | Layout deviates from source structure |
| REGISTER | Minor | Style/tone inappropriate for document type |
```

## Structure Comparison Table

The reviewer MUST include a Structure Comparison Table in every review. This table independently verifies the translator's structure-report.md against the lead's structure-manifest.md.

```markdown
### Structure Comparison Table

| Element | Source | Translation | Match? |
|---------|--------|-------------|--------|
| Table 1 rows | 5 | 5 | YES |
| Table 1 cols | 3 | 3 | YES |
| Table 2 rows | 8 | 8 | YES |
| Table 3 cell R2 (multi-item) | 10 items inside | 10 items inside | YES |
| Table 3 cell R2 (multi-item) | 10 items inside | 3 inside, 7 outside | NO |
| Free text "Dining" section | free text | converted to table | NO |

Any "NO" entry is a **CRITICAL** issue and must appear in the Critical Issues section.
```

## Example

```markdown
## Review Feedback for Program_konference_Varšava_2026.docx

**Source**: /tmp/translation-workspace/source.doc
**Translation**: /tmp/translation-workspace/first-pass.md
**Glossary**: /tmp/translation-workspace/terminology-glossary.json
**Reviewer**: reviewer
**Date**: 2026-03-31

---

### Critical Issues (MUST fix before release)

1. [Location: Page 2, Schedule Table, Row 5]
   **FABRICATION**: "Na výstavě se zúčastnilo přes 500 vystavovatelů z 30 zemí"
   — Source says: "W wystawie wzięło udział około 100 wystawców" (about 100 exhibitors)
   — Fix: "Na výstavě se zúčastnilo přibližně 100 vystavovatelů"

2. [Location: Page 3, Para 2]
   **OMISSION**: Source paragraph about registration fees is missing entirely
   — Source says: "Opłata rejestracyjna: 1 200 PLN (delegaci), 600 PLN (studenci)"
   — Fix: Add "Registrační poplatek: 1 200 PLN (delegáti), 600 PLN (studenti)"

### Major Issues (SHOULD fix)

1. [Location: Page 1, Header]
   **TERMINOLOGY**: "Ministerstvo zahraničních vztahů Polska"
   — Glossary specifies: "Ministerstwo Spraw Zagranicznych" → "Ministerstvo zahraničních věcí Polska" (high confidence)
   — Fix: Replace with glossary term

2. [Location: Page 2, Schedule Table, Row 3]
   **ACCURACY**: "16. března 2026"
   — Source says: "15 marca 2026"
   — Fix: "15. března 2026"

3. [Location: Throughout]
   **STRUCTURE**: Schedule table has 12 rows but source has 14 rows — 2 break rows were extracted as free text below the table
   — Fix: Move break rows back into the table

### Minor Issues (CONSIDER fixing)

1. [Location: Page 1, Welcome section]
   **REGISTER**: "Ahoj všichni, vítejte na konferenci!"
   — Suggestion: "Vážení hosté a delegáti, vítejte na mezinárodní konferenci"

---

### Statistics

| Metric | Value |
|--------|-------|
| Critical issues | 2 |
| Major issues | 3 |
| Minor issues | 1 |
| Fabricated content found | yes |
| Omitted content found | yes |
| Terminology compliance | 8/12 terms correct (67%) |
| Structure compliance | no (table row mismatch) |
| Overall assessment | pass with fixes |
```
