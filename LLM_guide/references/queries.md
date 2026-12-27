# Ord queries and search nodes

Rules: Semantics M60 to M65.

## Search nodes

A search node is a saved search (M60), written one way: `? query` (L28), on its own line, after any list marker. The query is everything after `? `, on that one line. Its view settings go on field lines under it. Results are never written into the file, and a search node is never a result of a query (M65).

```
? +task ![x]
? +task [[Anna]] =(late)
	view:: table
	sort:: due asc
```

- Nothing after `? ` is read as a form, so the line gets no type, tags or ID, and no label: a search is named by its query.
- `?x`, `??` and `\?` are text.
- Never write `+search` or a `query::` line: they make no search, and no problem points them out. Older files used them; rewrite them as `? query`.

## Query terms (M61, M62, M65)

A query looks like the node lines it matches.

| Term | Matches nodes |
|---|---|
| `+task` | of that type |
| `#urgent` | with that tag, or one nested under it: `#project` matches `#project/apollo` |
| `#apollo` | also with a field whose `tags:: true` would take the tag: `#apollo` matches `[project:: Apollo]` when `project` has `options:: +project` and `tags:: true` |
| `[ ]`, `[-]`, `[?]`, `[x]` | in that built-in state, or with that base: `[x]` also matches custom states based on done |
| `[r]` | in the custom state whose marker is `r` |
| `[[Acme Corp]]`, `[[acme]]` | with a field referring to that node, by label or ID |
| `@Acme Corp` | the node itself; in `$query(text, under)`, when it or one of its mirrors is under `under` (M65) |
| `[key:: value]` | with a `key` value equal to the text, ignoring case: `[client:: acme]`, `[due:: 2026-10-10]`. A calculated or computed field's value counts: `[total:: 2050]`. Compare with a formula: `=(total > 1000)` |
| `=(expr)` | where the JSONata formula is true for the node |
| `word`, `"two words"` | whose label contains it, ignoring case, or else its ID, a type, a tag, or a field's key or value. A label with a template also by its result: `"Goal 2"` finds `<<Goal {n}>>` with `n:: 2` |
| `jour*`, `*notes` | with one of those texts matching whole, `*` standing for any characters |
| `^word`, `^journal*` | by its ID only |

- **Combining.** A space means and, `|` or, parentheses group, and `!` negates a term or group: `+task (#red | #blue) ![x] ![[Erik]]`.
- **Mirrors.** A query matches a node in its own place, never a mirror, so a node mirrored in three places is one result.
- **Archived nodes (M63).** Nodes tagged `archived` are left out unless the query names `#archived`.
- **System fields (M11)** keep their `_` keys in terms and filters: `[_state:: done]`, `[_id:: t9x1]`, `[_tags:: urgent]`, `=(_parent._label = "Inbox")`. The file's subfields are keys too: `[_file.extension:: csv]`, `sort:: _file.modified desc` (M98).
- **Filters are formulas.** There are no comparison operators in the query itself: write `=(due < $date() and hours > 2)`. Formulas in queries may use `$date()` and `$date("this-week")`, not generators. See formulas.md.
- **Hyphenated keys in filters** need backticks: ``=(`days-left` < 3)``.

## View settings (M64)

View settings (Semantics M64); how they look is up to the editor:

| Setting | Value |
|---|---|
| `view` | `table`, `list`, `columns` (the groups side by side) or `calendar`; not `board`, which is only for other nodes |
| `fields` | one child field line per field shown (below) |
| `sort` | conditions separated by `;`, each `field <asc|desc> <number|num|text|date>`, asc and text by default, text comparing digits as numbers (`30` before `120`): `sort:: flow; due desc date` |
| `group` | a field to group by: `group:: project`, or `_state`, `_tags` or `_types`. A result with several values is in the group of each |
| `footer` | `=expr` over the results, with their nodes as `$`: `=($sum(hours))`. Shown with each group or column |

`sort` and `group` may also go under the `view::` line, as on a board of a node (M100). The search's own `sort::` or `group::` line comes first, so write each in one place only. `fields` and `footer` always go on the search's own lines:

