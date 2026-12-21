# Ord recipes

Worked examples for common requests. Indentation is one tab per level.

## Start a workspace

Create `Ord.workspace` at the folder's root. By convention it holds the definitions.

```
Task +_type
	name:: task
	color:: project
	checkbox:: true
	custom states::
		someday::
			marker:: s
			base:: waiting
	fields::
		due::
		owner::
			options:: +person
		project::
			options:: +project
			tags:: true
			value:: ~($ancestors()["project" in _types][0])
		late:: =($exists(due) and due < $date() and _state != "done")
Person +_type
	name:: person
	fields::
		_id:: ~$slug(_label)
		email::
		phone::
Project +_type
	name:: project
	color:: purple
	fields::
		status::
			options:: active; paused; closed
		open:: =($count(_children[("task" in _types) and _state != "done"]))
Issue +_type
	name:: issue
	fields::
		issue type::
			options:: bug; feature
			tags:: true
Urgent +_tag
	name:: urgent
	color:: red
```

- `issue type` takes its options as tags: `Login fails #bug +issue` has `issue type:: bug`, not the tag `bug`.
- `project` takes projects as tags: `[ ] Call Anna #apollo +task` refers to `Apollo +project`.
- `project`'s value is a one-time formula over `$ancestors()` (M91), so a task given `+task` under `Apollo +project` gets `project:: Apollo` written under it. Elsewhere the formula finds nothing and stays, to fill in or replace with the project's tag.
- `owner:: Anna Smith` is a reference to the `+person` node `Anna Smith`.
- Add a `.txt` file per topic.

## Date nodes

Day nodes are found by ID: `^date-2026-10-22` for a day, `^date-2026-W43` for a week, `^date-2026-10` for a month. A day's label is `Thursday 22, 2026`. Which file and parent hold them is a tool setting. In the Ord web editor (E1) it is `date::` under `workspace::` on a `+_setting` node, with `file:: year` (the default: `date-2026.ord`, days under months), `month` (`date-2026-10.ord`, days under weeks under the month) or `week` (`date-2026-W43.ord`), and `folder::` for where the files go:

```
Settings +_setting
	workspace::
		date::
			file:: week
			folder:: dates/
```

One file per week has the week at the top and its days in date order:

```
Week 43, 2026 ^date-2026-W43
	Wednesday 21, 2026 ^date-2026-10-21
		Called the plumber
	Thursday 22, 2026 ^date-2026-10-22
		[ ] Buy tiles +task
			due:: 2026-10-24
		Meeting with Anna +meeting
			Agreed on the kitchen layout
			[ ] Send drawings to Anna +task
		? [ ] +task [[Anna]]
```

- To add to a day: find `^date-YYYY-MM-DD`. If it is missing, add it under its week or month in date order, labelled like its neighbours; if that is missing too, create it, in a file named like the existing date files.
- A week belongs to the year and month of its Thursday (ISO 8601).
- Write the actual date; never `~today`.

## Tasks

```
[ ] Book electrician #urgent +task
	due:: 2026-10-30
[-] Paint the hallway +task
	owner:: Anna Smith
	Second coat on Saturday
[?] Quote from Acme #waiting-on +task
[x] Order tiles for #home/kitchen +task
[s] Build a sauna +task
```

- Complete: `[ ]` to `[x]`. Start: `[-]`. Waiting: `[?]`. Custom: the type's marker (`[s]`).
- Tags go in the text where they read naturally and stay part of the label. `#home/kitchen` is a nested tag: `? #home` finds it too.
- A due date is a field line under the task, before its notes.
- Notes about the task are child lines, not fields.
- Open tasks anywhere: `? +task ![x]`.

## Meeting notes

```
Kitchen planning #home +meeting
	date:: 2026-10-22
	attendees::
		@ Anna Smith
		@ Erik Berg
	Budget is 120 000 SEK
	Tiles: Anna prefers the grey ones
	Decisions
		Keep the old cabinets #decision
	Actions
		[ ] Erik gets two quotes +task
			due:: 2026-10-29
			owner:: Erik Berg
		[ ] Anna sends the drawings +task
			owner:: Anna Smith
```

- `attendees` holds mirrors of the people, so each is a reference to the person (M49); `attendees:: @Anna Smith; @Erik Berg` on one line means the same.
- `Tiles: Anna prefers…` is prose: one colon never makes a field.

## Show a node in a second place

To list a task under today without moving it from its project:

```
Thursday 22, 2026 ^date-2026-10-22
	@ Send mapping draft to Anna
```

The task stays where it is. Write nothing under the mirror.

## A small database

```
Acme Corp +company
	org-nr:: "556123-4567"
Invoice 42 +invoice
	client:: Acme Corp
	date:: 2026-10-15
	Design work
		amount:: 1000
	Review
		amount:: 200
```

With `client` defined with `options:: +company` and `net:: =($sum(_children.amount))` on the invoice type, `Invoice 42` shows `net` = 1200. The quotes keep the org number as text. For hundreds of line items, move them to a CSV file with a `_parent` column holding `i42`, and only then give the invoice that ID, `Invoice 42 +invoice ^i42` (see csv.md).

## Converting Markdown to Ord

| Markdown | Ord |
|---|---|
| The document's title and opening paragraph | The opening paragraph as the first root line, no node for the title; the file's name is the title |
| `# Heading` with paragraphs under it | `Heading` with the paragraphs indented one tab under it; `# ` may stay as a list marker |
| `- item`, `1. item` | Keep the markers, or drop them; nesting is by tab |
| `- [ ] todo`, `- [x] done` | Same |
| `**Owner:** Anna` | `owner:: Anna`, when it is an attribute; else `Owner: Anna` as prose |
| `[text](url)` | Same; reads as a `_url` |
| Tables, code | A fenced block with an info string: ```` ```csv ```` |
| Front matter `key: value` | Field lines on the root, at the top of the file, before the opening line; prose values on child lines under the field |

Bold, italics and headings don't structure Ord: nesting does.

## Promote a local field to a type

```
Monstera
	watered:: 2026-10-01
	every:: 7
```

When the same fields repeat, define the type and give it to the nodes, `Monstera +plant`:

```
Plant +_type
	name:: plant
	fields::
		watered::
		every::
		next:: =($date(watered, every))
		thirsty:: =(next <= $date())
```

Then `? +plant =(thirsty)` lists the plants to water.
