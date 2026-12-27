# Ord diagnostics

Every file reads; problems are diagnostics with a code, a severity and a position (C35 to C37). A code is the rule that gives it, so look it up in the Spec (C, L, F), Semantics (M), JSON mapping (J) or CSV mapping (V). Codes with a `/`, such as `ord/outlier`, belong to an implementation.

Fix every error you caused. Fix warnings you caused unless the user wants the text as written.

## Syntax (Spec)

| Code | Means | Usual fix |
|---|---|---|
| `C3.1`, `C3.2` | An odd whitespace character starts a line or touches `::` | Replace it with a space or tab |
| `C9.1` | An indent has characters that add no level: spaces after tabs, tabs after spaces, or an odd space | Remove them, and check that the line has the parent you meant |
| `C9.2` | A line is indented with spaces in a file that uses tabs, or the other way round | Indent it as the rest of the file |
| `C29` | A block is never closed | Add the closing fence, as long as the opening one |
| `C49` | Bytes that aren't UTF-8 | Re-save the file as UTF-8 |
| `L8` | Two `^id` on one node line | Keep one |
| `L10` | `[[` without `]]` | Close the link, or write `\[[` |
| `L11` | A state marker like `[r]` that no type defines | Use a built-in marker, or define the custom state on the type |
| `L12` | A formula's `(` is never closed | Balance the parentheses |
| `L26` | A date, week or month out of range: `2026-02-30` | Fix the date, or quote it to keep it text |

## Workspace (Semantics)

