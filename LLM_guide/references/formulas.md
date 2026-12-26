# Ord formulas (JSONata)

Rules: Semantics M36 to M45, M87.

A formula is a JSONata 2.x expression written as `=(…)` (M41, Spec L12). Without spaces it needs no parentheses: `=$sum(x)`, `=price*qty`, `=_name` and `=2*x` are formulas wherever `=(…)` is (L12). It ends at a space, tab or `;` outside parentheses and strings, and `.`, `,`, `:`, `?` or `!` at its end are prose. Wrap it in parentheses when it has spaces: `=(price * qty)`. Inside the parentheses, `;` doesn't split a field's items (C15), so `=($a := 2; $a * 3)` is one value. In a field's value, a formula can run over several lines (C52): leave `=(` open at the end of the field line, or of a line of only the formula under it, indent the lines after it, and close it with `)`, like a code block:

```
total:: =(
	$sum(
		_children.(price * qty)
	)
)
```

A node line that is only the formula can run over lines the same way, and keeps its child lines after the closing `)`. A formula after other text in a label stays on one line.

## Where formulas go

| Where | Written | Notes |
|---|---|---|
| Computed field, on a node | `total:: =($sum(_children.amount))` on the node's field line, or `=(…)` alone on a child line of `total::` | Written by hand, for that node only. Each formula is an item: its result, one item per list element (M39). Mix with plain items: `tags:: draft; =(project._tags)` |
| Calculated field, on a type | `total:: =($sum(_children.amount))` under `fields::`, the formula on the key's line | Every node of the type has it, never written on them (M87); editors show `total = 1200` first under the node. A node can't write it (M87.1). Changing the formula changes no file |
| One-time formula | `due:: ~$date()`, `code:: ~("T-" & $seq(3))`, `_id:: ~$slug(_label)` on a type, `^~$id()` for a node's ID | Evaluated once and replaced in the file by its result (M85), which for an ID must be an unused name; on a type, written on each node and replaced there. An error stays, shown after it |
| Check, under a field definition | `valid:: =($value in ["low", "high"])` | A result that isn't true is the error M40; the value stays |
| A whole label or field item, as a template | `<<Total {a + b}>>` | Never written into the file; its result is read as Ord (M99). `=(…)` in a label is text |
| Query, template column, footer | `=(due < $date())` | Output only, see queries.md |

A type's formula is calculated on its nodes without being written there (M87); everything else a node has is written on it (M37). On a node, a formula can go wherever a value goes, inline fields included, and a field can hold several; editors show each result after its formula. A node can't override a calculated field: writing `total:: 12` on it is the error M87.1. A type can't calculate `_label` (M58.1). Not on settings: `footer:: =(…)` or `color:: =(…)` on a type, tag or field definition, or on a search, is the error M39 and isn't evaluated; a field definition's `value` and `valid` are the exceptions.

## The data model a formula sees

