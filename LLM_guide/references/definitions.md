# Definitions, states, system fields and colors

Rules: Semantics M10, M11, M17 to M19, M26 to M31, M36 to M59, M66, M87, M97 and M98.

Everything a definition can hold, as lists to look things up in. How to use them is in [the guide](../GUIDE.md).

A definition is a node with a system type, in any file of the workspace, with its settings as field lines under it. The system types are `+_type`, `+_tag`, `+_field`, `+_formula` and `+_setting` (M53). On any other node, `name::`, `color::` and the rest are ordinary fields. A formula on a setting is the error `M39`, except where a table below gives one.

## `+_type`: a type

| Setting | Value | Example | Rule |
|---|---|---|---|
| `name` | The type's name, a letter first. Required | `name:: task` | M17 |
| `fields` | The type's fields, a field line each, with the settings of [a field](#_field-a-field) under it | `fields::` with `due::` under it | M36, M58 |
| `custom states` | The type's own states, a field line each ([below](#states)) | `custom states::` with `review::` under it | M27 |
| `color` | A [color name](#color-names), `#rrggbb`, or the name of a field whose value gives the color | `color:: blue`, `color:: project` | M19 |
| `checkbox` | `true` or `false`: whether a node given the type gets `[ ]`, if it has no state | `checkbox:: true` | M66 |
| `nodes` | Nodes copied under a node when it is given the type | `nodes::` with `Agenda` under it | M51 |
| `icon` | An emoji | `icon:: ✅` | M52 |
| `description` | Text about it, quoted when it holds `;` | `description:: Something to do` | M52 |

```
Task +_type
	name:: task
	color:: blue
	icon:: ✅
	description:: Something to do
	checkbox:: true
	custom states::
		review::
			marker:: r
			base:: in-progress
	fields::
		due::
		owner::
			options:: +person
	nodes::
		Notes
```

Two system fields can be given a value under `fields::`: `_id` a one-time formula, `_id:: ~("BE" & $seq(3))` (M37), and `_name` a template for the label, `_name:: <<Title ({year})>>` (M97). A value for any other is the error `M58.1`.

## `+_tag`: a tag

| Setting | Value | Example | Rule |
|---|---|---|---|
| `name` | The tag, without `#`; several share the definition. Required | `name:: urgent; asap` | M59 |
| `color` | A [color name](#color-names) or `#rrggbb`; not a field's name | `color:: red` | M59 |
| `icon` | An emoji | `icon:: 🔥` | M52 |
| `description` | Text about it | `description:: Do it today` | M52 |

```
Urgent +_tag
	name:: urgent; asap
	color:: red
```

## `+_field`: a field

The same settings define a field in both places: on a key's line under a type's `fields::`, for that type's nodes, and on a `+_field` node, for the whole workspace (M36, M55). A type lists the key of a `+_field` node with nothing after or under it (M58).

| Setting | Value | Example | Rule |
|---|---|---|---|
| `key` | The field's key. Required, and only on a `+_field` node | `key:: priority` | M55 |
| `value` | What a node given the type starts with: text, or a one-time formula `~…`. A formula `=…` makes a calculated field, never written on the nodes. Under `fields::`, it is written on the key's line instead | `value:: open`, `value:: ~$date()`, `value:: =(a + b)` | M37, M87 |
| `valid` | A formula that must be true for each value: `$value` is the value, `$values` all of them | `valid:: =($value >= 0)` | M40 |
| `options` | The values the field is meant to hold. An item `+type` makes it a reference field to that type's nodes | `options:: high; medium; low`, `options:: +person` | M46, M24 |
| `reference` | `true` or `false`: whether plain values name nodes, of any type when `options` names none | `reference:: true` | M24 |
| `tags` | `true` or `false`: whether the options can be written as tags | `tags:: true` | M47 |
| `icon` | An emoji | `icon:: 🎯` | M52 |
| `description` | Text about it | `description:: How soon it is needed` | M52 |

A child field line with another key is a nested field, with these same settings (M36). A calculated field has none (`M87.2`).

```
Priority +_field
	key:: priority
	options:: high; medium; low
	tags:: true
Invoice +_type
	name:: invoice
	fields::
		priority::
		status:: open
			options:: open; paid
		amount::
			valid:: =($value >= 0)
		vat:: =(amount * 0.25)
```

## `+_formula`: a formula for the whole workspace

| Setting | Value | Example | Rule |
|---|---|---|---|
| `name` | The name formulas read it by after `$`: a letter or `_`, then letters, digits and `_`, and no function's name. Required | `name:: double` | M41 |
| `formula` | A value or a formula | `formula:: =(function($x){ $x * 2 })` | M41 |
| `description` | Text about it | `description:: Twice a number` | M53 |

```
Double +_formula
	name:: double
	formula:: =(function($x){ $x * 2 })
```

## `+_setting`: settings of a program

Each program decides which settings it reads, so the language gives them no meaning (M53); the Ord web editor's are its rule M96.

A search is no definition, and its settings are in [queries.md](queries.md).

## States

A node has one state (M26). These four are built in:

| State | Marker |
|---|---|
| `new` | `[ ]` |
| `in-progress` | `[-]` |
| `waiting` | `[?]` |
| `done` | `[x]` |

A type adds its own under `custom states::`. Each is a field line with the state's name as its key, spaces allowed, and nothing after the `::` (M27):

| Part | Value | Example | Rule |
|---|---|---|---|
| `marker` | One character, without brackets: not a built-in marker, and not another custom state's, on any type | `marker:: r` | M28 |
| `base` | The built-in state it counts as | `base:: in-progress` | M27, M30 |
| `description` | Text about it | `description:: Someone else looks at it` | M27 |

All three can be left out. A state without a marker is written `_state:: shipped`. A node is done when its state's base is `done` (M31).

## System fields

Every node can have these (M11). They can't be defined again (`M55.2`), and any other key that starts with `_` is the error `M92`. The short name is for formulas (M41).

| Field | In formulas | What it is | How it is written |
|---|---|---|---|
| `_label` | `L` | The node's text, with its tags and links | The text of its line |
| `_name` | `N` | The label without the tags at its end, which links match | Can't be written (`M11.1`) |
| `_types` | `Y` | Its types | `+task` |
| `_id` | `I` | Its ID | `^i42` |
| `_state` | `S` | Its state | `[x]`, or `_state:: review` |
| `_tags` | `G` | Its tags | `#urgent` |
| `_reference` | | The nodes its links name | `[[Label]]` |
| `_mirror` | | The node it is a mirror of | `@ Label` |
| `_result` | `R` | The results of the formulas in its label | `<<{a} of {b}>>` as the label |
| `_url` | | The URLs and paths in it | `https://…`, `/work/plan.ord` |
| `_parent` | `P` | Its owner | By indentation, or a `_parent` cell in CSV |
| `_children` | `C` | The nodes it owns, in order | By indentation; a `_children` cell in CSV is ignored (`M14.3`) |
| `_file` | `F` | The path of its file in the workspace | Can't be written (`M11.2`) |
| `_backlinks` | `B` | The nodes that refer to it, by the key of the field that refers: `_backlinks.project`, and `_backlinks.references` for links and `_backlinks.mirrors` for mirrors | Can't be written (`M11.3`) |
| `_json` | | The JSON value a whole file is | `_json:: 5` as the file's only line (JSON mapping J19) |

A node has at most one `_label`, `_id`, `_state` and `_mirror` (`M10`). The marks can also be written as fields, as `_types:: task` or `[_id:: i42]`.

### Parts of `_file`

Read in formulas, `_file.name`, and in queries and a search's settings, `[_file.extension:: csv]` (M98). For a node in `notes/Project plan.v2.ord`:

| Part | What it is | Example |
|---|---|---|
| `_file.path` | The path, as `_file` alone | `notes/Project plan.v2.ord` |
| `_file.name` | The name with its extension | `Project plan.v2.ord` |
| `_file.basename` | The name without its extension | `Project plan.v2` |
| `_file.extension` | What follows the last `.` | `ord` |
| `_file.created` | When the file was made, if the tool knows | `2026-10-15 09:30:00` |
| `_file.modified` | When it was last changed, if the tool knows | `2026-10-22 14:30:05` |
| `_file.type` | Its media type: `text/plain`, `text/csv` or `text/tab-separated-values` | `text/plain` |

## Color names

The 12 names for `color` on a type or a tag (M19): `red`, `orange`, `yellow`, `green`, `teal`, `blue`, `purple`, `pink`, `brown`, `gray`, `black` and `white`. Any other color is written `#rrggbb`, as `color:: #1160ff`. On a type, any other name is read as a field's.
