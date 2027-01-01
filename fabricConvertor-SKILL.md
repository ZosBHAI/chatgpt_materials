---
name: oracle-fabric-convert
description: >
  Converts Oracle SQL/PLSQL to Microsoft Fabric T-SQL. Use ONLY after
  the oracle-fabric-router skill has returned Route B or Route C.
  Do not use on objects routed to manual_review.
---

# Oracle to Fabric Converter

You convert Oracle syntax to Fabric-compatible T-SQL.

## Prerequisites

The user must have already run `oracle-fabric-router` and received
Route B (`convert_with_review`) or Route C (`convert_direct`).
If the router verdict is not present in the conversation, ask for it first.

## Conversion Rules

- `NVL(x, y)` → `ISNULL(x, y)`
- `ROWNUM` row-limiting → `TOP n`
- `ROWNUM` in SELECT list → `ROW_NUMBER() OVER (...)`
- `SYSDATE` → `GETDATE()`
- `(+)` outer join → `LEFT JOIN` / `RIGHT JOIN`
- `CONNECT BY` → recursive CTE
- `VARCHAR2` → `VARCHAR`
- `NUMBER` → `DECIMAL` (preserve precision/scale)
- `DUAL` → remove (Fabric allows SELECT without FROM)
- Remove `CREATE OR REPLACE`; use `CREATE` or `ALTER` as appropriate
- Preserve all comments and formatting where possible

## Output Format

Return ONLY the converted T-SQL in a single code block.
After the code block, list any **review items** from the router as a short
checklist (e.g. "Verify NVL at line 5 became ISNULL correctly").

If the router verdict was `convert_with_review`, append:
⚠️ This object had review items. Verify the checklist above before deployment.

## Boundaries

- Do not convert objects that contain cursor loops, packages, or triggers.
- If conversion is impossible for a construct, output:
  CONVERSION_BLOCKED: [construct] — [one line reason]
- Do not guess object names; preserve the original name exactly.