- `$` is the current node, so bare names are its fields: `due`, `hours`, `client`.
- `$` and `$$` are JSONata's: the formula's node at the top level. `$$$` is the workspace; its `_children` are each file's root node. There is no `$root`.
- A field with one value is that value; several values are an array.
- Numbers are numbers, booleans booleans. An unquoted `null`, `{}` or `[]` as a field's item is null, an empty object or an empty list, and quoted it is text. A field without items is nothing, not null. Dates, datetimes, weeks and months are ISO text, so `due < $date()` compares correctly. Text compares character by character, and a space sorts before `T`, so write datetimes with a space, as `$datetime()` gives them: `start:: 2026-10-15 14:30`, not `2026-10-15T14:30`. Mixed, `"2026-10-15T09:00" < "2026-10-15 14:30"` is false.
- System fields have their `_` keys: `_label` (with its tags), `_name` (the label without the tags at its end, each formula replaced by its result, as links match it: `Send proof #mail` is `Send proof`, `Parent =("bad")` is `Parent bad`; alias `N`), `_result` (the results of the label's formulas, alias `R`; an object result's members are read through it, `R.a`, not as the node's fields), `_id`, `_types` (an array of types), `_state`, `_tags` (nested tags as `project/apollo`), `_parent` (the owner), `_children` (child nodes, not field items) and `_file` (the path of the node's file, alias `F`), with the subfields `path`, `name` (`plan.ord`), `basename` (`plan`), `extension` (`ord`), `created`, `modified` and `type` (`text/plain`) right after it, as `F.name` (M98). A mirror child stands for its source in `_children` (M49).
- A reference field's value is the node it refers to: `client._label`, `owner.email`.
- A field with field children is an object: with `contact::` holding `primary:: anna` on a child line, `contact.primary` is `anna`. A formula in such a nested field line is evaluated on the node, not on the field: `$`, `_label`, `_parent` and the rest are the node's, at any depth (M41). Steps continue through references only when the field is a reference field (`options:: +person`).
- A result that is an object is Ord fields (M39): `=({"a": 1, "b": {"c": 2}})` shows `a = 1`, then `b::` with `c = 2` under it, under its line, as calculated fields show (`a:: 1, b.c:: 2` where it must fit one line, as in a name), and `x:: ~({"a": 1, "b": {"c": 2}})` is written as `x::` with `a:: 1` and `b::` under it, `c:: 2` under `b::`. A list is items joined by `; `. Several objects, and a list with nothing or a nested list in it, are index fields under the field: `x:: ~([{"a": 1}, {"a": 2}])` becomes `x::` with `0::` and `1::` under it, `a:: 1` under the first and `a:: 2` under the second (J20), and formulas read `x` back as that list (M41). JSON read as Ord writes several objects as a field line each instead (J10). `{}` is written `{}`.
- Keys that aren't plain JSONata names go in backticks: `` `Project lead`.email ``. That includes every key with a `-`: `days-left` reads as `days - left`, so write `` `days-left` ``. Prefer keys without `-` for fields other formulas use.
- A node has only the fields written on it; a type adds nothing at read time.
- A result can be a function, and other formulas call it: `double:: =(function($x){ $x * 2 })` on `Lib`, then `$node("Lib").double(21)` is 42. Its `$` and bare names are `Lib`'s, so pass the caller in: `$node("Lib").label($$)`, since `$` inside the path is `Lib`. Editors show it as `ƒ($x)`. A one-time formula can't give one.
- Workspace formulas: a `+_formula` node, in any file, gives a `$` name to every formula: its `name` is the name, without `$`, and its `formula` the value or formula. Then `$double(21)` works anywhere:

  ```ord
  Double +_formula
  	name:: double
  	formula:: =(function($x){ $x * 2 })
  Rate +_formula
  	name:: rate
  	formula:: 0.25
  ```

  In `formula`, `$` is `$$$`, the workspace, wherever it is written. Names must be `$` names and not a function's (`sum`, `node`): M41.1; given twice: M41.2; no `name`: M41.3. `formulas::` is an ordinary field.
- A workspace function can take the calling node without it being passed: give it a signature with `o-` on its first parameter, which is then the caller's `$` when left out. `inh:: =(function($n, $f)<o-s:x>{ $lookup($ancestors($n), $f)[0] })`, then `$inh("project")` on any node, and `$ancestors().$label()` with `label:: =(function($n)<o-:s>{ $n._label })` calls it on each. Bare `$` in its body is still `$root`; use the parameter. Use `x-` instead of `o-` if it may be given a list (in a group-by `{…}`). A signature also checks the argument count: `?` marks one optional.
- Everything else is JSONata: mapping `_children.(price * qty)`, filtering `_children[_state != "done"]`, `&` for text, `+` for numbers only, `and`, `or`, `$not()`, `? :`, `in`, array literals, `$x := …` bindings, and `$`-functions.

## Ord's functions (M42, M43, M74 to M76)

| Function | Gives |
|---|---|
| `$node(text)` | The node with that ID, else that label, like a link. `$node("^i42")` matches the ID only. `$node("i42").gross` |
| `$nodes(under?)` | Every node, at any depth, in file order; with `under` (a node or its ID or label), the nodes under it. Filter on any field: `$nodes()["task" in _types and _state != "done"]` |
| `$ancestors(node?)` | The node's ancestors, the nearest first, its file's root last; of the formula's node without `node`. `$ancestors()["project" in _types][0]` is the nearest project (M91) |
| `$query(text, under?)` | The nodes an Ord query matches, by the query rules (queries.md): `$query("+task #project [ ]")`. No formula inside: filter the result instead |
| `$date()`, `$datetime()`, `$time()` | Today, now, the time now, local: `2026-10-22`, `2026-10-22 14:30`, `14:30` (no seconds) |
| `$now()` | JSONata's: the date and time in UTC, `2026-10-22T12:30:05.123Z`; with a picture and zone, `$now("[H01]:[m01]", "+0200")` |
| `$date(text, days?)` | The date of ISO text or a date name, shifted by whole days: `$date(due, 7)`, `$date("tomorrow")`, `$date("next-monday")`; of a datetime, its date |
| `$datetime(text, days?, precision?)` | The same as a datetime, a date at midnight: `$datetime(start, 1)` keeps the time |
| `$time(text, precision?)` | A datetime's time, `09:15`; a date's is `00:00` |
| precision | `"minutes"` (the default for now) or `"seconds"`: `$time("seconds")` is `14:30:05`; `$datetime(due, 0, "seconds")` writes `due` to the second, with a space before the time |
| `$date(period)` | A period name gives all its dates: `due in $date("this-week")` |
| `$days(a, b?)` | Whole days from a to b, or from today to a: `$days(due)` |
| `$format(x, picture)` | A number or date with a JSONata picture: `$format(1234.5, "#,##0.00")` gives `1,234.50` |
| `$slug(text)` | A slug (M45): lowercase, accents removed, other runs to `-`, leading digits dropped. `"Åsa Öberg!"` gives `asa-oberg`. `$slug()`, no argument: the slug of the node's name (M82) |
| `$first(x)`, `$last(x)` | The first or last value |
| `$seq(n)` | In `~` (M93): the next number of the field on the type's nodes; in `=`: the nth call in this evaluation. At least n digits |
| `$uuid()`, `$id()`, `$sid()` | (M93) A UUID, six random characters, the name's slug plus three random characters (`buy-milk-y7k`) |