| Code | Means | Usual fix |
|---|---|---|
| `M10` | A second `_label`, `_id`, `_state` or `_mirror` on one node | Remove one, e.g. a `_state::` line under a `[x]` node |
| `M11.1` | A `_name` value written on a node | Remove it: `_name` is read from the label |
| `M11.2` | A `_file` value, or a field under it, written on a node | Remove it: `_file` is read from the node's file |
| `M11.3` | A `_backlinks` value, or a field under it, written on a node | Remove it: `_backlinks` is read from the nodes that refer to it. Write the reference on those nodes |
| `M14.1` | A CSV `_parent` cell names a node owned by indentation | Point at a top-level node |
| `M14.3` | A CSV `_children` cell, which is ignored | Put a `_parent` cell on each child row instead |
| `M15` | An ownership loop through `_parent` cells | Break the loop |
| `M17.1` | A type or tag definition's `name` isn't a name | Rename it |
| `M17.2` | A type or tag defined twice, or a system type defined in a file | Merge the definitions, or remove the one for a system type |
| `M17.3` | A `+_type` without a `name` | Add `name::` |
| `M20.1` | Two nodes share an ID | Rename one ID and its references |
| `M20.3` | An ID isn't a name (`^12`) | Start it with a letter |
| `M22.1` | A reference's ID matches no node | Fix the ID, or add it to the intended node |
| `M22.3` | Text that is one node's ID and another's label; the ID wins | Use `[[^id]]` or `[["Label"]]` to say which |
| `M23.1` | A label matches no node (of the field's types) | Fix the spelling, create the node, or reference by ID |
| `M23.2` | A label matches several nodes | Reference by ID |
| `M24.1` | A field has `reference:: false` and `options` that name a type; it is a reference field all the same | Remove `reference:: false`, or the `+type` option |
| `M26` | A state that is neither built in nor defined by the node's types | Use a defined state or define it |
| `M27.1`, `M28.1`, `M28.2` | A malformed custom state, a base that isn't built in, or a marker built in or used already | Fix the state's line under the type's `custom states` field |
| `M27.2` | A value on a state's key line or on the `custom states` line, or a line under a state other than one `marker`, one `base` and `description`; it is ignored | Remove it, or move the value to `marker` or `base` |
| `M27.3` | A second `custom states` field, or a `state` field, the earlier form (one line, its states between `\|`, or field lines), read only until the next version | Move the states into one `custom states` field, a field line each with `marker` and `base` under it |
| `M28.3` | A `marker` that isn't one character, as `[r]`; the state has no marker | Write the character alone: `marker:: r` |
| `M39` | `key:: =(…)` on a setting of a type, tag or field definition, of a search other than `footer`, or of a `+_formula` node other than `formula` | Remove it; formulas go under a type's `fields::`, in a field definition's `value` or `valid`, in a `+_formula` node's `formula`, or on an ordinary node's field |
| `M40` | Error: a value fails its field's `valid` check | Fix the value (it is kept as written) |
| `M41.1` | A `+_formula` node's `name` isn't a `$` name, or is a function's, e.g. `sum` | Rename it |
| `M41.2` | Two `+_formula` nodes give one `name` | Remove or rename one; the first counts |
| `M41.3` | A `+_formula` node has no `name` | Add `name::` with the `$` name |
| `M44.1`, `M44.2` | A computed field is in, or depends on, a cycle | Break the cycle in the formulas, on the nodes and their types |
| `M44.3` | A formula fails, e.g. a generator outside a `~` formula | Fix the formula |
| `M46` | A value is none of the field's `options` | Use an option, or add it to `options` |
| `M48.1` | A mirror's path, or a path link, names no file | Fix the path: from the workspace's root when it starts with `/`, else relative to the file it is written in; a mirror's needs the extension |
| `M50.1` | A mirror under its own source | Move or remove the mirror |
| `M50.2` | Lines under a mirror | Move them into the source |
| `M55.1` | Two `+_field` nodes for one key | Merge them |
| `M55.2` | A `+_field` for a system field | Remove it |
| `M55.3` | A `+_field` without a `key` | Add `key::` |
| `M58.1` | A type lists a `+_field` key with a value or child lines, or gives a system field such as `_label` a value or lines under it, a `description::` included | Move the settings to the field definition node; list a system field with its key alone, and don't calculate `_label`. `_name` takes a whole template only, `<<Title ({year})>>` |
| `M87.1` | A node writes a field its type calculates | Remove the line: the value is calculated |
| `M87.2` | A calculated field's definition has a nested field, or a definition has a formula alone on a child line | Write the formula on the key's line; drop the nested field |
| `M92` | A name or key of your own that starts with `_`, as `_due::`, `+_task`, `#_x` or `^_x` | Drop the `_`: it is only for system fields and system types |

## JSON (JSON mapping)

Given when converting to or from JSON.

| Code | Means | Usual fix |
|---|---|---|
| `J19.1` | A `_json` field that isn't its file's only line, so it is an ordinary field | Remove the other lines, or rename the field |
| `J25` | An Ord field `_ord` that would read back from JSON as a marker, not as a field | Rename the field |
| `J28` | A JSON object has the same key twice; both are kept, a field line each | Remove or rename one, unless both are meant |

## CSV (CSV mapping)

| Code | Means |
|---|---|
| `V4.1` | The file isn't UTF-8 and was read as Windows-1252 |
| `V5.1` to `V5.3` | A stray `"`, text after a quoted cell, or an unclosed quoted cell |
| `V6.1` | A column name with spaces or tabs at its start or end |
| `V11.1`, `V11.2` | A row with fewer or more cells than the header |
| `V11.3`, `V11.4`, `V11.5` | A second `_label` column, a column without a name, or a name used twice |
| `V21.1`, `V22.1` | Writing CSV left out a system field on the root, or a `_label` field |

## Mistakes that give no diagnostic

These read fine but mean something else. Check for them yourself; the Gotchas in the guide have more.

- `due: 2026-10-10` (one colon) is a node, not a field.
- `Call note:: two words` makes the whole line a field with the key `Call note`. Write `Call` with `note:: two words` on a field line under it.
- `Use std::vector` in prose is a field line; write ``Use `std::vector` ``.
- `=>`, `==` and `= 4` are text, and so is `=price * qty`, where the formula ends at the first space: write `=(price * qty)`.
- `@anna` in a label is text.
- `+urgent` makes a type; a tag is `#urgent`.
- `state:: done` is an ordinary field, not the node's state; write `[x]` or `_state:: done`.
- `#client.` at the end of a sentence is the tag `client` and a full stop; `#123` and `C#` are not tags.
- `• item` is a node labelled `• item`.
- `~today` in a file is text, not a date.
- `days-left` in a formula is `days - left`; write `` `days-left` ``.
