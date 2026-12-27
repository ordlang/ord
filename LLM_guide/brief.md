# Ord in brief

Version 0.10.0-draft, 2026-12-17.

> Ord is a plain-text outline format. One line is one node, indentation makes the tree, and `key:: value` lines make the outline structured data. Files are UTF-8 text, usually `.txt` in a workspace (a set of files read together, most often a folder with an `Ord.workspace` file) or `.ord` anywhere. This page is enough to read and write Ord correctly.

## Lines and the tree

- One line is one node. A child is indented one tab deeper than its parent.
- Blank lines don't affect the tree.
- List markers at the start of a line (`-`, `*`, `+`, `#`, `1.` followed by a space) are decoration. The node is the same with or without them.
- Markdown emphasis (`**bold**`, `_italic_`, `~~strike~~`, `==highlight==`) is formatting, not structure. Links match a label regardless of it.
- There are no headings. A node with children is a section. `# Heading` is a node with the label `Heading`; the `#` is a list marker, which editors may draw as a heading.

```
Project Apollo
	Plan the launch
		Book the venue
		Send invitations
	Budget
```

## Fields

- A **field line** is a key, `::`, a space and a value: `rate:: 1200`. It belongs to the node above it, one level up.
- Any key works, spaces included: `Project lead:: Anna`.
- `key::` with nothing after it is an empty field. Its child lines are its values.
- A line with `::` is a field line: the first `::` splits it into key and value, with or without a space after it, so `due::2026-10-15` is a field too. A `::` inside `[…]`, quotes or backticks doesn't count, and neither does a `;` in a field's value. A single colon is text, so `Note: remember this` is a node.
- `;` separates values: `tags:: red; blue`. It only splits field values, never node labels.
- An **inline field** sits on the node line in brackets: `Call Anna [due:: 2026-10-15]`. It means the same as a field line under the node. The value runs to the `]`, so it can have spaces: `[note:: two words]`. The key can be several words with single spaces between them, `[due date:: 2026-10-15]`; any other key is quoted, `["Project lead (2026)":: Anna]`.

```
Invoice Acme +invoice
	period:: 2026-Q3
	rate:: 1200
	Project lead:: Anna
	contact::
		email:: anna@example.com
```

## Marks on a node line

Marks are shorthand for system fields, whose keys start with `_`. They can be written anywhere on the line; a formatter moves them into this order: list marker, state, label, inline fields, types, ID. Tags, links, URLs and formulas are part of the label and stay where they are written.

| Mark | Meaning | Same as |
|---|---|---|
| `[ ]` `[-]` `[?]` `[x]` | state: new, in progress, waiting, done. Only at the start of the line | `[_state:: done]` |
| `+task` | type | `[_types:: task]` |
| `#urgent`, `#project/apollo` | tag, nested with `/` | `[_tags:: urgent]` |
| `[#Ord notes]` | a tag that is more than a name | `[_tags:: Ord notes]` |
| `^t9x1` | ID, one per node. `^~$id()` is a one-time formula that tools replace with an ID | `[_id:: t9x1]` |
| `[[Label]]`, `[[t9x1]]`, `[[Label^t9x1]]` | link to another node by label, ID or both | `[_reference:: [[Label]]]` |
| `https://…`, `./file.pdf`, `<./my file.pdf>`, `[text](url)` | link to a URL or file; `<…>` for a path with spaces; may follow `(` or `[` | `[_url:: …]` |
| `<<Total {net * 1.25}>>` | a text with computed values in `{…}`, as the whole label. `=(net * 1.25)` is a formula only as a field's value, and text in a label | `[_result:: …]` |
| `@ Label`, `@ Label^t9x1` | a mirror: shows that node here. Only at the start of the line | `[_mirror:: Label]` |
| `? +task [ ]` | a search, the only way to write one. Only at the start of the line | the type `search` and `query:: +task [ ]`, never written so |