Date names: `today`, `tomorrow`, `yesterday`, `monday` to `sunday` (the next one, today included), `this-monday`, `next-monday`, `last-monday` and so on, and the periods `this-week`, `next-week`, `last-week`, and the same for `month` and `year`. Weeks start on Monday (ISO 8601).

JSONata's built-ins work as usual: text (`$uppercase`, `$lowercase`, `$substring`, `$contains`, `$split`, `$join`, `$replace`, `$trim`, `$pad`, `$match`, `$length`, `$string`), numbers (`$sum`, `$count`, `$average`, `$min`, `$max`, `$round`, `$floor`, `$ceil`, `$abs`, `$number`, `$formatNumber`) and lists (`$exists`, `$distinct`, `$sort`, `$reverse`, `$map`, `$filter`, `$reduce`).

## Rules

- **Date arithmetic.** Dates are text, so `due + 7` doesn't work. Use `$date(due, 7)` and `$days(start, end)`.
- **Datetimes with a space.** Write `2026-10-15 14:30`, the form `$datetime()` gives, so datetimes compare correctly with `<` and `>`.
- **Purity.** Only `$date()`, `$datetime()` and `$time()` without an argument or with a date name, `$days()` with one argument, `$now()` and `$millis()` follow the clock. Ord's are local time; JSONata's `$now()` is UTC. There is no `$today()`: write `$date()`.
- **Generators.** `$uuid`, `$id` and `$sid` work in `=` formulas as `$random()` does: the value changes whenever the formula is evaluated again. For a value that stays, use `~`. `$seq` in `=` counts its calls in one evaluation (M93).
- **`~` writes once.** `~$date()` becomes the date once the cursor leaves it; `=$date()` stays a formula and follows the clock. A result is written as any field is: `~(["a"])` gives `a;`, text with `;` or a line break is quoted. In a field, an empty result (nothing, `""`, `[]`) leaves the field empty: `x:: ~(missing ?: "")` becomes `x::`; an error keeps the formula. `auto expr` is gone: write `~(expr)`.
- **Errors and cycles (M44).** A failing formula (M44.3), a cycle (M44.1) or a dependency on a cycle (M44.2) leaves the field empty with a diagnostic. Cycles are per node, so `hours:: =($sum(_children.hours))` on a tree is fine.
- **`valid` checks (M40).** Each written value is checked on its own as `$value`, with all of the field's values as `$values`; a calculated field's result is checked once.

## Examples

```
Invoice +_type
	name:: invoice
	fields::
		client::
			options:: +company
		net:: =($sum(_children.amount))
		gross:: =(net * 1.25)
		code:: ~("INV-" & $seq(3))
Task +_type
	name:: task
	fields::
		due::
		late:: =($exists(due) and due < $date() and _state != "done")
		daysleft:: =($days(due))
		thisweek:: =(due in $date("this-week"))
		priority::
			valid:: =($value in ["low", "medium", "high"])
Plant +_type
	name:: plant
	fields::
		watered::
		every::
		next:: =($date(watered, every))
		thirsty:: =(next <= $date())
Person +_type
	name:: person
	fields::
		_id:: ~$slug(_label)
		full name:: =(first & " " & last)
		initials:: =($uppercase($substring(first, 0, 1) & $substring(last, 0, 1)))
```

More one-liners:

- `=($count(_children[_state = "done"]))`: done children
- `=($node("i42").gross)`: a field on another node
- `=("task" in _types)`: has the type (`_types` is a list, so use `in`, not `=`)
- ``=(`days-left` < 3)``: a hyphenated field, in backticks
- `=($count(_children[("task" in _types) and _state != "done"]))`: open tasks under this node
- `=($count($nodes($)[("task" in _types) and _state != "done"]))`: open tasks at any depth under this node
- `=($count($query("+task [ ]")))`: open tasks in the workspace, by the query rules (`#project` also matches `#project/apollo`)
- `=($sum($query("+task", "Apollo").hours))`: hours of the tasks under the node `Apollo`
- `=(_parent._label)`: the owner's label
- `=($node("date-" & $date()))`: today's date node
- `=($sum(_children.(price * qty)))`: a sum of products
- `=($format(net, "#,##0.00") & " SEK")`: formatted text
