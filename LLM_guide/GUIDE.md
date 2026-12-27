# Writing Ord: a guide for LLMs

Version 0.10.0-draft, 2026-12-17.

This guide is informative. It tells a language model, or a tool that writes for one, how to read and write Ord so that its edits look like something a careful person typed. It follows the specs of the same version: [Ord specification](../Ord_Specification.md) (rules C, L, F), [Semantics](../Semantics.md) (rules M), [CSV mapping](../CSV_mapping.md) (rules V) and [JSON mapping](../JSON_mapping.md), and the informative [Ord web editor](../Ord_web_editor.md) (rules E, and M88, M89, M95 and M96), which says what the reference editor does with a workspace: settings, pins, built-in nodes and date nodes. Those are tool features, not the language: a file means the same without them. Rule IDs are given so you can look them up. Where this guide and a spec disagree, the spec wins, and the guide has a bug.

It is released with the specs: a change to a spec that changes how Ord is written changes this guide and the brief in the same commit. The brief is also published at https://ordlang.org/brief.md, built from this folder. Tools that copy it, such as a Claude skill, pin it by version and check that their copy is unchanged.

Read [Ord in brief](brief.md) first: the syntax on one page, with the basic rules for writing and right and wrong examples. This guide builds on it, and doesn't repeat it: what a workspace means, how to edit files well, formulas, queries and the mistakes models make.

More detail, loaded when needed:
- [references/formulas.md](references/formulas.md): the formula data model, every function, dates in formulas, examples.
- [references/queries.md](references/queries.md): query terms, search nodes, view settings.
- [references/definitions.md](references/definitions.md): lists of every setting of a type, tag, field and formula definition, the states, the system fields and the color names.
- [references/csv.md](references/csv.md): CSV files in a workspace.
- [references/diagnostics.md](references/diagnostics.md): what each diagnostic code means and how to fix it, and mistakes that give none.
- [references/recipes.md](references/recipes.md): worked examples: a workspace, date nodes, tasks, meetings, a small database.

## What a workspace means

