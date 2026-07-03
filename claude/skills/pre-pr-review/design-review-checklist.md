# Design Document Review Checklist

Applies **in addition to** the standard convention checks when the user provides a design document or spec.
Goal: verify that the implementation matches the spec — not just that the code is internally consistent.

## Step 1 — Obtain the spec

The spec may be provided in any of the following forms. Obtain and read it before reviewing.

| Source | How to read |
|---|---|
| Pasted into chat | Use the text directly as the source of truth |
| Local file (Markdown / PDF / text) | Read the file path provided |
| Local file (Excel `.xlsx`) | Convert the target sheet to CSV: `python3 -c "import pandas as pd; pd.read_excel('file.xlsx', sheet_name='Sheet1').to_csv('out.csv')"` — ask the user for the sheet name |
| Local file (PowerPoint `.pptx`) | Convert to PDF or images, then read — ask the user for the page/slide range |
| URL (Notion / Confluence) | Fetch with `WebFetch`. If authentication blocks access, ask the user to paste the relevant content |
| Figma URL | Cannot read directly — ask the user to share a screenshot of the relevant screen |
| Ticket (Jira / GitHub Issue) | Use `WebFetch` for the URL, or `gh issue view <number>` for GitHub Issues |

If the spec spans multiple sources or contains ambiguities, state clearly **which source was treated as the authority** in the report.

---

## Step 2 — Check against the spec

### 1. Spec fulfillment (missing implementation)

- Are all requirements, screens, features, and branches described in the spec implemented?
- Flag any unimplemented or partially implemented items with a quote or reference from the spec.

### 2. Spec deviation

- Does the implemented behavior differ from what the spec defines?
  - Button / action enabled and disabled conditions
  - Screen transition targets and back-navigation destinations
  - Initial values and default selections
  - Sort order, filter conditions, display priority

### 3. Out-of-scope implementation

- Are there screens, behaviors, or fields not described in the spec?
- If so, was this intentional? Flag for confirmation.

### 4. UI and screen spec

- Do the layout, displayed items, and copy match the spec?
- Are all states (loading / success / empty / error) displayed as defined in the spec?
- If a state is not defined in the spec, is the implementation's fallback reasonable?

### 5. Validation and error handling

- Do the input validation rules (required, length, format, range) match the spec?
- Does the error message copy match the spec exactly?
- Does the error behavior (retry, navigation, toast, etc.) match the spec?

### 6. Boundary values and error scenarios

- Does the implementation satisfy boundary values and exception patterns defined in the spec?
- Are specified abnormal scenarios handled: network failure, timeout, unauthorized access, etc.?

### 7. Terminology alignment

- Do screen names, field labels, state names, and status values match the spec's terminology?
- Do enum values and code values match the spec's definitions?

---

## Output

Spec-based findings are reported alongside the standard convention findings using the same severity:

| Severity | When |
|---|---|
| **要修正 / Cần sửa** | Unimplemented spec item, behavior that deviates from the spec |
| **検討 / Xem xét** | Ambiguous spec, reasonable deviation with no clear impact, out-of-scope addition needing confirmation |

Always quote or reference the relevant part of the spec when raising a finding.

Category label to use in the report: `仕様` / `Thiết kế`