```
? +task ![x]
	view:: columns
		group:: project
		sort:: due
	footer:: =($sum(hours))
```

### Fields

```
? +timelog =(date in $date("this-month"))
	view:: table
	sort:: date desc
	fields::
		_label::
		date::
		client::
		hours::
		daysago:: =($days(date, $date()))
```

- `key::` shows a field. System fields keep their `_` keys: `_label::`, `_id::`, `_state::`, `_tags::`. `key:: =expr` is a template field, computed per row, output only.
- Nothing else goes under `fields::`: no `header`, `width` or `format`. Name a template column by its key.
- `columns::` is the old name of `fields::`.

## Views of other nodes (M100 to M103)

`view:: list`, `board` (cards in columns), `columns` (the nodes themselves in columns) or `chat` on a node that is no search, or as a root field of a file, shows its children that way; settings go under the `view::` line. An unknown value is ignored. `board` and `chat` are no views of a search.

On a `list` or a board, the child nodes are the groups and their child nodes the cards; with `group:: status` under `view::`, the child nodes are the cards, grouped by that field. A `list` with an empty `group::` shows the child nodes with no groups.

What the cards of a board show is set under `view::` too, each with a field's key or `=expr`:

```
Sprint
	view:: board
		title:: _name
		subtitle:: client
		icon:: =(due < $date() ? "🔥" : icon)
		meta:: due; owner
		counter:: =(C ? $count(C[S="done"]) & "/" & $count(C))
	To do
		Write the launch post +task #site
			client:: [[Acme Corp]]
			due:: 2026-12-28
			owner:: Anna
```

| Setting | Shows | Without it |
|---|---|---|
| `title` | the main text | `_name`, the label without its last tags |
| `subtitle` | a line under the title | nothing |
| `icon` | an emoji, or one or two characters | the node's own `icon` field |
| `meta` | short values without their names, several with `;` | the types, and the tags the title leaves out |
| `counter` | a number or short value | `_children`, how many child nodes |

Write only those that differ from what shows without them. An empty one, `meta::`, shows nothing. `fields::` under `view::` adds fields with their names. They do nothing on `columns`, `chat` or a search.

In a chat, each child node is a message, in file order, with no fields needed:

```
Launch chat
	view:: chat
	Is the draft ready? ^m0p6rx
		user:: me
		sent:: 2026-12-25 18:29:54
	Yes, with two open questions ^chat-h3k9wd
		user:: AI
		sent:: 2026-12-25 18:31:46
		reply to:: [[Is the draft ready?^m0p6rx]]
		reactions::
			✅:: me; Anna
			👍🏼:: Anna
		The price
		The date
```

- To add a message, write a node last, with `user::` and `sent::` (local date and time, as `2026-12-25 18:40:02`), and no ID. `user:: me` is only the person whose chat it is; never write it on your own messages. Older files have `me:: true` for it. When the message's type calculates one of these (M87), don't write it: the calculated value counts. A formula written for one, `user:: =(owner)`, counts by its result.
- To reply, add `reply to:: [[Name^id]]` after `sent::`. If the message you answer has no ID, give it one: `chat-` and six random letters and digits. Leave an ID it has.
- To react, add your name last in the emoji's field under `reactions::`, once per emoji: `✅:: me; AI`. Add the fields that are missing. Older files have a plain list with no names, `reactions:: ✅; 👍🏼`, which is still read; leave it, and add the field under it.
- The label is the message's first line; more lines are child nodes.
- Text with `::` in a message is quoted, and an ID it is given goes on a field line, since `"key:: value" ^x1` keeps its quotes: `"key:: value"` with `_id:: chat-gk46gt` under it. So does one for a message that is only `?`, since `? ^x1` is a search.

## Writing searches well

- Put the search where the user will look for it: a project node, the workspace file, or today's date node for a quick `?`.
- Prefer types, tags and states over words; a word also matches IDs, types, tags, and field keys and values, so it finds more than you may mean.
- Use `![x]` for "not done": it also covers custom states based on done.
- When a filter repeats, make it a calculated field on the type (`late:: =(…)`) and query `=(late)`.
- Don't write results, counts or dates computed from the query into the file.
