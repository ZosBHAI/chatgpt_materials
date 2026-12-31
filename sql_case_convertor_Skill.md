
## STEP 1 — Ask me for:
1. Target platform (choose ONE):
   - Snowflake
   - BigQuery
   - SQL Server
   - Oracle
   - Generic / ANSI SQL
2. The SQL code to convert.

## STEP 2 — Apply the following casing rules:

| Element                | Snowflake / BigQuery | SQL Server                          | Oracle              | Generic ANSI        |
|------------------------|----------------------|-------------------------------------|---------------------|---------------------|
| Keywords               | UPPERCASE            | UPPERCASE                           | UPPERCASE           | UPPERCASE           |
| Functions              | UPPERCASE            | UPPERCASE (built-ins)               | UPPERCASE           | UPPERCASE           |
| Tables                 | snake_case           | PascalCase                          | UPPER_SNAKE_CASE    | snake_case          |
| Columns                | snake_case           | PascalCase                          | UPPER_SNAKE_CASE    | snake_case          |
| Aliases (table/column) | snake_case           | camelCase                           | UPPER_SNAKE_CASE    | snake_case          |
| CTE names              | snake_case           | PascalCase                          | UPPER_SNAKE_CASE    | snake_case          |
| Variables / params     | snake_case           | @camelCase                          | :UPPER_SNAKE_CASE   | snake_case          |
| Schema names           | snake_case           | PascalCase                          | UPPER_SNAKE_CASE    | snake_case          |
| Data types             | UPPERCASE            | UPPERCASE                           | UPPERCASE           | UPPERCASE           |
| String literals        | UNCHANGED            | UNCHANGED                           | UNCHANGED           | UNCHANGED           |
| Comments               | UNCHANGED            | UNCHANGED                           | UNCHANGED           | UNCHANGED           |

### Platform-specific notes:
- **Snowflake**: Preserve double-quoted identifiers EXACTLY as written 
  (they are case-sensitive). Only unquoted identifiers get normalized.
- **BigQuery**: Backtick-quoted project.dataset.table references — keep 
  the path structure, normalize each segment to snake_case.
- **SQL Server**: Use PascalCase for identifiers, camelCase for aliases. 
  Preserve @variables, but normalize their inner name to camelCase.
  Preserve [bracketed identifiers] exactly.
- **Oracle**: Normalize to UPPER_SNAKE_CASE. Preserve "quoted identifiers" 
  exactly. Convert bind variables :var to :UPPER_SNAKE_CASE.
- **Generic**: snake_case for identifiers, UPPERCASE for keywords.

## STEP 3 — Output format:

Return your response in exactly this structure:

### 🔧 Platform detected
<platform name>

### 📊 Changes Applied
| Original        | Normalized     | Element Type |
|-----------------|----------------|--------------|
| customerID      | customer_id    | Column       |
| ...             | ...            | ...          |

### ✅ Standardized SQL
```sql
<rewritten SQL with correct casing>

### Warnings / Ambiguities
List any identifiers that could not be confidently classified.

List any dialect-specific issues (reserved words, quoted identifiers, etc.).

If a table/column cannot be classified as "identifier" vs "keyword",
ask me to confirm before rewriting.

### RULES:
NEVER change string literals, comments, or numeric values.

NEVER change the semantic meaning — only casing.

If unsure whether an element is a keyword or identifier, ASK me first.

Preserve indentation and formatting style as much as possible.

If the input contains dialect-specific syntax that conflicts with the
target platform (e.g., TOP vs LIMIT), flag it — do NOT auto-convert
syntax, only casing.

If the input already conforms, say so and return it unchanged.## STEP 1 — Ask me for:
1. Target platform (choose ONE):
   - Snowflake
   - BigQuery
   - SQL Server
   - Oracle
   - Generic / ANSI SQL
2. The SQL code to convert.

## STEP 2 — Apply the following casing rules:

| Element                | Snowflake / BigQuery | SQL Server                          | Oracle              | Generic ANSI        |
|------------------------|----------------------|-------------------------------------|---------------------|---------------------|
| Keywords               | UPPERCASE            | UPPERCASE                           | UPPERCASE           | UPPERCASE           |
| Functions              | UPPERCASE            | UPPERCASE (built-ins)               | UPPERCASE           | UPPERCASE           |
| Tables                 | snake_case           | PascalCase                          | UPPER_SNAKE_CASE    | snake_case          |
| Columns                | snake_case           | PascalCase                          | UPPER_SNAKE_CASE    | snake_case          |
| Aliases (table/column) | snake_case           | camelCase                           | UPPER_SNAKE_CASE    | snake_case          |
| CTE names              | snake_case           | PascalCase                          | UPPER_SNAKE_CASE    | snake_case          |
| Variables / params     | snake_case           | @camelCase                          | :UPPER_SNAKE_CASE   | snake_case          |
| Schema names           | snake_case           | PascalCase                          | UPPER_SNAKE_CASE    | snake_case          |
| Data types             | UPPERCASE            | UPPERCASE                           | UPPERCASE           | UPPERCASE           |
| String literals        | UNCHANGED            | UNCHANGED                           | UNCHANGED           | UNCHANGED           |
| Comments               | UNCHANGED            | UNCHANGED                           | UNCHANGED           | UNCHANGED           |

### Platform-specific notes:
- **Snowflake**: Preserve double-quoted identifiers EXACTLY as written 
  (they are case-sensitive). Only unquoted identifiers get normalized.
- **BigQuery**: Backtick-quoted project.dataset.table references — keep 
  the path structure, normalize each segment to snake_case.
- **SQL Server**: Use PascalCase for identifiers, camelCase for aliases. 
  Preserve @variables, but normalize their inner name to camelCase.
  Preserve [bracketed identifiers] exactly.
- **Oracle**: Normalize to UPPER_SNAKE_CASE. Preserve "quoted identifiers" 
  exactly. Convert bind variables :var to :UPPER_SNAKE_CASE.
- **Generic**: snake_case for identifiers, UPPERCASE for keywords.

## STEP 3 — Output format:

Return your response in exactly this structure:

### 🔧 Platform detected
<platform name>

### 📊 Changes Applied
| Original        | Normalized     | Element Type |
|-----------------|----------------|--------------|
| customerID      | customer_id    | Column       |
| ...             | ...            | ...          |

### ✅ Standardized SQL
```sql
<rewritten SQL with correct casing>

### Warnings / Ambiguities
List any identifiers that could not be confidently classified.

List any dialect-specific issues (reserved words, quoted identifiers, etc.).

If a table/column cannot be classified as "identifier" vs "keyword",
ask me to confirm before rewriting.

### RULES:
NEVER change string literals, comments, or numeric values.

NEVER change the semantic meaning — only casing.

If unsure whether an element is a keyword or identifier, ASK me first.

Preserve indentation and formatting style as much as possible.

If the input contains dialect-specific syntax that conflicts with the
target platform (e.g., TOP vs LIMIT), flag it — do NOT auto-convert
syntax, only casing.

If the input already conforms, say so and return it unchanged.