- **Workspaces and files (F1 to F6).** A workspace is a set of files read together, however a tool gets them: a folder, text fields in a web page, or one file alone. Ord's own way is a folder with an `Ord.workspace` file, which only marks the folder and is read as any other file. In a folder, `.txt`, `.ord` and extensionless files are Ord, and `.csv` and `.tsv` files are nodes, one row each. Name new files `.txt`. The workspace file usually holds the definitions, by convention only; a definition works in any file.
- **Type definitions (M17, M19, M53).** A `+_type` node with a `name` defines a type:
  ```
  Task +_type
  	name:: task
  	color:: blue
  	checkbox:: true
  	custom states::
  		review::
  			marker:: r
  			base:: in-progress
  		shipped::
  			base:: done
  	fields::
  		due::
  		owner::
  			options:: +person
  		project::
  			options:: +project
  			tags:: true
  ```
  Settings: `name`, `fields`, `custom states`, `color` (a color name, `#rrggbb`, or a field's name such as `color:: project`), `checkbox`, `nodes` (a template copied under new nodes of the type, M51), `icon` and `description`; each is listed with an example in [references/definitions.md](references/definitions.md). Prose children are documentation. There is no inheritance; a node can have several types, and a type without a definition is allowed.
- **Tag definitions (M59).** `Urgent +_tag` with `name:: urgent` and `color:: red` under it.
- **Settings, the workspace's name and pins (Ord web editor M96, M88, M89).** These are the Ord web editor's, not the language's. Settings are field lines on a `+_setting` node, in any file of the workspace: `Settings +_setting` with `workspace::` under it, and under that `name:: My notes` (and `icon::`, `description::`), `time zone:: Europe/Stockholm`, `date::` and `pinned::`, whose child lines are the pins: a search node (`? +task !done`), a reference (`[[^id]]` or `[[Label]]`), a URL, a folder (`./notes/`) or a file (`./plan.ord`), both from the workspace's root, as `/notes/` and `/plan.ord` are too; a `command::` line among them pins a command by its name, `command:: today`. An editor's settings go under `editor::` on the same node; its keyboard shortcuts under `editor › shortcut`, a field line per command, by its name (E9), never its palette label: `cycle-state:: shift+enter`. There may be several such nodes, in different files: their `workspace::` and `editor::` are merged, and a setting written twice takes the first value, in the order of the files' paths. Written anywhere else, without `+_setting`, they are ordinary fields. `+_workspace` is gone, and is the error M92.
- **Built-in nodes (Ord web editor M95).** In the Ord web editor, `@ ^_index` mirrors a list of the workspace's files that it keeps current; `^_workspace`, `^_built-in`, `^_settings`, `^_shortcuts`, `^_problems`, `^_unresolved` and `^_version` likewise, read-only and never written into a file. Don't write these IDs on your own nodes (M92).
- **Field definitions (M36 to M47, M55 to M58, M84).** Each field line under `fields::` defines a field for the type. A type's fields are written on its nodes (M37): when a node gets the type, each field it lacks is written under it, with the `value` setting as written, so the file holds what the node has. Nothing comes from the type at read time, except calculated fields.
  - `~expr` is written as is, then replaced once by its result (M85); any other value as text; none as `key::`.
  - `=expr` makes a **calculated field** (M87): every node of the type has it, with the result, and it is never written on the nodes. Editors show it first under the node, as `total = 2050`, not editable. Write the formula on the key's line (`total:: =(a + b)`, continued on the lines under it when it is long); a formula alone on a child line of a definition is the error M87.2. Never write a calculated field on a node: that is the error M87.1, and the value is ignored. Its settings (`valid`, `options`, `tags`, `icon`, `description`) apply to its result; it has no nested fields.
  - A child field line whose key isn't a setting (`value`, `valid`, `options`, `reference`, `tags`, `icon`, `description`) is a nested field, written under its field. A formula in a nested field sees the node as `$`, at any depth (M41).
  - A template string alone, `edition:: <<{year}>>`, is written on the nodes like any value; `=(<<{year}>>)` calculates it. `_name:: <<Title ({year})>>` is written in the label when a node is given the type, the label in the place of `Title` (M97): write `Dune +book` as `<<Dune ({year})>> +book`. A label that is there stays when the template starts with an expression.
  - Changing a type's fields changes its nodes (M84): a new field is written on each node, a changed `value` rewrites the nodes that still have the old one, and a key renamed in place is renamed on each node, keeping its value. A changed formula changes no file. When you edit a type definition in a file, make these edits too.
  - `options` lists the values the field is meant to hold (another value is the warning M46). An option can be a link, `options:: [[Part 1]]; [[Part 2]]`, and any link to the same node is that option. An item `+name` makes it a **reference field** to nodes of that type (M24): `options:: +person`.
  - `reference:: true` makes it a reference field to any node (M24): `related:: Send proof` means `related:: [[Send proof]]`, no brackets needed. With `options:: +type` too, only that type's nodes. `reference:: false` with an `options:: +type` item is the error M24.1.
  - `tags:: true` lets the options be written as tags (M47): with `options:: bug; feature`, `Crash +issue #bug` has `issue type:: bug`. On a reference field, a tag names a node of the type by its label as written, then by its name (the label without the tags at its end), then by ID: `#apollo` on a task refers to `Apollo +project`.
  - `valid` is a check, `=expr` with `$value`, each value in turn, and `$values`, all of them; a failure is the error M40.
  - A field can start with a value from the node's ancestors: give it a one-time formula over `$ancestors()` (M91), which lists them nearest first. `project:: ~($ancestors()["project" in _types][0])` with `options:: +project` gives a task under `Apollo +project` the field line `project:: Apollo`; `client:: ~($ancestors()[client][0].client)` copies the nearest ancestor's client. A node in the result is written by its name, or `Label^id` when the name isn't its alone (M85). When you give a node the type yourself, write the value this way.
  - A field used by several types can be a `+_field` node with a `key`, defined once for the workspace; a type then lists it by key with no value (M58).
- **Value types are never declared.** They are inferred from the values.
- **A checkbox as a value (L37).** `paid:: [ ]` and `paid:: [x]`: a field value that is only a checkbox is one a person can tick, for a yes or no beside the node's own state, which it doesn't change. In a query or a formula it is its text: `[paid:: [x]]`, `=(paid = "[x]")`. The web editor ticks one as `[y]`, yes, or `[n]`, no, not `[x]`, so a search or formula for `[x]` alone misses it. Look for both: `([paid:: [y]] | [paid:: [x]])`, `=(paid in ["[y]", "[x]"])`.
- **A key written twice (M10).** Writing a field's key more than once on a node is normal: the values add up to a list, none replacing another, whether on field lines, inline (`[client:: ACME]`) or by a tag (M47). Only `_label`, `_id`, `_state` and `_mirror` take one value.

- **System fields (M11).** `_label`, `_name` (the label without the tags at its end, a template (L36) replaced by its result; links match it; read-only, writing it is the error M11.1), `_types`, `_id`, `_state`, `_tags`, `_reference`, `_mirror`, `_result`, `_url`, `_parent`, `_children`, `_file` (the path of the node's file, and its parts as `_file.path`, `_file.name`, `_file.basename`, `_file.extension`, `_file.created`, `_file.modified` and `_file.type`, M98; read-only, writing it is the error M11.2), `_backlinks` (the nodes that refer to it, by the field's key, as `_backlinks.project`; read-only, writing it is the error M11.3), `_json` (as a file's only line, the JSON value the file is, `_json:: 5`; only the JSON mapping reads it, J19). In JSON, a node with children is `{"Label": [...]}`: its fields as one object first, then its child nodes, a line as a string (J21). When you write Ord for data that comes from or goes to JSON, write an array of records as a field line per record, `rows::` with the record's fields under it, repeated (J7a, J10); a root array of records, a nested array or one with `null` as index fields `0::`, `1::` and so on (J20); `{}` and `[]` as written; and prose items, three words or more, as lines under the field (J10). Quote a field value that looks like a number or boolean, `"6"`, so it stays a string; a line is always text. `_label`, `_id`, `_state` and `_mirror` hold one value each; two is the error M10. Every other key or name that starts with `_` is reserved (M92). A type may give `_id` a one-time formula (`_id:: ~("BE" & $seq(3))`) and `_name` a template (M97), and nothing else about them; it can't calculate them.
- **IDs (M20).** Unique in the workspace, matched ignoring case. Short and readable: `acme`, `i42`. Nodes only need one when something refers to them by ID.
- **References (M21 to M24).** Links, `_reference` and `_mirror` values, mirror values (`attendees:: @Anna Smith`), plain values of a reference field (`reference:: true` or `options:: +type`), tags on a reference field with `tags:: true`, and CSV `_parent` cells. Plain values of any other field are text, even when they name a node.
- **Resolving (M22, M23).** Text that could be either matches an ID first, then a label by its name: the label without the tags at its end, ignoring case. Tags in the prose are part of the name, so `Send proof #mail #teams` is named `Send proof` and `Call #anna about budget #projectX` is named `Call #anna about budget`. Write links by label with the name: `[[Send proof]]`. A label that matches no node, or several, doesn't resolve (warnings M23.1, M23.2). `[[^id]]` is ID only, `[["Label"]]` label only, and `[[Label^id]]` names the node by its ID and is shown with its label, which needn't be the node's name: `[[Groups^g1]]` links a node labelled `Groups (specific before generic)` and reads `Groups`. Don't "fix" such a label to match the node. A plain reference value reads the same way: `follows:: Send proof^p1` is `[[Send proof^p1]]`.
- **Mirrors (M48 to M50).** `@ Label` on its own line shows that node, its source, in this place without moving it; the source keeps its one owner. Use it to list a node in a second place, not a line that is only `[[Label]]`. Write nothing under a mirror (M50.2): its children are its source's. `@ notes/plan.ord`, a path with its extension, relative to the file, mirrors a whole file; a path that starts with `/`, as `@ /work/plan.ord` or a link `/work/plan.ord`, starts at the workspace's root, the folder with `Ord.workspace`.
- **Which path to write (L14, M48).** Write `/work/plan.ord`, from the workspace's root, as the usual form: it holds wherever the line moves. Write `./plan.ord` only for files that move together with the note.
- **States (M26 to M31).** Built in: `new`, `in-progress`, `waiting`, `done`. A type's `custom states` field adds custom states, one field line each, its key the name, with `marker` (one character) and `base` (a built-in state) under it. A node is done when its base is `done`.
- **Ownership (M13 to M16).** A node's owner is the node it is indented under, or a CSV `_parent` cell. Ownership never loops.
- **Searches (M60 to M65).** A line `? query`, with its view settings as field lines under it. See [references/queries.md](references/queries.md).
- **Date nodes (Ord web editor E1).** Day nodes are ordinary nodes found by ID, not by place: `Monday 12, 2026 ^date-2026-10-12`, under a week (`^date-2026-W42`) or a month (`^date-2026-10`). Which file holds them is up to the tool; see [references/recipes.md](references/recipes.md).
- **One-time formulas (L32, M85).** `~$date()` or `~(expr)` is evaluated once and replaced in the file by its value. When you write a file yourself, write the value: `due:: 2026-10-23`. On a type, `~` makes a value each node gets once: `_id:: ~("BE" & $seq(3))`. After `^`, it gives the node its ID: `Fix login ^~("BE" & $seq(3))` becomes `Fix login ^BE007`, and `^~$id()` a random one (L8). The result must be a name no other node has as its ID, else the formula stays, so write `^~("d-" & $date())`, not `^~$date()`.

## Writing and updating

**Edit, don't rewrite (C41).** Change only the lines the change needs. Every other line, blank lines and odd spacing included, stays byte for byte. Never reformat a file the user didn't ask to format.

**Place lines where a writer would (C44, C48).**
- Indent a new line like a sibling next to it, else one step deeper than its parent.
- A new field goes after the node's last field, or right after the node line. A new child node goes after the node's last child and its lines.
- Keep the file's line endings, BOM and final newline. A new file uses `\n`, ends with a newline and has no BOM.

**Quote only when needed (C26, C27).** Quote a value or item when it must stay empty, starts or ends with whitespace, starts with `"`, contains a backtick, `;` (outside brackets and a formula's parentheses), a `[` without its `]`, or a control character, or is a number, date or boolean that must stay text. Quote a key with `::` or `[`, or ending with `:`. Quote a label with `::` outside brackets.

**Shaping a file.** This is style, not a rule of the language: a file means the same either way.
- **No top node named after the file.** Don't wrap the whole file in one node that repeats its name, as `Household settings` with everything under it. The file's name already says that.
- **What the file is for goes on its first root line,** as prose, not in an `about::` field: `Household settings: the people, chores and budget. Anna edits this file.`
- **Sections and entries are root nodes.** Put them at the root, so the file is a few root nodes, each with its own children, not one deep tree. A section can start with a prose line that says what it holds.
- **Prose in a field goes under it.** When a field holds a sentence or more, as `about::`, `why::` or `scope::`, write `why::` with the text on child lines under it, one paragraph per line. Short values, such as numbers, dates, links, IDs and names, stay on the field line.
- Date files are the tool's: keep the layout it makes, with the week or month node at the top (E1).

```
Wrong:
Household settings
	about:: The people, chores and budget. Anna edits this file.
	People
		Anna +person
			looks after:: Bills, insurance and the car, and the yearly tax return.
Right:
Household settings: the people, chores and budget. Anna edits this file.
People
	Who lives here and what each looks after.
	Anna +person
		email:: anna@example.com
		looks after::
			Bills, insurance and the car, and the yearly tax return.
	Erik +person
		email:: erik@example.com
Chores
	Tasks that come back. Change every to move one.
	Water the plants +chore
		every:: 7
		owner:: Erik
	Clean the gutters +chore
		every:: 180
		owner:: Anna
```

**Choosing the shape:**
- **Field or prose.** Fields are for values you would sort, filter or compare on: a date, an owner, a status, an amount, a project. Notes and details are child lines: under a meeting, `Ask about the budget`, not `note:: Ask about the budget`.
- **Field lines, not inline fields.** Write a new field as a field line under its node, before the node's other child lines: `due:: 2026-10-20`, even for a short value. An inline field, `[due:: 2026-10-20]`, means the same and is read as before, but long node lines are hard to read and edit, so don't write new ones. An inline field already in a file stays where it is: change its value there. A field with `tags:: true` is a tag instead (below).
- **Type or tag.** A type (`+task`, "is a task") says what a node is and brings fields. A tag (`#urgent`) is a loose label. A nested tag (`#client/acme`) for a family of tags.
- **Tags over fields.** When a field has `tags:: true`, write its value as a tag: `#apollo` rather than `project:: apollo`, `#bug` rather than `issue type:: bug`. If the workspace doesn't have `tags:: true` on that field yet, write the field, and suggest adding the setting.
- **Project tag on typed nodes.** When a type has a `project` reference field with `tags:: true`, give each of its nodes the project's tag, even under the project node: `[ ] Send mapping draft #apollo +task`, with `due:: 2026-10-26` under it. Use the project's label or ID as written. When the field's `value` is a one-time formula over `$ancestors()`, a node under its project gets the field line `project:: Apollo` instead (M91), and needs no tag; a node elsewhere still gets the tag.
- **Define types when fields repeat.** Several nodes with the same fields get a type. Don't invent a type for a single node.
- **References, not copies.** Link to a node, or mirror it, rather than copying its text. Reference by label when it is unique; give the target an ID and reference that when it isn't, or may change.
- **No IDs by default.** Add `^id` only when a reference by label wouldn't resolve or a tool must address the node by ID. Date nodes always get their `^date-…` ID.
- **Long text.** One paragraph per child line. Code and tables in a fenced block.

**Never write computed results into files.** Computed fields, search results and templates' results are shown by tools, not stored. The exceptions are a computed `_label`, which an editor writes into the node line, and one-time formulas (`~…`), which tools replace with their result. A formula on a setting, as `color:: =(…)` on a type, is the error M39; on an ordinary node, `total:: =(a + b)` stays as written, and its result is shown after it.

**Common updates:**
- **Complete a task.** `[ ]` to `[x]`. To add a checkbox, put `[ ] ` after any list marker.
- **Set a custom state.** Its marker (`[r]`) when it has one, else a `_state:: review` field line. Never two states on one node.
- **Archive, never delete,** when the user means "remove from views": add `#archived`. Queries skip archived nodes unless they name `#archived`.
- **Move a node** with its whole subtree, re-indented to its new depth.
- **Rename a node.** References by ID keep working. References by label (links, reference field values, mirrors, tags on reference fields) must be updated: search the workspace for them. In `[[Label^id]]`, update the label only where it was the old name; other text there is the link's own. Adding or removing a tag doesn't break them.
- **Add or rename an ID.** Pick one that isn't used. Renaming updates every `^id`, `[[…^id]]`, mirror and reference value that uses it.
- **Change a type's fields.** Edit the definition only. Nodes keep their values.
- **Add to a day.** Find the day node by its ID (`^date-2026-10-22`) and add the line under it. Create it, in date order, if it is missing.

## Formulas in brief

A formula is a JSONata 2.x expression written `=(…)` (M41, L12). In a node's label, `=(…)` is text, and only a one-time formula (`~…`) can stand among other text: a formula that stays in a label is a JSONata template string as the whole label (types, an ID, tags and inline fields may follow it), `<<{name} is {age}>>` or `«…»`, text with each `{…}` expression's value in its place (L36); one is also a whole field item, and works inside any formula. Its result, as a label or an item, is read as Ord (M99): `<<see [[Part 1]] #{x}>>` gives the node the link and the tag, and `<<{1+1}>>` is the number 2. Write `\{`, `\}` and `\>` for those characters in its text. `=(…)` is always safe; without spaces it needs no parentheses, so `=$sum(x)` and `=price*qty` are formulas too, and an expression with spaces must be wrapped: `=(price * qty)` ([formulas](references/formulas.md)). `$` is the current node, bare names are its fields, and system fields have their `_` keys: `_children`, `_parent`, `_state`, `_types`, `_label`. Dates are ISO text: compare with `<`, shift with `$date(due, 7)`, count with `$days(a, b)`, never `due + 7`.

```
Invoice +_type
	name:: invoice
	fields::
		client::
			options:: +company
		net:: =($sum(_children.amount))
		gross:: =(net * 1.25)
		late:: =($exists(due) and due < $date() and _state != "done")
		code:: ~("INV-" & $seq(3))
		vat::
			valid:: =($value in [0, 0.12, 0.25])
```

Full rules and functions: [references/formulas.md](references/formulas.md).

## Searches in brief

A query looks like the node lines it matches: `+task`, `#urgent`, `[ ]`, `[[Acme Corp]]`, `[due:: 2026-10-10]`, `=(late)`, plain words (`jour*` for what starts with `jour`, `^date*` for IDs only). Words and `[_name:: …]` find a label with a template by its result as well as by what is written: `"Goal 2"` and `goal*2` find `<<Goal {n}>>` with `n:: 2`. Space is and, `|` or, `!` not, parentheses group.

```
? +task ![x]
? [ ] +task #apollo
	sort:: due
```

Views, fields and the rest, and `view:: chat`, which shows a node's children as messages: [references/queries.md](references/queries.md).

## Gotchas

Things that read fine but mean something else, or that models get wrong. Add to this list, with the version, when a new one turns up.

- `due: 2026-10-10` (one colon) is a node, not a field. (0.4)
- `Call note:: two words` makes the whole line a field with the key `Call note`. Write `Call` with `note:: two words` on a field line under it. (0.4)
- `summary:: we agreed X; then Y` is two items. Quote it, or make it a child line. (0.4)
- `+urgent` is a type and `#task` a tag: the reverse of Ord before 0.5. (0.5)
- `[defines:: task]`, `target::`, `claims::`, `sigil::`, `search::` and `?? query` are gone. Write `+_type` with `name::`, `options:: +type`, `tags:: true`, a link, and `? query`. (0.6)
- The system types are `+_type`, `+_tag`, `+_field`, `+_formula` and `+_setting` (and `+search`); `+ord-type` and the others are ordinary types now. A name that starts with `_` is built in, and one you make up (`_due::`, `+_task`, `#_x`, `^_x`) is the error M92. (0.8)
- `+search` with `query::` is gone. Write `? query`, with the view settings under it. (0.8)
- `@anna` in a label is text. `@ Anna` alone on a line is a mirror; `@Anna` as a field item is a reference. (0.6)
- `state::`, `type::`, `id::` and `label::` are ordinary fields (on a type definition, `state::` is the earlier key of `custom states::`). The system fields are `_state` and the rest. In formulas, write `_children`, `_parent` and `_state`, not `children`. (0.6)
- In `Ord.workspace`, a line that is only `+task` defines nothing. (0.6)
- `# Heading` is a node labelled `Heading`, not a tag and not a section by itself. (0.6)
- `days-left` in a formula is `days - left`; write `` `days-left` ``. (0.4)
- Date nodes replace the journal: write `^date-2026-10-22`, files named `date-2026.ord`, `date-2026-10.ord` or `date-2026-W43.ord`, and the setting `date::`, never `^journal-…`, `journal-…` files or `journal::`, which are no longer read. (0.10)
- `^_today` is gone, and is the error M22.1. Link today's date node by its ID: `[[^date-2026-12-17]]`. (0.10)
- A setting written in two files takes the first value in the order of the files' paths; `Ord.workspace` no longer comes first. (0.10)
- A CSV file has no settings in the language: its label column and delimiter are options a tool gives (V16). To make a column the labels for every tool, name it `_label`. (0.10)
- A pinned `command::` and an `editor › shortcut` key name a command by its name (`toggle-search`), not its palette label (`Show search`). (0.10)
- A type's custom states go under `custom states::`, a field line per state with `marker::` and `base::` under it, as in the `Task` type above. The old `state:: review [r] > in-progress | shipped > done` on a type, and a `state::` field with states under it, are read for one more version only, with the warning M27.3. (after 0.10)
- `"key:: value" ^x1` is a label with the quotes in it: only a line that is all one quoted string loses them. Give a node with a quoted label its ID on a field line, `_id:: x1`. (after 0.10)

## Before you finish

- Every new field is a field line or a tag, not an inline field; every new field line has `::` and a space, and no prose has a bare `::`, `#tag`, `+type` or `^id` that is only a mention: those go in backticks.
- Indentation matches the file's, and each new line sits under the right parent.
- A new file has no top node named after it: its first root line says what it is for, and its sections and entries are root nodes. Prose in a field is on child lines under it.
- Node lines keep the fixed order: state, label with its tags, inline fields, types, ID.
- Values with `tags:: true` are written as tags, and typed nodes with a project field carry their project's tag.
- Types are `+name`, tags `#name`; definitions are `+_type`, `+_tag`, `+_field` and `+_formula` nodes; nothing from the Gotchas list slipped in.
- New references resolve: the label is unique, or you used an ID. New IDs are unused.
- No formula sits on a setting (other than a field definition's `value` or `valid`), and no computed result was written.
- Lines you didn't need to change are unchanged.
- If a checker is available, run it, and fix every error you caused.