- The **label** is what is left after removing the list marker, state, inline fields, types and ID. Tags, links, URLs and formulas stay in the label.
- `@anna` inside a line and `%apollo` are plain text. To refer to a node, link to it, `[[Anna]]`, or use a field whose definition has `options:: +person` (see below).
- `C++`, `C#`, `+46`, `#5` and `2 + 2 = 4` are not marks.

```
[x] Send mapping draft to [[Anna]] #urgent [due:: 2026-10-10] +task ^t9x1
```

State `done`, label `Send mapping draft to [[Anna]] #urgent`, field `due`, type `task`, tag `urgent`, ID `t9x1`.

## Types and references

A type is defined by a `+_type` node with a `name` field, in any file, usually the workspace file. Its `fields::` list the type's fields, and a field whose `options` name a type, as `+person`, holds references to nodes of that type: a plain value is enough.

```
Task +_type
	name:: task
	fields::
		owner::
			options:: +person
Anna +person
Call the venue +task
	owner:: Anna
```

`owner:: Anna` refers to the node `Anna +person`. Without `options:: +person`, it would be text.

- `options:: a; b` lists the values a field is meant to hold. With `tags:: true` as well, an option can be written as a tag on the node: with `options:: bug; feature` and `tags:: true` on an `issue type` field, `Crash +issue #bug` has `issue type:: bug`.
- A type's fields are written on its nodes: a tool that adds the type to a node writes each field the node lacks, with the field's `value` as written, and nested field lines under it. Changing a field on the type changes its nodes the same way, except where a node has its own value. A formula in a nested field line sees the node, as `$`.
- A field on the type with a formula, `total:: =(a + b)`, is calculated: every node of the type has it, and it is never written on them. Editors show it under the node as `total = 2050`. Don't write it on a node.
- `_name:: <<Title ({year})>>` under `fields::` is a template for the nodes' labels: a tool that adds the type to `Dune` writes `<<Dune ({year})>>`, shown as `Dune (1965)`.
- `checkbox:: true` on a type definition gives its nodes a checkbox: a tool that adds the type to a node without a state adds `[ ]`.
- `nodes::` on a type definition is a template: a tool that adds the type to a node copies the nodes under `nodes::` under it.
- A field that several types share is defined once, as a `+_field` node with a `key` field and the field's settings, and listed by its key under each type's `fields::`. It applies on every node that has the field.
- A tag's color is set by a `+_tag` node: `Urgent +_tag` with `name:: urgent` and `color:: red` under it.
- A formula every formula can call is a `+_formula` node: `Double +_formula` with `name:: double` and `formula:: =(function($x){ $x * 2 })` under it, then `$double(21)` anywhere.
- Names that start with `_` are built in: the system fields, which the marks are short for, such as `_types`, `_id` and `_state`, and the system types `+_type`, `+_tag`, `+_field`, `+_formula` and `+_setting` (settings, which tools read). Never use a leading `_` for your own field, type, tag or ID: it is the error `M92`. `type::`, `state::` and `id::` are ordinary fields.

## Mirrors and searches

- A line `@ Label` is a mirror: it shows the node `Label` in this place without moving it. Add `^id` to name it by ID: `@ Label^t9x1`. Write nothing under a mirror; its children are its source's.
- A line `? query` is a search: `? +task [ ]` finds open tasks. Terms are joined by spaces for and, `|` for or, and `!` negates one.

```
Monday
	@ Send mapping draft^t9x1
	? +task [ ] #urgent
Apollo +project
	[ ] Send mapping draft #urgent +task ^t9x1
```

## Value forms

A field value that is exactly one of these forms reads as that type. Labels are never read this way.

| Form | Examples | Stays text |
|---|---|---|
| number | `1200`, `-12`, `9.5`, `1e3` | `007`, `+46`, `.5` |
| boolean | `true`, `False` | `yes`, `no` |
| date | `2026-10-15` | `2026-02-30` (with a warning) |
| datetime: write it with a space, as formulas give it | `2026-10-15 14:30`, `2026-10-15T14:30`, `2026-10-15T12:30Z` | `2026-10-15T24:00` |
| week | `2026-W42` | `2026-W54` |
| month | `2026-10` | `2026-13` |
| checkbox | `[ ]`, `[x]`, `[-]`, `[?]` | `[x] by card` |

