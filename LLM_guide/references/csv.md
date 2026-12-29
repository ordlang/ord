# CSV files in an Ord workspace

Rules: [CSV mapping](../../CSV_mapping.md) (V1 to V24), Semantics M14 to M16.

Inside a workspace, every `.csv` and `.tsv` file is part of the graph: each row after the header is a node, and each column a field. Use CSV for many rows of the same shape (time logs, line items, contacts); use text files for prose and deep nesting.

```
_id,_types,_label,_parent,date,hours,_tags
l1,timelog,Design work,i42,2026-10-20,3.5,
,timelog,Review,i42,2026-10-21,1,billable; urgent
```

## Reading

- **Format.** UTF-8 (a file that isn't is read as Windows-1252, with a warning), RFC 4180 quoting (`"…"` with `""` for a quote). The first row is the header. The delimiter is `,`, `;` or tab, whichever the header uses most, or tab for `.tsv`; a tool can give it as an option (V16). A `.tsv` file is CSV with tabs between cells and the same quoting, as the macOS clipboard writes it (V25).
- **Label column.** The `_label` column, or the column a tool gives as an option, or else the first column whose name doesn't start with `_` (V3). Its cell is read as a label line is: `Review +task #urgent` has a type and a tag, `[[Anna]]` is a link.
- **No settings.** No Ord file configures a CSV file. To make a column other than the first one the labels, name it `_label`.
- **Other cells** are read like a field line's value: split into items at `;`, with links, mirror values (`@anna`), URLs, formulas and value forms (numbers, dates, booleans, checkboxes). An empty cell is no field.
- **Column names** are trimmed. `address.city` is `city` under `address::`; `lines.1.name` and `lines.2.name` are two `lines::` field lines; `\.` is a dot in a key.
- **Ord quotes inside a cell** are `"`, doubled as CSV does: `"""x; y"""` is the one item `x; y`.
- **Hierarchy (M14 to M16).** A `_parent` cell holds the `_id` of the row's owner. `_children` cells are ignored, with a warning.
- **Missing cells** are empty; extra cells become fields named by their position (`4`), with a warning.

## Writing and editing

- **Edit, don't rewrite.** Change only the rows and cells the change needs; keep the column order, unknown columns, delimiter, line endings and BOM.
- **New rows** go at the end, with a cell for every column.
- **New columns** go at the end of the header, with an empty cell in every existing row.
- **Several values** in one cell are joined with `; `. A one-item list is `a;`.
- **IDs are lazy.** A row needs an `_id` only when something refers to it or rows are under it.
- **Quoting.** Quote a cell in `"…"` (doubling inner quotes) when it holds the delimiter, `"` or a line break. Write an item that holds `;` in Ord's `"` quotes, which CSV doubles: `"""x; y"""`. A value over several lines has real line breaks inside the CSV quotes, never `\n`, and needs no Ord quotes.
- **Computed fields** are never columns.
- **Delete means archive** when the user means "remove from views": add `archived` to the row's `_tags` cell.

## Converting

- **Text to CSV** (V12 to V24): each node is a row, in file order. A child node gets a `_parent` cell with its owner's `_id`, and an owner without one gets `r` and its row number. The label's forms become columns: `+task` fills `_types`, `^t9x1` `_id`, `[ ]`, `[-]`, `[?]` and `[x]` `_state` (`new`, `in-progress`, `waiting`, `done`), tags at the end `_tags`, `[due:: 2026-10-10]` `due`; links and tags inside the text stay. Field children become path columns (`address.city`). Root fields are copied into every row; a file of only fields is one row. Only a field's node items with lines under them can't be written.
- **CSV to text** (V23): a row whose `_parent` is a row of the same file goes under it, and the forms go back on the line: `[x] Review +timelog #urgent ^l2`, then `date:: 2026-10-21` under it. A formula over several lines in a cell, such as `=$sum(…)`, gets parentheses around it, `=($sum(…))`, since only `=(…)` and `~(…)` can run over lines in text (C52). An item that starts with `=(` or `~(` and never closes, such as the cell `=(a`, is quoted, `"=(a"`, or it would take in the lines after it up to a `)`.