Quote a value to keep it text: `"2026-10-15"`.

## JSON

Ord maps to JSON and back. What is under a node in Ord is under its label in JSON.

| Ord | JSON |
|---|---|
| fields on the root | `{"client": "Acme", "hours": 6}` |
| lines on the root | `["Call Anna", "Book room"]` |
| a node with fields and lines | `{"Kickoff": [{"date": "2026-12-01"}, "Book room"]}` |
| `tags:: a; b` | `"tags": ["a", "b"]` |
| `address::` with `city:: Lund` under it | `"address": {"city": "Lund"}` |
| a `rows::` line per record, its fields under it | `"rows": [{"a": 1}, {"a": 3}]` |
| index fields `0::`, `1::`, for arrays nothing else holds | `["a", {"b": 2}]` |
| `_json:: 5`, as a file's only line | `5` |

- A node's array holds its fields first, as one object, then its child lines. A line is always a string. A field value that is a number, a boolean or a lowercase `null` is one in JSON, so quote it to keep it text: `code:: "6"`, `code:: "null"`.
- Writing Ord from JSON: a field's prose items, three words or more or ending with `.`, `!` or `?`, go on lines under the field; other items go inline. Write `[]` and `{}` as they are, and `null` as `key::`. Quote a text that starts with `=(` or `~(` and never closes, `a:: "=(x"`, or it can take in the lines after it.
- `"_ord": "fields"` or `"_ord": "node"` in JSON says how to read `{"x": [...]}` where it could be either. Tools add it only where needed; it is never an Ord field.

## Turning syntax off

- `"…"` around a whole key, label or value makes it literal. JSON escapes apply inside: `\"`, `\\`, `\n`.
- Backticks around a word or phrase make it literal anywhere, like code in Markdown, and stay in the text: `` `a::b; c` ``. To quote a whole value, use `"`.
- A backslash before a mark makes it text: `\#tag`, `\+type`, `\^id`, `\[[x]]`, `\=x`, `\[due:: x]`.
- Three or more backticks on their own line open a raw block, closed by as many backticks. Nothing inside is read.
- `;` inside a value must be quoted: `title:: "Fish; chips"`.

## Rules for writing Ord

1. Indent with tabs, one per level, and nothing else: no space between the tabs and the line's text. A space there adds no level, and is a warning (C9.1).
2. Notes, comments and prose about a node are added as child lines under it.
3. Use fields for data points, attributes you would filter or compare on, references, and other structured information that is repeated on several nodes.
4. Write a node's fields before its child nodes.
5. Keep marks in order on the node line: state first, then the label with its `#tags`, then inline fields, `+types`, `^id`.
6. Refer to another node with `[[Label]]`, or with a plain value in a field whose definition has `options:: +type`. To list a node in a second place, use a mirror line `@ Label`, not a line that is only `[[Label]]`.
7. Quote values that contain `;` or start or end with spaces.
8. Don't use Markdown headings or bold for structure; use nesting.
9. Shape a file at its root: no top node named after the file. Say what the file is for in prose on its first root line, and make its sections and entries root nodes. A field's prose goes on child lines under the field; short values, such as numbers, dates, links and IDs, stay on the field line.
10. Put backticks around Ord syntax you only mention in prose: `` the `due::` field ``, `` tag it `#urgent` ``, `` a `+task` node ``. Without them, `Set the due:: field first` is a field with the key `Set the due`, and `#urgent` tags the node.

## Right and wrong

Prose as a field:

```
Wrong:
Meeting with Anna
	note:: Ask about the budget
Right:
Meeting with Anna
	Ask about the budget
```

A colon is not a field:

```
Wrong (a node, not a field):
	Due: 2026-10-15
Right:
	due:: 2026-10-15
```

`::` in prose:

```
Wrong (a field line with the key "Use std"):
	Use std::vector here
Right:
	Use `std::vector` here
```

