# Changelog

From 0.4.0-draft, the specs in this repository share one version: the [Ord specification](Ord_Specification.md), [Test format](Test_format.md), [Semantics](Semantics.md), [JSON mapping](JSON_mapping.md), [CSV mapping](CSV_mapping.md), the informative [Grammar](Grammar.md) and, from 0.6.0-draft, the informative [LLM guide](LLM_guide/GUIDE.md). Before that, each spec had its own version, listed under its name below.

**Retired IDs.** These rule IDs were removed and are never reused: C17, C18, C20, C28, C39, L9, L15, J13, J14, M9, M19.1, M19.2, M20.2, M30.1 to M30.4, M32 to M35, M38, J1, J1.1, J1.2, J1.3, J3a, J16, V10, M14.2, M88.1, M60.1, M85.1, M90, V16.1, M22.2, M97.1.

## Unreleased

### Spec

- L8, L6, L32: an ID can be a **one-time formula**, `Fix login ^~$id()` or `^~("BE" & $seq(3))`, short for `[_id:: ~…]`; a tool writes its result as the ID, `^BE007` (Semantics M85). `^~` followed by a formula was text before; `\^~$id()` is text. Two IDs on a label, of either kind, are the error `L8`, and an `(` that never closes the warning `L12`. Grammar: `id`. LLM guide: GUIDE.md, the brief's table and formulas.md.
- C9: a line's **level** is read from its indent in one kind of character, its first: a tab is a level, and **two spaces are a level**. The rest of the indent adds no level: spaces after tabs, tabs after spaces, and the last space of an odd run. It stays part of the indent, not text, with the warning `C9.1`, and a writer doesn't write it (C44). A line's parent is the nearest line above with a lower level. Before, a tab and a space each counted as 1, so a hidden space at the start of a line's text, as deleting `def` from `def +_type` leaves, made the line a sibling of its child lines. A file is indented in the kind of its first indented line; a line indented in the other kind is `C9.2`, a warning. A file indented with one space per level now reads flat, and three spaces under two are siblings, not a child. Positions, and the indent blocks (C31) and formulas (C52) take from their lines, still count characters. Grammar step 9 follows; Test format D9 no longer points at C9.
- M22: in `[[Label^id]]` the label is the text the reference is shown with, not a copy of the node's name, so `[[Groups^g1]]` can link a node with a longer label. The warning `M22.2`, for a label that no longer matches the node, is removed.
- L37, new; L35: a field's value that is only a checkbox, `paid:: [ ]` or `[paid:: [x]]`, has the value form `checkbox`, with the same markers as a node's state (L11), custom ones included. Its text is as before, and it doesn't change the node's state. A dump writes `checkbox` after it. Grammar: `checkbox`. LLM guide: GUIDE.md and the table of value forms in brief.md.
- L14: a link's target that starts with a scheme of two or more characters and a `:`, as `[Anna](mailto:anna@example.com)` or `[Call](tel:+46701234567)`, is a URL, not a path, so it isn't checked as a path to a file (Semantics M48.1). It was a `_url` before too. LLM guide: no change.
- L36: a template's result is read as text written in its place is (Semantics M99), and templates inside other text are always text.
- L14: a **URL or path in angle brackets**, `<./local file.txt>` or `<https://example.com>`, is a `_url` too, read without the brackets, so a path to a file with spaces needs no Markdown link. It starts as a bare URL or path does, holds no `<` or `>`, and ends at its `>` on the same line; `<local file.txt>` and an unclosed `<./x` are text. A URL or path, bare or in angle brackets, may also start right after a `(` or `[` that starts as L3 says, so `(https://example.com)` and `[./a.pdf]` are URLs, and a trailing `]` is not part of a bare one, as `)` isn't. Grammar: `angle-url`, `angle-path`.

### Semantics

- M62: a word in a query, with or without `*`, and `[_name:: value]` find a label with formulas, such as a template, by its **name with their results** as well as by what is written: `"Goal 2"`, `goal*2` and `[_name:: Goal 2]` match `<<Goal {n}>>` with `n:: 2`. Only the pattern with `*` was said to match the name (M23), and what a word without one matched wasn't. LLM guide: GUIDE.md.
- M93: `$seq` in a one-time formula counts each type and field on its own within a run, as the tests in Appendix A already show. LLM guide: no change.
- M20, M85, M93, M37, M51: a one-time formula for a node's ID, `^~expr` or `_id:: ~expr`, is no ID until its result is written, and is no `M20.3`. The result must be a name that no other node has as its ID; any other, an empty one included, stays with an error, where a field's `_id:: ~expr` was written whatever it gave. It comes before a type's `_id` formula, and a content template keeps it, so each copy gets an ID of its own. CSV mapping V19: a node with nodes under it gets its made-up ID in place of such a formula. Appendix A: new tests.

- M27, M28: **custom states are subfields of one `custom states` field**, a field line per state, with `marker` and `base` under it, in place of the one-line `state:: name [m] > base | …` setting. A state's name is its key, any key, so it can hold spaces, as `needs info::`, and is compared exactly; the marker is written without brackets, as `marker:: r`. What a node writes doesn't change: `[r] Fix login +bug`, `_state:: needs info`. New warnings: `M27.2`, a value on a state's key line or on the `custom states` line, or a line under a state other than `marker`, `base` and `description`, which is ignored; `M27.3`, a second `custom states` field, whose states are still read after the first's, or a `state` field, the earlier key; and `M28.3`, a `marker` that isn't one character, as `[r]`, which gives the state no marker. `M27.1` now also covers a node line under `custom states` that isn't a field. A `state` field is read with `M27.3` until the next version, and not after it: its value in the one-line form, or its field lines as under `custom states`. M53: the `_type` definition's `state` setting is now `custom states`. Appendix A: the state test uses the new form, with new tests for a name with a space and for the diagnostics. LLM guide: the `Task` type in GUIDE.md and the workspace recipe write their custom states under `custom states`, the States line describes it, a new gotcha says the `state` field is read one more version only, and the diagnostics reference lists `M27.2`, `M27.3` and `M28.3`.

- M48: a path that starts with `/`, in a mirror or a path link (L14), starts at the **workspace's root**, the folder with `Ord.workspace`, or, outside a folder workspace, the top of the folder the tool opened, not the file's folder, so `/work/plan.ord` is the same file from any file. One that names no file of the workspace is the warning `M48.1`, as a link that names no node is `M23.1`; a `/` path that doesn't end in a file name with an extension, as `/Users/anna`, may be a path on the computer and isn't checked. Appendix A: a new test. LLM guide: the Mirrors line in GUIDE.md says it.

- M98, new; M11, M41: `_file` has **subfields**: `path`, `name`, `basename`, `extension`, `created`, `modified` and `type`, the media type, as `_file.name` or `F.name` in a formula and `[_file.extension:: ord]` in a query. `_file` alone is the path, as before. One with no value, as `created` when the tool has no time for the file, is nothing. `M11.2` is also for a field written under `_file`. Appendix A: a new test. LLM guide: the system fields in GUIDE.md, formulas.md and queries.md, and `M11.2` in the diagnostics reference.

- M64, M100: a search's groups side by side are its view **`columns`**, which was `board`, and `columns` is also a view of any other node and of a file: the columns of a `board`, with the nodes themselves in place of cards. `board` is no value on a search any more, as `chat`: the results show as a list. Appendix A: the test of M64. LLM guide: View settings and Views of other nodes in queries.md.
- M100: what a **board's cards** show is set by `title`, `subtitle`, `icon`, `meta` and `counter` under the `view` line, each a field key or `=expr`. Without them, a card has the node's `_name`, its types and last tags under it, its own `icon` field and how many child nodes it has. LLM guide: Views of other nodes in queries.md.
- M100 to M103, new (section 9a): **views of a node, and the chat**. M100: `view` on a node that is no search, or at a file's root, is `list`, `board` or `chat`, and a value a tool doesn't know is ignored. M101: with `view:: chat`, a node's children are messages, and what `me`, `user`, `sent`, `reply to` and `reactions` say on them, missing and unreadable ones included. M102: what a chat writes for a message, a reply and a reaction. M103: how typed text is written so that each line is one node, by quotes or a backslash. Appendix A: a new test. LLM guide: Views of other nodes in queries.md, and a gotcha in GUIDE.md about an ID after a quoted label.
- M102: a chat writes `sent` as the device's local date and time to the second, `2026-12-25 18:40:02`, not in UTC with milliseconds. What M101 reads is unchanged. LLM guide: the example and how to add a message in queries.md.
- M101, M102: a message of one's own has **`user:: me`**, and a **reaction has its users**: a field under `reactions` with the emoji as key and the names as items, `👍:: me; Anna`. A user has an emoji once on a message, and only one's own can be taken away. A chat writes these; `me:: true` and `reactions:: ✅; 👍🏼`, which says nothing of whose they are, are still read. Appendix A: the chat test has both forms. LLM guide: the example, how to add a message and how to react in queries.md.
- M41: a formula reads an unquoted `null`, `{}` or `[]` among a field's items as null, an empty object and an empty list, as J7 does. Tools did already. LLM guide: formulas.md.
- M101: a message's `user`, `me` and `sent` can be **calculated by its type** (M87), and then go before written ones; one that fails or gives nothing is missing. `reply to` and `reactions` count only as written. LLM guide: Views of other nodes in queries.md.
- M101: a **formula written on a message** for `user`, `me` or `sent` counts by its result (M39), its first item, as a calculated one does; one that gives nothing or fails is missing, and `reply to` and `reactions` don't count by a formula's result. Ord web editor E14 says the same. LLM guide: how to add a message in queries.md.
- M102, M103: a message a chat sends has **no ID**. A message is given one when it is answered, if it has none, in the same edit as the reply. So `?` or `@` alone is written as typed, with no backslash, and an ID it gets goes on a field line. IDs already in files stay. LLM guide: how to add a message and how to reply in queries.md.
- M64, M72, E11: a search's result with several values of its `group` field, such as two tags or types, is **in the group of each**, once, as on a board of a node. Before, the values together were one group. The graph dump has a `result` line for each group. Appendix A: a new test of M64 and M72. LLM guide: the `group` setting in queries.md.
- M64: a search's `sort` and `group` can also be field lines **under its `view` line**, as a board of a node has them. The search's own lines work as before and come first, and `fields` and `footer` are only its own. Appendix A: the test of M64. LLM guide: View settings in queries.md.
- M46: a value that is a link is the **option that links to the same node**, however each is written, so with `options:: [[Part 1]]` the values `[[Part 1]]` and `[[^p1]]` give no warning. A link to another node still does. Appendix A: a new test. LLM guide: `options` in GUIDE.md.
- M11, M41: a node that writes `_backlinks` itself, or a field under it, gives the new error `M11.3`, and what it writes is ignored, so it gives no backlink. It couldn't be written before either, but had no error. A column of a search or a view, `_name`, `_file` and `_backlinks` with a formula included (M64), isn't a value on a node. Appendix A: a new test. LLM guide: the system fields in GUIDE.md and definitions.md, and `M11.3` and `M58.1` in diagnostics.md.
- M11, M23, M39, M41, M85, M97, M99: what they say of formulas in labels **agrees with L12**, where `=(…)` in a label is text: only a template as the whole label (L36) and one-time formulas (L32) are formulas there. So `Parent =("bad")` has that text as its name, and `<<Parent {"bad"}>>` has the name `Parent bad`. No rule changes. Ord specification L12, C52 and Grammar: the same, in wording. LLM guide: GUIDE.md, the table of marks in brief.md, formulas.md and definitions.md.

### JSON mapping

- J12: a string with a **parenthesis left open**, such as `"=(a"`, is quoted when JSON is read as Ord, `x:: "=(a"`, as V23 says for CSV, so that a `)` in a later line doesn't close it (Spec C52). So is an item that would take in one after it in its field, such as `=f(a` before `b)`. New tests. LLM guide: the brief.
- J7: a tool may offer an export with each formula's result in its place, as V14 says for CSV. LLM guide: no change.
- J7, J9; J1a, J4, J11: an **unquoted `null`** among a field's items, in lowercase, is JSON `null`, as a field without items is: `x:: null` gives `"x": null` and `c:: null; a` gives `"c": [null, "a"]`, where before it was the text `"null"`. Quoted, it is text, so the JSON string `"null"` is written `x:: "null"`. JSON `null` is still written as `key::`, and a line `null` is still the text `"null"`. LLM guide: the JSON section of brief.md.

### CSV mapping
- V15: an edit of a CSV file keeps each **cell it doesn't change** as the file has it, with its spaces and quotes, so `a;b` isn't written as `a; b`, and the file's columns in their order, those without a name or without cells included. LLM guide: no change.
- V15: an edit of a CSV file as Ord text also keeps the **label of a line it doesn't change**, with its forms, so `Send +task` isn't split into `_label` and `_types`, and the file's **rows in their order**, also where a row comes before its parent's. Before, every label with forms was split, and the rows came in the text's order. LLM guide: no change.
- V14, V15: a value over several lines is written to a CSV cell with **real line breaks**, never as `\n`. When a CSV file is edited, such a value has no Ord quotes where it reads as the same text without them, and gets the line endings of its cell, or else the file's. Before, an edited cell was written `"""a\nb"""`. A new test. LLM guide: Quoting in csv.md.
- V15: an edit of a CSV file as Ord text that changes only the **state, tags, types or other forms** of a line keeps the others in the label, so `Send +task #x` stays so when its row is checked. Before, every form of an edited line went in its column. LLM guide: no change.
- V15: an edit of a CSV file as Ord text that changes the **name** of a line also keeps the state, tags, types and other forms in the label where they were, so `Send +task #x` edited to `Sent +task #x` stays one label. Before, every form of a line with another name went in its column. LLM guide: no change.
- V15: when an edit of a CSV file as Ord text **takes away the whole name** of a row, and its line has nothing else, a tool where the text is edited in place keeps the row, with an empty label, its fields and the rows under it, until its line is taken out. Before, the blank line was no row, and the fields went to the row above. LLM guide: no change.
- V23: converting a CSV file to text keeps a **formula over several lines** a formula. Only `=(…)` and `~(…)` can run over lines in text (C52), so one such as `=$sum(…)` gets parentheses around its expression, `=($sum(…))`, and its line endings become `\n`; it was written in quotes, as text. A new test. LLM guide: Converting in csv.md.
- V23, V14: an item or label with a **parenthesis left open**, such as the cell `=(a`, is quoted when a CSV file is converted to text, so it doesn't take in the lines after it up to a `)` (C52). An item that would take in the one after it in its cell, as `=(a` before `b)`, is quoted when CSV is written. A new test. LLM guide: Converting in csv.md.

### Ord web editor

- E17, new (section 2): which **addresses** a tap or click on a link opens, by an allow list of schemes: the web, `mailto:`, `tel:` and similar. Any other, such as `javascript:`, is only copied. LLM guide: no change.
- E11, E16: **columns**, on a search and on any other node: as a board, with the nodes drawn and edited as in the outline, and dragged by their grips.
- E11: the head of a **board**, a list and columns, and a search's settings, have a menu to pick the fields that show, and on cards what each card setting (M100) shows. LLM guide: no change.
- E18, new (section 6); E11: with **no file open**, the editor shows an empty background with tips. There is no scratch file any more. LLM guide: no change.
- E11: how a **card** is laid out, with an icon, a subtitle, a meta line and a counter that the card settings (M100) fill. A card's types and last tags are under its title, not in it.
- E11, E16, new (section 2): how the **board** looks, and how its cards are opened, moved and added, as the editor already does.
- E11: on a board grouped by a field, a card whose value links to the same node as one of the field's options, written another way, is in the option's column. LLM guide: no change.
- E14, E15, new (section 2): how the **chat** looks, and how messages are sent, answered, reacted to and zoomed into. A message's time shows only while the message is selected, by a tap or click on it. A reaction is one's own, once per emoji, and a tap on one takes only one's own away, or adds it to those of others. LLM guide: no change.
- E15: on a touch screen, a swipe down on a chat's message field closes the keyboard, from 60 pixels. LLM guide: no change.
- E15: a hold zooms in on a chat's message after 0.8 seconds, not after a second. LLM guide: no change.
- E15: a reply in a chat starts with a swipe to the right on a message's bubble, not to the left, and not with one that starts beside the bubble. LLM guide: no change.
- E14: in a chat with senders' circles, messages to the left without a `user` have an empty circle, not only the room for one. LLM guide: no change.
- E15: the selected message in a chat shows its reply button, by touch too, and a click on a reply button answers also while a message is selected. LLM guide: no change.
- E15: picking an emoji in a chat's reaction panel that is one's own on the message already takes it away, as a tap on it at the bubble does. Before, nothing was written. LLM guide: no change.
- E15: a chat's reaction panel marks the emojis that the user has given the message already. LLM guide: no change.
- E16: a board's card held for 0.8 seconds, by a finger or the mouse, is zoomed in on, also on a search's board. LLM guide: no change.
- E16: a board's card whose node has fields that the card doesn't show, also on a search's board, has the faint symbol a chat's message has. LLM guide: no change.
- E11, E14: on a phone, only a board covers the whole screen. A search, a list and a chat leave a strip of the editor at the left and have no close button. LLM guide: no change.
- E14: a chat's bubbles show **no fields**, written or calculated, and no results of formulas in them. A message with fields that aren't the chat's own ends with a faint symbol of a bulleted list. LLM guide: no change.
- M89: a pin's path that starts with `/` starts at the workspace's root, as a mirror's does (M48), so `/work/plan.ord` pins the same file as `./work/plan.ord` and `work/plan.ord`. `M89.3` is for one that names nothing in the workspace, or a folder without its `/`, not for the leading `/`. Pins without it mean what they did. LLM guide: the pins line in GUIDE.md says it.
- E12, new (section 2): how the editor shows and stores **images and files**. An image of the workspace is drawn under a line that is only a link to it, and never written. A file added to a node is stored in `files` at the workspace's root and linked by its path, as `/files/login-page.png`.
- E13, new (section 2): how the editor draws and changes a **checkbox that is a field's value** (L37), and what `[` writes where a field line has no value yet.
- E13: a tap or click on a field's checkbox takes it from `[ ]` to `[y]`, `[n]` and back, drawn blue, green and red, where it went in the order a node's checkbox goes. Any other marker, such as `[x]`, goes to `[ ]`. LLM guide: checkboxes as values in GUIDE.md.
- M96, E12: the new workspace setting `upload` names the folder added files are stored in: from the workspace's root, as `/pictures`, or with `./` from the note's folder, linked as `./login-page.png`. Without it they go in `/files/`, as before.
- E11: every view with a group picker offers grouping by **tags and types**, also when no node there has any. LLM guide: the `group` setting in queries.md.
- E11: a node's **list can be ungrouped**: with an empty `group::` under its `view::` line it shows the node's child nodes with no headings. LLM guide: Views of other nodes in queries.md.

### LLM guide

- GUIDE.md, brief.md: how to shape a file, a style recommendation, not a rule: no top node named after the file, what the file is for in prose on its first root line, sections and entries as root nodes, and a field's prose on child lines under the field, with short values on the field line. GUIDE.md has a wrong and right example and a check in Before you finish. recipes.md: converting Markdown, a document's title and opening paragraph and its front matter follow it.
- GUIDE.md: which path to write: `/` from the workspace's root as the usual form, `./` for files that move together with the note.
- brief.md, GUIDE.md: Ord syntax that prose only mentions goes in backticks, as `` `due::` `` and `` `#urgent` ``, so it doesn't become a field or a tag. A rule in the brief and a check in Before you finish.
- M97: a type's `template` setting, with `pattern` and `target`, is gone, and with it the warning `M97.1`, templates inside other text, and putting back an edited template. Instead a type gives its nodes' names a template as a field's value, `_name:: <<Title ({year})>>` under `fields::`, written in the label once, when a node is given the type, the label's text in the place of the template's placeholder. M37, M58: `_name` may have that value, and no other. To change a definition: `pattern:: Title <<({year})>>` is `_name:: <<Title ({year})>>`, and a pattern with a field as its `target` is that field's value, one template around it all. LLM guide: GUIDE.md, the brief, the formula and diagnostics references. Appendix A: a new test.
- M87: only `=` makes a calculated field. A template alone as a field definition's value, `edition:: <<{year}>>`, is written on the nodes, as any value is; `=(<<{year}>>)` calculates it.
- M99, new: the result of a template that is a whole label or field item (L36) is read as Ord: its links, tags and other marks are the node's, and a field's item has the value form it reads as. The result of a formula, `=(…)`, is as before. Appendix A: a new test.
- references/definitions.md, new: lists of every setting of `+_type`, `+_tag`, `+_field` and `+_formula`, each with an example and its rule, the built-in states and the parts of a custom one, the system fields with their formula aliases and how each is written, the parts of `_file`, and the 12 color names. GUIDE.md and README.md link it.
- diagnostics.md: `C9.1`, `C9.2`, `M24.1`, `J19.1`, `J25` and `J28`, which were missing, and that `M48.1` is for path links too.
- GUIDE.md: `_backlinks` among the system fields, `custom states` in place of `state` among a type's settings, and that `M39` is for a formula on a setting, not on an ordinary node, as M39 says.

## 0.10.0-draft (2026-12-17)

### Workspaces

- F6, new: a **workspace** is a set of files read together, each with a path and its text, however a tool gets them: a folder, text fields in a web page, the files of a test, or one file alone. Everything the specs say about a workspace holds for any of them. F3 to F5: a folder with an `Ord.workspace` file is Ord's own way to define one, a **folder workspace**. The workspace file marks the folder and has no other role: it is read as any other Ord file, and its settings no longer come first (M96).
- M5, M11 (`_file`), M41: paths are the files' paths in the workspace, not relative to a folder.
- M77: formulas are evaluated in a time zone the tool gives, as it gives the time now; the `time zone` setting is the Ord web editor's.
- V16: CSV files have no settings. A CSV mapper takes `label column` and `delimiter` as options from the tool, else the guesses V3 and V5 make; a file whose labels aren't in its first column is better given a `_label` column. `V16.1` is retired.

### Ord web editor

- New informative companion, [Ord web editor](Ord_web_editor.md): the reference editor's spec. It holds what isn't part of the language, moved out of the normative specs so that they say only what files mean and what is written into them.
- Workspace features: settings (M96), the workspace's name (M88), pins (M89, with `M89.1` to `M89.3`) and built-in nodes (M95) move here from Semantics and keep their IDs, and date nodes (E1) from the journal's informative note. `_today` is gone. Semantics keeps `_setting` as a system type whose field lines are data, and leaves IDs that start with `_` for nodes a tool makes (M92).
- M95: `_version` is a built-in node too: the versions of the specification, the editor and its server.
- E1: the journal is now **date nodes**: their IDs are `date-` and the date, as `^date-2026-10-12`, and their setting is `date`, not `journal`. Semantics M74's example follows.
- Commands, new (section 5): E9, each command has a stable **name**, as `today` or `cycle-state`, that files use in place of its palette label; E10, the `shortcut` editor setting, a field line per command name with its keys; M89, a pin can be a command, `command:: today`, by its name. W2 moves into this section.
- Editor behaviour, E2 to E8: how the editor shows things, what it suggests and when it writes, from M19, M24, M39, M41, M46, M48, M50, M52, M84, M85, M87, M97, L36 and F3. W2 and W3 move here from the Spec and keep their IDs.

### Spec

- W2, W3: moved to the Ord web editor. L36, F3: what editors do is in the Ord web editor.

- C22: a backslash in `"` quotes that starts no escape is kept, with the next character, without a warning. The diagnostic `C22` is gone.
- L36, new: JSONata 2.3 template strings, `<<text {expression}>>` and `«…»`, are a `_result` formula as a whole label (its types, ID, tags and inline fields may follow) or a whole field item, as a quoted one is whole, and inside any formula. Inside other text, they are text. Read as JSONata reads them; one whose `<<` a space or tab follows is text unless it has a `{…}` expression, so `« {1+1}»` is a template and `« Bonjour »` is text. A tool shows the result in the template's place and doesn't write it. C15: a template hides `;`.
- L12: in a node's label, `=` starts no formula: `Total =(a + b)` is text. Formulas in labels are `~` one-time ones (L32) and templates (L36); inline fields keep theirs. C52: a node line that is only `=(` continues over lines only under a field line.

### Semantics

- M2, M3: a rule is normative when what it decides can be checked from the files: the graph dump, the diagnostics, or what a tool writes (`change` tests). How things are shown, suggestions, and when a tool writes are implementation; the Ord web editor's are in its spec.
- M39: an item's **text**, a node as its label, a function as `ƒ($x)` and an object in one line, is defined here, not as what an editor shows. M72: the graph dump's `calc` lines use it, and list a search's results in its result order (M62), not as an editor lists them.
- M62: a search node's result order without `sort` is normative, not an editor's.
- M23: references resolve from the names as written, then again after the formulas are evaluated, at most twice, so the graph doesn't depend on how the workspace was edited.
- M43: when a formula is evaluated again is implementation. M93: a tool may evaluate an `_id` formula again before it makes an ID up.
- M94: a checkbox is M66, not M19.
- M11, L2, L10, M21: the system field `_link` is now `_reference`. `[[Anna]]` is short for `[_reference:: [[Anna]]]`; `_link` is a reserved key (M92) like any other.
- M11, M41: the new system field `_backlinks`, `B`, the nodes that refer to a node by the referring field's key, and `F` for `_file`.
- M90 retired: a tool may warn about paths that only work on one machine, as a diagnostic of its own (M3).
- M95: the new built-in ID `^_shortcuts` lists the tool's keyboard shortcuts in effect, those the workspace sets first.
- M10: a field key written more than once on a node is normal: each value, from its lines, inline fields or a tag (M47), adds to the field's list. There is no warning for it.
- M48.1 widened: a path link (L14) that names no file is the warning too.
- M89.1 to M89.3, new: the pins' warnings, a mirror, a reference with more text, and a path that names nothing.
- M24: a field definition's new `reference` setting. `reference:: true` makes a field a reference field to any node, so a plain value is a reference without `[[…]]`; with `options` that name types, to nodes of those types. `reference:: false` with `options` that name a type is the new error `M24.1`. M56 and the `_field` system type list it. A nested field definition named `reference` is now this setting. M47: on a reference field whose `options` name no type, a tag never names a node.
- M41: formulas are JSONata 2.3, with template strings.
- M97, new: a type's `template` settings, each a `pattern` with templates in its text and a `target`, `_name` or a field: a node's target is fitted to the pattern, the pattern's spaces and missing templates put back after an edit, an edited template kept, and its value is its text with the templates' results, spaces collapsed and trimmed. In a target, templates may stand inside text.

- M96, new: settings. A node with the new system type `_setting` (M53) holds settings as field lines, in any file of the workspace: `workspace`, the workspace's own, and `editor`, an editor's, with groups as field lines under them. Every one counts, merged at every depth; a setting written twice takes the first value, the workspace file's first, then the other files' by path. Anywhere else, `workspace` and `editor` are ordinary fields.
- M96: the workspace settings are `name`, `icon` and `description` (M88), `pinned` (M89), `journal`, `csv` (CSV mapping V16) and, new, `time zone`: the time zone the clock reads (M77), a name, as `Europe/Stockholm`, or an offset, as `+01:00`. One that is neither is the warning `M96.1`. JSONata's `$now()` and `$millis()` stay UTC.
- M88: the workspace's name, icon and description are settings under `workspace` on a `+_setting` node, not a `workspace::` field line anywhere in the workspace file.
- M89: pins are `pinned` under `workspace` on a `+_setting` node, one value per child line, each told by how it is written: a search node, a reference, a URL, a folder or a file. `pinned files`, `pinned nodes` and `pinned searches` are ordinary fields now.
- M77: local time is the workspace's `time zone`, else the tool's.
- M95: `^_settings` lists the settings (M96).

### CSV mapping

- V16: the CSV files' settings are `csv` under `workspace` on a `+_setting` node (Semantics M96), not a `csv::` field line anywhere in the workspace file.

### LLM guide

- GUIDE.md, brief.md: settings on a `+_setting` node (M96); pins under `workspace › pinned`.
- GUIDE.md: a workspace is any set of files; settings, pins and built-in nodes are the Ord web editor's; `^_today` is gone; journal nodes are date nodes, `^date-2026-10-12`, with the `date::` setting. csv.md, diagnostics.md: CSV files have no settings. formulas.md, queries.md, recipes.md: date nodes.
- GUIDE.md: cites the Ord web editor as an informative companion; pinned commands and `editor › shortcut` by command name (E9, E10); gotchas for 0.10: date nodes in place of the journal, `^_today`, settings in path order, CSV options, command names. recipes.md: the `date::` setting and the date files' names. brief.md: a workspace is a set of files.

## 0.9.0-draft (2026-12-08)

### Semantics

- Problems for deprecated forms are gone: `M60.1` (`search` written as a type, or a `query::` line under a search) and `M85.1` (`auto expr`). The forms still mean nothing: `+search` makes no search and a `query::` line under a search isn't read. The IDs are retired.

- M95, new: built-in IDs. `^_index`, `^_workspace`, `^_built-in`, `^_settings`, `^_problems` and `^_unresolved` name built-in nodes the tool makes from the workspace: a mirror of one, `@ ^_index`, shows them, virtual and read-only. `^_today` is today's journal node. A reference to one resolves without a diagnostic; written on a node, one is `M92`.

- M53, M88: `_workspace` is no longer a system type. The workspace's name, icon and description are field lines under a `workspace::` field line in the workspace file, as the journal's are under `journal::`: `workspace::` with `name:: Pontus's notes` under it. Only the first counts. `+_workspace` is now the error `M92`. The warning `M88.1` is retired.
- M41, M53: workspace formulas are `+_formula` nodes, a new system type, in any file: `name` is the `$` name and `formula` its value or formula, as `Double +_formula` with `name:: double` and `formula:: =(function($x){ $x * 2 })` under it. `formulas::` in the workspace file is now an ordinary field. M41.1 and M41.2 are about `name`; new: the warning `M41.3`, a `+_formula` node without a name. M39: a `+_formula` node's `formula` holds a formula.
- M41: `$root` is gone. The workspace is `$$$`, which JSONata reads as the variable `$$`; `$` and `$$` are JSONata's, the formula's node. A `+_formula` node's `formula` runs with `$` as `$$$`.
- M42, M77, M79: `$today()` is gone: `$date()` without an argument is today. New: `$datetime(text?, days?)`, the date and time now, local, to the minute with a space before the time, as `2026-10-22 14:30`, or a value as a datetime, a date at midnight, and `$time(text?)`, the time now, local, or a datetime's time. Both take a precision as their last argument, `"minutes"` or `"seconds"`; alone, it means now: `$time("seconds")`. `$date()` of a datetime now gives its date; `$datetime()` keeps the time. A missing argument, `$date(due)` without `due`, is nothing, not now.
- M42, M77: Ord's `$now()` is gone; `$now()` is JSONata's, in UTC with milliseconds and an offset, as `2026-10-22T12:30:05.123Z`, and takes a picture and a time zone. `$today()` and date names stay local.
- M43, M93: the generators `$uuid()`, `$id()` and `$sid()` work in `=` formulas, as `$random()` does; in a `=` formula, `$seq(n)` is the nth call in one evaluation, padded to n digits. They are no longer an evaluation error there.
- M89: `pinned searches::` is a workspace property, as `pinned files::` and `pinned nodes::` are: its values are queries, as written after `?` in a search.

### LLM guide

- formulas.md, queries.md, recipes.md, GUIDE.md: `$date()` replaces `$today()`; `$datetime()` and `$time()`.
- formulas.md, brief.md: write datetimes with a space, `2026-10-15 14:30`, as `$datetime()` gives them, so they compare correctly.
- formulas.md: `$$$` for the workspace, JSONata's `$now()`, the generators in `=` formulas.
- formulas.md, diagnostics.md, brief.md, GUIDE.md: workspace formulas are `+_formula` nodes (M41).
- GUIDE.md: built-in IDs (M95).
- GUIDE.md, brief.md and diagnostics.md: the workspace's name is under `workspace::`, not on a `+_workspace` node; `+_workspace` is gone from the system types, and `M88.1` from the diagnostics.

- GUIDE.md and diagnostics.md no longer call `=$sum(x)` text: since 0.7, an expression without spaces is a formula without parentheses (L12). diagnostics.md lists what is still text: `=>`, `==`, `= 4`, and an expression with spaces outside parentheses.
- GUIDE.md: the gotchas for the system types and `+search` are marked (0.8), not (Unreleased).

## 0.8.0-draft (2026-12-01)

### CSV mapping

The mapping is reworked so that any model can be written, simple Ord is simple CSV, and CSV from spreadsheets reads as expected. It stays direct, not through JSON, which would read an array of rows as index fields and give cells types CSV doesn't have.

- V9: an empty cell gives no field, where before it gave a field without items. A field without items is written as an empty cell, so it doesn't round-trip.
- V8, V9, V10 retired: a label cell is read with Part 2, as a label line is, and is quoted only where a writer would quote it, so `Send draft +task` has a type. Other cells are read as a field line's value, with value triggers: links, mirror values, URLs and formulas, where before they were text.
- V3, V16, new: without a `_label` column, the label column is the first one whose name doesn't start with `_`. A `csv::` field line in the workspace file sets each file's label column and delimiter; an editor writes its guesses there.
- V1, V25, new: a CSV file is a `.csv` or `.tsv` file, so `.tsv` files are part of a workspace (Semantics M5, M48, M70). A `.tsv` file is CSV with a tab as its delimiter and nothing else changed: cells with a tab, `"` or a line ending are quoted as in CSV, as the macOS clipboard writes tab-separated text. IANA's `text/tab-separated-values` reads the same, but for a cell that starts with `"`.
- V5: the delimiter is `,`, `;` or tab, from the setting, a `.tsv` name or the header, and an edit keeps it. V4: a file that isn't UTF-8 is read as Windows-1252, with the warning `V4.1`. V15: an export for spreadsheets starts with a BOM.
- V6: column names are trimmed, with the warning `V6.1`, and compared as written. V11: a cell after the last column is a field named by its position, and a repeated column name gives a field of its own, with the warning `V11.5`.
- V18, V24, new: a column name with `.` is a path, so `address.city` is `city` under `address::`, and a number in it picks a field line: `lines.1.name`. `\.` is a dot in a key.
- V12, V19, V20, V21, V22, new: a model doesn't have to be flat. Child nodes are rows with a `_parent` cell holding their owner's `_id`, and an owner without one gets `r` and its row number. A label's ID, types, state, end tags and inline fields are written in their columns. Root fields are written in every row, except system fields (`V21.1`), and a root with only fields is one row. Only a field's node items with lines under them are rejected. V14: a one-item list is written `a;`, and a field's node items as items of its cell.
- V23, new: converting CSV to Ord puts a row under the row its `_parent` names, and writes `_state`, `_types`, `_tags` and `_id` back on the line: the built-in states `new`, `in-progress`, `waiting` and `done` as `[ ]`, `[-]`, `[?]` and `[x]`, then `+type`, `#tag` and `^id`. Test_format T4: the `csv-to-ord` option.

### JSON mapping

The mapping is rewritten, so that the hierarchy between a node and its fields is kept and simple Ord is simple JSON. It replaces the 0.7.0 mapping, with no migration, and the Unreleased changes to it listed here before.

- J21, J3, J4, new shapes: a node with children is `{"Label": [...]}`, an object with one member, its label, whose value is its **node array**: its fields as one object first, when it has any, then its child nodes. A node without children is its label as a string; labels are text, so the line `2026` is `"2026"`, except that an unquoted `{}` or `[]` is an empty object or array. `_label` and `_children` are no longer JSON keys. J2, J15: a root with only fields is an object, and any other root its node array.
- J26, J22, J23, J24, new: a node object, `{"x": [...]}`, where fields can also stand (first in a node array, as a field's value or in a field's array), is read by its marker `_ord`, then by what only one reading fits, then by the key (fields when it looks like a key, starting with a lowercase letter or `_`, without spaces) and its strings (a node when one is prose: three or more words, or ending with `.`, `!` or `?`). Writers add `"_ord": "fields"` or `"_ord": "node"` only where that reading would be wrong.
- J20, J11, J15: index fields `0::`, `1::` are also the array of a node with a label. A node array that isn't the shape J21 writes, with records, numbers, booleans, `null` or nested arrays after its first element, is read as index fields, and so is a root array of one object.
- J19: `_json`, as a file's only line, is its JSON value: `_json:: 5` is `5`, in place of `_json:: value` and a line, which after J4 would read as text. `_json:: object` is gone. J19.1 is given for a `_json` field anywhere else.
- J10: prose items of a field's array are written as lines under the field, other items inline, and a field line starts again where C38's order breaks.
- J28, new: a JSON object with a key twice keeps both, with a warning.
- J1a: a key that starts with `_` passes through as written, both ways, so `_id:: acme` is `"_id": "acme"`. J1 and J16 are retired, and so is the warning `J1.2`; J25 warns about an Ord field `_ord` that would read as a marker.
- J9: a JSON number is written as written, also with an exponent, which L22 now reads.

### Spec

- L21, L35: `text` is a value form, the fallback: a value that is none of the other forms, quoted or not, is of the form `text`. Nothing reads differently. A dump still writes no name after a text item (D13).
- C21, C25: `"` is the only quote character. A backtick span hides `::`, `;`, brackets and Part 2 forms as before, but always keeps its backticks, even when it is a whole key, label, value or item: ``g:: `C:\temp` `` is the text `` `C:\temp` ``, where before it was the quoted `C:\temp`. So `"` quotes a whole value and backticks mark a literal part of a text, as code does in Markdown. C26 no longer quotes text for starting and ending with a backtick. The Grammar's `quoted-string` is `"` only, and its `bt-string` is `bt-span`. The design goal on quoting says so.
- C51, C15: a bracket hides `;` as well as `::`, so `links:: [[a; b]]` and `note:: Call [due:: x; y]` have one item, where before the `;` split them. A `[` without a matching `]` still hides nothing. C26 quotes an item with a `;` only outside brackets and formula groups, and quotes one with a `[` that has no matching `]` after it, so items don't pair brackets across a `;`.
- V14: a CSV cell quotes an item with `"`, which CSV doubles, `"""x; y"""`, not with backticks, which would now stay in the text. LLM guide: csv.md, GUIDE.md, brief.md and diagnostics.md say so.
- L3, L5: a name can start with `_` followed by a letter, and one that does is reserved for what the specs build in (Semantics M92). So `+_type`, `#_x` and `^_x` are a type, a tag and an ID, where before they were text. An inline key's later names can't start with `_`. The grammar's `name` and `inline-key` follow.
- L22: a number can have an exponent, `e` or `E`, an optional `+` or `-`, and digits, as in JSON: `1e3` and `2.5E-7` are numbers, where before they were text. The grammar's `number` and the brief follow.
- C42: a tool writes an empty label as `""`, as the JSON mapping does (J11); `::` no longer stands for `null`.
- L33, L34: formatting. Markdown emphasis in any flavor, as `**bold**`, `_italic_`, `~~strike~~` and `==highlight==`, is formatting, not structure: it reads as no field and editors may draw it. Two labels that differ only in formatting are equal where labels are compared.
- L28: an inline search, `? query`, is the only way to write a search. It gives the node the type `search` and the query, and is no longer short for `+search` with `[query:: …]`.
- L20, L21: trailing spaces and tabs, which a field item keeps (C8), don't stop it being one value trigger or value form: `b:: =(a * 2) `, `a:: 2 `, `due:: 2026-10-10 ` and `x:: [[Anna]] ` are a formula, a number, a date and a link, where before they were text.

### Semantics

- M14, M15, M16, M21: hierarchy in CSV is `_parent` cells only. A `_children` cell is the warning `M14.3` and is ignored; `M14.2` is retired. M89: the `csv` field line in the workspace file holds CSV settings.
- M11: `_json`, as a file's only line, is the JSON value the file is (JSON mapping J19), in place of what a node is in JSON. M39: an object in a formula's result is always fields, never a node (J26). M85: several objects in a one-time result are written as index fields, as M39 and its test say, where the text said `::` lines.
- Section 9 is no longer a draft outline: tests in Appendix A cover M60 to M65. M65: a scope is `$query(text, under)` (M76), and a mirror owned in the scope puts its source in; a query has no scope terms of its own. A search node never matches a query. M64: text sorts compare digits as numbers. M72: a search node's `result` lines and its `footer` in the graph dump.
- M94: tests with the `change` option give a workspace and a person's edit, and expect every file after the tools' edits (M19, M37, M51, M84, M85, M93). M70: graph and change tests see 2026-10-15T14:30 as now, or the date of `today:YYYY-MM-DD`. New tests cover the rest of section 8 (M37, M42, M43, M45, M56, M58, M75 to M81, M84, M85, M91, M93), which is no longer a draft. LLM guide: no change.
- Section 8 is ordered by topic: definitions, what tools write, options and tags, formulas, the function library, one-time formulas. M37's example, which stood under M91, is back under M37. The rules with tests in Appendix A are settled.
- M40: a `valid` check runs once per written value, `$value` that value and `$values` all of the node's values for the field; a calculated field's result is checked once. Before, `value` was the whole value. Only where the definition applies (M36).
- M93: the generators `$seq(n)`, `$uuid()`, `$id()` and `$sid()` are defined. `$seq` counts on the type whose definition of the field applies (M36), where before the node's first type; `$sid` uses the node's name. M42 lists them, and M43 and M85 refer to M93.
- M82: `$slug()`, with no argument, is the slug of the formula's node's name.
- M46: a value is checked against the options of the one definition that applies (M36). M84: a change to a definition reaches only the nodes it applies to.
- M72: the graph dump lists calculated and computed fields as `calc` lines. New tests for M24, M36, M39, M40, M41, M44, M46, M47, M55, M57, M74, M82, M83 and M87.
- M36: when several of a node's types define the same key, the last of them in type order wins, whole, with no settings merged; a field definition node applies only where none does. M26, M37, M47 and M87 follow: the last type's custom state, written value, tag field and calculated field, where before the first type's.
- M62: `[key:: value]` with a value form (L21) compares by value as well as by text: `[n:: 1.5]` matches `n:: 1.50`, and `[at:: 2026-10-15T14:30]` matches `at:: 2026-10-15 14:30`.
- M64: the `computed` setting is gone. `view`, `fields`, `sort`, `group` and `footer` are specified: `fields` holds one field line per column, `key::` or a template column `key:: =expr`, and a column's child lines are the implementation's own. The LLM guide no longer shows `header` under a column.
- M62: a query word with `*`, outside quotes, is a pattern a text must match whole, `*` standing for any characters: `jour*` matches what starts with `jour`. A word written `^word` matches a node's ID only, so `^journal*` finds the nodes whose IDs start with `journal`. A quoted word is still literal.
- M92: a leading `_` means built in, everywhere. A name or key that starts with `_` and names no system field or system type, whether a field's key, a type, a tag, an ID, a custom state or a definition's `name` or `key`, is the new error `M92`. M11 no longer leaves other `_` keys free for a workspace.
- M53: the system types are `_type`, `_tag`, `_field` and `_workspace` (and `search`), in place of `ord-type`, `ord-tag`, `ord-field` and `ord-workspace`, with no migration: `+ord-type` is now an ordinary type and defines nothing. Every rule, example and test that wrote them follows.
- M60: a search is written only as `? query`, with its view settings as field lines under it. `+search` with a `query::` line, a multi-line `query::`, and `?` combined with `query::` lines under it are gone, with no migration: `search` written as a type is the new error `M60.1`, and the node is no search; a `query::` line under a search node is `M60.1` too, and isn't read. Elsewhere `query::` is an ordinary field.
- M23: a label's name is without its formatting (L34), so `[[Ship v2]]` names `Ship **v2**`.
- M11: the system field `_file`, the path of the node's file, relative to the workspace folder. Writing it is the new error `M11.2`. Its system field definition is `File +ord-field`.
- M41: a node is true wherever a value is tested for truth (`?:`, `? :`, `and`, `or`, predicates, `$boolean`, `$not`), whatever fields it has; JSONata alone counts an object without keys, such as a node without fields of its own, as false.

- M61: a field term with no value, `[key::]`, is the formula `=($exists(key))`: the nodes that have the field.
- M89: a workspace property's values, the node items under `pinned files::`, `pinned nodes::` and `pinned searches::` in the workspace file, are no query results and no suggestions for a reference or a mirror.
- M91: `$ancestors(node?)` gives a node's ancestors, the nearest first, its file's root last, without mirrors; M42 lists it. As a field's `value`, a one-time formula over it lets a field start with a value from the node's ancestors: `project:: ~($ancestors()["project" in _types][0])`.
- M23: a link in a label is its text in the node's name, `See [[Anna^a1]] now` named `See Anna now`, so a link can name a node whose label has a link: `[[See Anna now]]`. Before, such a node could only be linked by its ID, since its name held `]]`.
- M85: in a field, a one-time formula whose result is empty, nothing, text of only spaces or a list of only such, is written as nothing, leaving the field without that item, as `x:: ~(missing ?: "")` becomes `x::`. Before, it stayed with an error, and `""` was written as `""`. In a label it still stays, with the error.
- M85: a node in a field's one-time result is written as a reference to it, by its name, or `Label^id` when the name alone doesn't name it, given an ID when it has none.
- M56: `initialize` is not a setting. It was added in this version and is replaced by `$ancestors()` in `value`, so `M91.1` is gone too.

### LLM guide

- csv.md, GUIDE.md and diagnostics.md follow the CSV mapping and the `_parent`-only hierarchy.
- brief.md: a JSON section, the shapes of the JSON mapping at a glance, with how to write Ord from JSON.
- GUIDE.md: the JSON advice follows the new mapping: `{"Label": [...]}` for a node, records as a field line each, index fields for root arrays of records and nested arrays, prose items as lines. brief.md: `1e3` is a number.
- The system types are written `+_type`, `+_tag`, `+_field` and `+_workspace`; the brief, the guide and the diagnostics list say a leading `_` is only for what is built in (M92).

## 0.7.0-draft (2026-11-22)

### Spec

- C52: a node line that is only a formula, `=(` or `~(` left open at its end, runs over several lines too, under a field, under a node or at the root, and keeps its child lines after the closing line. A formula after other text in a label still ends with its line.
- M85: a one-time formula's result is written by the writer every field uses (J9 to J11, C16, C26), so lists, one-item lists and text with `;` or line breaks are written as elsewhere; in a label, a list is joined by `; `. An editor writes it once the cursor is neither in it nor next to it, and a character that breaks it keeps the result it showed, with the character after it.
- L5, C16: an inline field's value is a list the same way, `[x:: a;]` and `[x:: ;]`, and stays an inline field rather than a trigger. J3a: writing JSON reads a node line of only inline fields, as J8 writes an object without `_label`, back as that object, so such objects round-trip. D6: `list` comes before `inline` in the dump.
- C16: a value with a `;` and fewer than two items is a **list**, a new `list` flag in the data model: `a;` is a list of one item and `;` an empty list. Writers keep the `;` (`key:: a;`, `key:: ;`), the dump prints `field "k" list` (D6), JSON gives `["a"]` and `[]` for them (J5), and JSON's one-item and empty arrays are written that way (J10), so they round-trip; the known gaps on them are gone. M41: a formula reads a list as an array, whatever its length.
- J10, J11, J8: an array of strings, numbers and booleans is read as the field's items, `key:: a; b`, not node lines; so is one whose plain values come before its objects, and one object with only ordinary members becomes the field's field children. An object without `_label` becomes a node line holding its first plain member as an inline field, `[a:: 1]`, with its other members under it, and `""` only when it has none. An array with `null`, a nested array or an item after an object stays node lines. M39 and M85 write and show a formula's objects the same way, so several objects in one field can be written.
- M85: a one-time formula that ends where the person is typing is written once a space or a line break follows it, its result shown until then; one elsewhere is written once edits pause.
- M39, M85, M11: a formula result that is an object is Ord fields, not JSON. It stands for an anonymous node (C13): each member a field, a list member its items, an object member a nested field. An editor shows its fields under the formula's line, a row each, as calculated fields (`a = 1`), a nested object as `b::` with its rows under it; in one line, as in `_name`, it is `a:: 1, b.c:: 2`. A one-time formula on a field line writes it as field lines under the field; in a label or inline field, with several objects, or when the field already has field lines, it stays with an error. LLM guide: formulas.md says so.
- L32: `~(…)` and `~expr` are one-time formulas, read as L12 reads `=` ones. C15 and C52 count them as formula items, and the Grammar's `formula` starts with `~` too. In the CSV mapping's V8 example, `Meet ~today` is now written quoted, since it holds a formula, and `Meet ~ today` stays as it is. The names after `~` that editors used to write out as typed (`~today` and the like), never part of the language, give way to them: `~$today()`.
- L12: `=expr` without parentheses works wherever `=(…)` does, as long as the expression has no spaces: after `=`, a letter, a digit, `_`, `$`, `!`, `[`, `{`, a quote or `-` and a digit starts one, so `=$sum(x)`, `=_name`, `=2*x` and `="a"&b` are formulas, not text. It ends before a space, tab or `;` outside parentheses and strings, and `.`, `,`, `:`, `?` and `!` at its end are prose, as after a URL. `=>`, `==` and `= 4` stay text. The Grammar's `formula` follows. LLM guide: formulas.md says so.
- C52: a field's value can hold a formula over several lines, read like a block between `=(` and its matching `)`: on a field line, or on a line of only the formula under a field line, a `=(` still open at the end of the line continues on the following lines until its parentheses close. Those lines are content, each without up to the opening line's indent; the rest of the closing line is the rest of the value. A formula that never closes stays on its line, as L12 says, and formulas in labels stay on one line. A writer writes such an item as its lines. C50, L12, the Grammar's reading steps and the principle on lines read on their own say so. LLM guide: formulas.md shows it.
- L5: an inline field's key can be several names separated by single spaces, as in `[due date:: 2026-10-21]`, without quotes; the first may start with `_`, as system fields' keys do (`[_type:: task]`), which L5 now says. Any other key, such as one with two spaces or one that starts with a digit, is still quoted. The grammar has `inline-key`.

### Semantics

- M90: paths aren't checked for portability. A path link, a mirror's path or a `pinned files` value gets no diagnostic for being absolute, starting with `~/`, using `\`, leading outside the workspace or differing in letter case from the file's name; only a mirror's path that names no file where the workspace is read is `M48.1`, as before.
- M61, M62: a word in a query matches a node whose label contains it, as before, or whose ID, types, tags, or fields' keys or values do (system fields other than `_tags` left out), ignoring letter case, so `be086` finds `Event ^BE086` and a node with `ref:: BE086`. Editors list label matches first when the search has no `sort`.
- M48: a mirror of a file. A mirror's reference that ends in `.ord`, `.txt` or `.csv` is a path, resolved as a path link (L14) from the mirror's folder, and its source is that file's root node: `@ notes/plan.ord` shows the whole file. The extension is required. A path to no file of the workspace is the new warning `M48.1`. Editors suggest files after `@`. LLM guide: GUIDE.md and diagnostics.md say so.
- M53: the system types `type-def`, `tag-def` and `field-def` are renamed `ord-type`, `ord-tag` and `ord-field`: `Task +ord-type` with `name:: task`, `Urgent +ord-tag`, `Due +ord-field`. The old names are no longer system types. `search` keeps its name. Every spec and the LLM guide use the new names.
- M53, M88: a new system type, `ord-workspace`. Its node in the workspace file names the workspace (`name`), shown by editors in place of its folder's name; a second one, or one in another file, is the new warning `M88.1`.
- M89: workspace properties. `pinned files::` and `pinned nodes::` field lines anywhere in the workspace file list the files and nodes an editor shows first, as pinned, each value a child line: a path from the workspace folder, or a reference. They are not settings.
- M41: workspace formulas. The fields under a `formulas::` field line in the workspace file, at any depth, are `$` names in every formula (`$double(21)`, `100 * $rate`), evaluated with `$` as `$root` wherever they are written. A key that isn't a `$` name or names a function is the new error `M41.1`; one given twice, `M41.2`. LLM guide: formulas.md and diagnostics.md say so.
- M41: a formula's result can be a function, alone or in an object, and other formulas call it where they read the field: `$node("Lib").double(21)`. It reads the nodes and variables where it is written; editors show it as `ƒ($x)`. M85: a one-time formula whose result holds a function is an evaluation error. LLM guide: formulas.md says so.
- M11, M41, L2, L12, L32: the system field `_formula` is renamed `_result`, with the one-letter alias `R`: `[_result:: =(a + b)]`, and in a formula `R.a` reads a member of a label formula's object result. A label formula's results stay its items, not fields of the node. M11, M23: while a node's own label formulas are evaluated, its name is read as written, so `=(P.C[N = "Status"])` in a label isn't a cycle. LLM guide: GUIDE.md, brief.md and formulas.md follow.
- M22: a plain text value that is a reference (M21), in a field line, an inline field or a cell, is read as inside `[[` and `]]`, so `follows:: Send proof^p1` names the node by ID and label and `follows:: ^p1` by ID alone. Before, the whole value was read as a label and matched nothing (M23.1). M74: `$node("Label^id")` names the node by its ID too.
- M86: what a workspace means comes in three layers. The files are the source of truth, and tools change them only to help the person writing: one-time formulas, a type's fields and template on a node given the type, a change to a type's fields on its nodes, and edits asked for, such as renames. Searches, mirrors and formulas are defined in the files and evaluated over the graph, and their results are never written into a file; they read each other. A search's `footer` and `computed` are computed from its results, and nothing else reads them. M64 says `computed` is never written.
- M87: a field definition whose `value` is a formula, `=expr`, defines a **calculated field**: every node of the types that list it has the field, with the formula's result, and it is never written on the nodes. An editor shows it first under the node line, as `total = 2050`, drawn apart from field lines and not editable. The formula starts on the definition's key line; a formula alone on a child line of a local field definition, and a nested field under a calculated field, are the new error `M87.2`. Its settings apply to its result: `valid`, `options`, `tags` (a tag matches it in queries but never sets it), `icon` and `description`. A node that writes a field its type calculates has the new error `M87.1`, and the written value is ignored. M37: a type no longer writes `=expr` on its nodes; `Invoice`'s `vat` isn't written. M36, M39, M44, M46, M56, M57 and the M40 and M46 positions follow. LLM guide: GUIDE.md, the brief, formulas.md, queries.md and diagnostics.md say so.
- M62: `[key:: value]` matches a computed field's and a calculated field's values too, as the text their results are written as, so `[total:: 2050]` finds a node whose `total` is calculated. Comparisons stay formulas: `=(total > 1000)`. `$query()` (M76) follows the query rules, so it does too. M87: a field line with nothing on or under it, `parts::`, counts as having an anonymous node, so a type's nested calculated fields show under it. LLM guide: queries.md says so.
- M84: renaming a field definition in place renames the field on each node that has it, keeping the node's value. A change to a calculated field's formula changes no file. A `value` that becomes a formula removes the field from the nodes that still have the old value; a formula that becomes a plain value or none is written on the nodes as M37 does.
- M38 is retired: a type no longer computes `_label`. `_label:: =(…)` under `fields::` is the error `M58.1`, as for any system field. M11 and M58 follow.
- M85: a one-time formula is evaluated as a `=` formula there would be, and a tool writes its result in its place once the line is no longer being edited; an error or nothing stays, shown after it. Until then it adds no item. M37: a type's `~expr` value is written on its nodes and then replaced; for `_id`, it gives each node of the type without an ID one. M43: `$seq`, `$uuid`, `$id` and `$sid` are for one-time formulas. `auto expr` is gone, with the warning `M85.1`. M58 follows. LLM guide: GUIDE.md, formulas.md, recipes.md and diagnostics.md use `~`.
- M11, M23: a node's name, `_name`, has each formula in its label replaced by its result, so `Parent =("bad")` is named `Parent bad`, and links match it by that name as well as by the name as written. `_formula` read in a formula gives the results of the label's formulas, one item each. Implementations resolve references again when a result changes a name, at most twice. LLM guide: GUIDE.md and formulas.md say so.
- M11: the system fields `_type` and `_tag` are renamed `_types` and `_tags`, as a node can have several of each; their system field definitions are `Types +field-def` and `Tags +field-def`. `+task` is short for `[_types:: task]` and `#urgent` for `[_tags:: urgent]`, in labels, field lines, CSV columns, formulas and searches. `_type` and `_tag` are ordinary fields now. The formula aliases `Y` and `G` stay. Every spec and the LLM guide use the new names.
- M11, M41: the system field `_name`, the node's label without the tags at its end (its name, M23), read from the label, with the formula alias `N`. Writing it is the new error `M11.1`. Its system field definition is `Name +field-def`. LLM guide: GUIDE.md, formulas.md and diagnostics.md list it.
- M39, M44: a formula is a **formula item** wherever a field's value goes: on a field line among other items, in an inline field, or alone on a child line of a field line, which means the same as writing it on the field line. It stands for its result, one item per list element, so a field can mix formulas and plain values and hold several formulas; the rule that only the first formula counts is gone. Editors show each result after its formula. An evaluation error empties only that item. M36: a formula on a child line of a local field definition is its value. M11: `_formula` is a formula in a label. LLM guide: GUIDE.md and formulas.md say so.
- M37, M84, M36, M41: a type's fields are written on its nodes; a reader no longer gives a node a value from its types. When a node gets a type, each of the type's fields it lacks is written as a field line with the `value` as written: a formula, text, or `key::` for no value or an auto value. M84: a change to a type's fields is a change to its nodes, written into their files: a new field is written on each node, and a changed `value` rewrites the nodes whose value is still the old one. M36: a child field line under a local field definition whose key isn't a setting is a nested field definition, written under its field. M41: a formula in a nested field line is evaluated on the node that owns the outermost field, so `_label`, `_parent` and the others are the node's at any depth. M38: a type's `_label` formula is the one it still evaluates without writing. M39, M51, M57 and the field definition's `value` description follow; M44's positions are the formula. LLM guide: the brief, GUIDE.md's field definitions, formulas.md and diagnostics.md say so.
- M42, M77 to M83: exact definitions of `$today()`, `$now()`, `$date()`, `$days()`, `$format()`, `$slug()`, `$first()` and `$last()`, and of date names (M78). M43: `$days()` with one argument follows the clock, as tools already did. LLM guide: `formulas.md` says so too.
- M42, M74 to M76: the function library has `$nodes(under?)`, every node or the nodes under one at any depth, and `$query(text, under?)`, the nodes an Ord query matches. M74 defines `$node(text)`, which M42 only listed. LLM guide: `formulas.md` lists them.
- M39, M64: a search node's `footer` holds `=expr`, evaluated with the list of the results' nodes as `$`; it is no longer M39.
- M64: a search node's `sort` holds conditions separated by `;`, each `field <asc|desc> <number|num|text|date>`, with `asc` and `text` the defaults.
- M37, M39: what a node writes for a field comes before its types' definitions. A formula on an ordinary node's field line makes a computed field on that node, replacing its types' formula, and a plain value written for the field replaces it too. M39 is now the error for a formula on a setting of a system node, other than a field definition node's `value` and `valid`; a formula on an ordinary node is no longer an error.
- M53, M64: a search node's `columns` setting is `fields`.
- M23: a label's name is the label without the tags at its end; tags in the prose are part of it. A reference matches a node by name, with or without the end tags: `[[Send proof]]` and `[[Send proof #mail]]` name `Send proof #mail #teams`, and `Call #anna about budget #projectX` is named `Call #anna about budget`. Before, a label matched with all its tags or with none, and the tags in the prose were removed too. An editor writes a reference with the name. M22.2 compares names, so `[[Send proof^p1]]` no longer warns. M47 takes a node by its name after its label as written. L19 says references name a node by its name, not with its tags.
- M41: in formulas, system fields have one-letter aliases: `L` `_label`, `P` `_parent`, `C` `_children`, `S` `_state`, `G` `_tag`, `Y` `_type`, `I` `_id`. A node's own field of that name comes first. LLM guide: no change.

### Wording

- Examples and tests in every spec and the LLM guide use the made-up company Acme Corp (ID `acme`) in place of Ruukki AB; the second company in the C13 and L6 examples is Globex, and the project in the LLM guide's tag examples is Apollo, not ACME. No rule changes.

### LLM guide

- New fields are field lines or tags, never inline fields, whatever the value's length: GUIDE.md's "Field lines, not inline fields" replaces "Inline or field line", and the Tasks recipe, the examples, the `Call note::` gotcha and the checklist follow. Inline fields keep their meaning (L5) and stay where they are in existing files. The brief is unchanged.
- The brief says an inline key can be several words, `[due date:: …]`, after L5.
- CI: a change to a normative spec must change `LLM_guide/` or say why not, with a line `LLM guide: no change` in the changelog entry it adds.
- Formulas, diagnostics and the checklist: a formula may sit on a node's field line, replacing its type's (M39); M39 is a formula on a setting. Queries: a search's `columns` is `fields`. Queries also say that system fields keep their `_` keys in terms, filters and `fields::`. A search's `footer` is a formula over the results (M64), no longer M39. `sort` takes several conditions, with a value format.
- Resolving (M22, M23): a label matches by its name, the label without the tags at its end; links are written with the name. M47 likewise.

## 0.6.0-draft (2026-11-03)

### LLM guide

- New: [LLM_guide](LLM_guide/GUIDE.md), an informative guide for language models that read and write Ord, with references for formulas, queries, CSV, diagnostics and recipes. It shares the specs' version, and CI checks its version line. It was the Claude `ord` skill, moved here and updated to 0.6.0-draft, so that a spec change and the guide change land together.
- [Ord in brief](LLM_guide/brief.md) moves here from the ordlang.org repo, which now builds its `/brief.md` from this folder. The guide no longer repeats the brief's syntax and builds on it.

### Spec

- L2, L4, L6 to L14, L19, L28 to L31, D10, D13, D14: system fields start with `_`. Triggers and inline forms are read as `_type`, `_id`, `_state`, `_tag`, `_link`, `_formula`, `_url` and `_mirror`, and a label is the system field `_label`: `^t9x1` is short for `[_id:: t9x1]`. A field line or inline field with these keys means what the trigger does, and `type::`, `state::`, `id::` and the like are ordinary fields. Core is unchanged.
- L28: an inline search is written `? query`, with one `?`, and is short for `+search` and the inline field `[query:: …]`. `?? query` and `\?` are text.
- L30, L31: mirrors. A line `@ Label^id`, after any list marker, is a mirror: short for `[_mirror:: Label^id]`, a reference as written inside `[[` and `]]`, with nothing in it read as a form and an empty label. A field item `@Label` is a mirror value, a reference as a link is, dumped as `"@Label" _mirror` (D13). `\@` is text. A writer writes `@ Label` on a line and `@Label` in a value.
- Sigils are gone. L15 and its section are removed, so sections 16 to 21 are now 15 to 20; L2, L4, L6, L19, D11 and D14 no longer mention sigils, and the grammar has no `sigil-ref`. `@anna` and `%apollo` are text. Refer to a node with a link, `[[Anna]]`, or a field whose options name its type. This frees `@` for mirrors, a line `@Label^id` that shows another node in its place, still a draft.
- W2, W3: recommendations for editors: cycling a state goes `[ ]`, `[-]`, `[?]`, `[x]`, and a label is shown by its state's base: in progress in a light blue, waiting in a light pink-orange, done in gray, new as other text.
- L16: `#` and a space is a list marker too, as `-`, `*` and `+` are, so `# Heading` has the label `Heading`. Editors may draw it as a heading.
- L29: `[#Ord notes]` is short for the inline field `[_tag:: Ord notes]`, for a tag that is more than a name. `[#1]` stays text, and `[#x](target)` is a Markdown link.
- F5: what the workspace file holds is a convention, not a requirement; it no longer names the workspace on its first line.
- L4, L8, L10: repeated text removed. How IDs match is only in Semantics M20, how a mirror is written only in L30, and quoted values in inline fields only in L5.

### Semantics

- Appendix A: the example for M10 and M26 gives their positions as `_state::` puts them, `work.ord:7:11` and `work.ord:10:11`; they were the columns of `state::`.

- M11, M53, M55, M58: the reserved fields are now **system fields**: `_label`, `_type`, `_id`, `_state`, `_tag`, `_link`, `_mirror`, `_formula`, `_url`, `_parent` and `_children`. Each is defined by a built-in system field definition, a `+field-def` node, and can't be defined again (`M55.2`). A type lists them like other field definition nodes, and may only compute `_label` and give `_id` an auto rule. Other `_` keys are free for a workspace's own fields. `_parent` and `_children` are a node's owner and the nodes it owns, and M14's CSV cells and M41's node members use the same keys.
- M12, M17, M53, M59: system types. `type-def`, `tag-def`, `field-def` and `search` are built into every workspace, shown in white, and can't be defined in a file (`M17.2`). A type definition is a `+type-def` node with a `name` field, `Task +type-def` with `name:: task` under it, and a tag definition a `+tag-def` node with the tags as its `name` values, in any file. `defines` is gone, and the workspace file has no syntax of its own: a line `+name` or `#urgent [color:: red]` is an ordinary node there. A system type's settings are local field definitions with a description each, and mean nothing on other nodes. A type definition without a `name` is the warning `M17.3`; a tag definition's names must be tags (`M17.1`), and a tag defined twice is the error `M17.2`. The built-in `Person` type is gone.
- M24, M36, M39, M46, M47, M55 to M58: field definition nodes. A `+field-def` node with a `key` defines a field for the whole workspace: its `options`, `valid` and `tags` apply on every node, and its `value` on the nodes of the types that list it. A type lists one by its key, with no value or child lines (the error `M58.1` otherwise), or by writing it under `fields::`. Keys match their definitions ignoring letter case; the Core still keeps keys as written. A local field definition and a field definition node are one thing written two ways, with the same settings; only their scope differs.
- M53, M60, M64: `search` is a system type. A search node is a `+search` node, or an inline search `? query`, its query is its `query` setting, and `view`, `columns`, `sort`, `group`, `footer` and `computed` are its local settings. The `search` field is gone.
- M51: a type definition's `nodes` setting is a content template: its node children are copied under a node when an editor or tool gives it the type, new or existing, without their IDs. A reader never adds them.
- M52: `icon` (an emoji) and `description` (text) settings on types, tags, fields and searches are informative: editors may show them, and the spec gives them no meaning.
- M66: a type definition's `checkbox:: true` gives the type's nodes a checkbox: an editor that gives a node line the type adds `[ ]` when the node has no state.
- M19, M59, M66: M19 is split: tag definitions are M59, and `checkbox` M66. Section 5a holds the system types and fields.
- M62: `#tag` also matches a node whose field with `tags:: true` has the value the tag would give it: with `tags:: true` on `project`, `#LU` matches `[project:: LU]`.
- M10, M11, M21, M48 to M50: mirrors. `_mirror` is a single-valued system field whose value is a reference. A node with one is a mirror of the node it names, its source, which keeps its one owner. A mirror stands for its source: as a field's node item it is a reference from the field's node, and as a child it is its source in `_children` and formulas, once per owner. A mirror under its own source is the warning `M50.1`, and lines under a mirror the warning `M50.2`.
- M61, M65: a query matches a node in its own place, never a mirror. The term `@` and a reference matches the node it names; in a scoped query, when it or one of its mirrors is in the scope.
- M9, M19, M21, M23, M24, M47, M61, M62: sigils are gone. A type definition has no `sigil` setting, so the errors `M19.1` and `M19.2` are gone too; a sigil is no longer a reference, a query term or a way to match a one-word label; and a field named after a type is a reference field only when its options name the type (`options:: +person`).
- Section 8, Expansions, is removed, with its mention in M3; expansions left the spec in 0.4.0-draft. Sections 9 to 11 are now 8 to 10.
- M3: fold state is view state, implementation-defined and never written into the files.
- M24, M36, M46: `options:: +name` replaces `target`. An `options` item `+name` names a type, and a field whose options name types is a reference field to their nodes: `target:: person` is now `options:: +person`. Its other options stay text, and a value that is none of them is a reference instead of the warning `M46`. The `target` setting is gone.
- M36, M47: `tags:: true` replaces `claims`. A field with `tags:: true` takes its options as tags, and on a reference field the nodes of its types too: with `options:: bug; feature`, `Crash +issue #bug` has `issue type:: bug`. The `claims` setting is gone, with its list of tags and its words `options` and `target`; a tag the field should take is one of its options.
- M47: tags match only what is written, never a slug. A field with `tags:: true` and types among its options takes a node by its label as written, then by its label without its tags, then by its ID: `#ord-notes` refers to `Ord-notes +project` or to a node with the ID `ord-notes`, `#ord` to `Ord #new +project`, and `[#Ord Notes]` to `Ord Notes +project`, which `#ord-notes` no longer names. Each option is taken as written: `#tech-debt` takes `tech-debt`, and `Tech Debt` needs `[#Tech Debt]`.

### JSON mapping

- J1, J16: `_label` and `_children` replace `$ord:label` and `$ord:children`, so JSON uses the system fields' namespace. Other keys, also ones that start with `_`, are ordinary fields, and the warning `J1.1` for unknown `$ord:` keys is gone.

### CSV mapping

- V1, V3, V8, V11, V13: the label column is `_label`, and hierarchy is written with `_parent` and `_children` columns.

## 0.5.0-draft (2026-10-27)

### Type replaces kind, `+` marks a type and `#` a tag

Two renames in one version, with one migration (`ord migrate` in Ordlang rewrites a workspace). There is no transition period: the old forms stop working at once.

- The concept **kind** is now **type**, the word Anytype and Capacities use. The reserved field `kind::` is `type::` (M11), so a workspace's own `type::` fields need another name; the migration renames them. In JSON and CSV the `kind` field and column are `type`, in the graph dump (M72) the `kind` lines are `type`, and in formulas (M41) a node's member `kind` is `type`. "Field types" are now "value types" (M3). Rule IDs stay as they are.
- L7, L13: the `type` trigger is `+` and a name, `+task`; the `tag` trigger is `#` and a name, `#urgent`, as hashtags are everywhere else. `+` reads as "is a": `call #anna to decide on budget #projectX +task`.
- L13: a tag is `#` and a name, with `/` between names for a nested tag (`#project/apollo`). It ends after its last name, so trailing punctuation is text: `#projectX.` is the tag `projectX`. Before, a tag took every character up to the next space. `#` and a space, a digit or another `#` is not a tag, nor is `C#`.
- L4, L19, D14: a tag stays in the label where it is written, like a link, and is an `embedded` field in the dump. So `Call #anna about it +task` has the label `Call #anna about it`, and references, slugs and CSV labels keep the `#`. A `+type` is still taken out of the label, and the writer moves it after the inline fields, before the ID. An inline `[tag:: x]` is no longer written as a trigger, since that would change the label.
- L18: the escapes are `\+` for a type and `\#` for a tag.
- M38: a computed label keeps the tags written on the line, after the computed text.
- M23: a label matches a node by its label or by its label without tags, so `[[Buy milk]]` still finds `Buy milk #urgent`; a sigil matches labels that are one word without their tags.
- M62: `#project` in a query matches nested tags too, such as `#project/apollo`.
- M17, M19: in the workspace file, a line that is only `+name` defines a type, and `#urgent [color:: red]` sets a tag's color. M47: `claims:: #bug #feature`. M61 to M63: queries are `+task`, `#urgent`, `!#done`, and archived nodes match only queries that name `#archived`.

### Spec

- C3, S3: a no-break space (U+00A0) is read as a space everywhere: in the indent, around `::` and `;`, and between forms, so `#tag +type ^id` reads as forms whatever spaces a phone keyboard typed between them. A writer writes a space for it. Other whitespace characters stay content.
- Grammar: the parsing strategy replaces no-break spaces with spaces when it splits lines.

### Semantics

- M36, M46: a field definition's `options` setting lists the values the field is meant to hold. A value that is none of them, ignoring letter case, is the warning `M46` and stays. Options are about intended use, not value type.
- M40: a value that fails its `valid` check is now an error, not a warning.
- M36, M47: a field definition's `claims` setting takes tags for the field: on a node of the type, `#bug` is the field's value `bug`, not a tag. A light way to write a value, beside sigils. `claims:: options` claims the field's options, and `claims:: target` its target types' nodes, by slug or ID.
- M19: a type's `color` can name a field, as in `color:: project`: a node's type then shows in the color of its value there, so the strongest visual cue is about the content.

## 0.4.0-draft (2026-10-23)

The specs move to their own repository, `ordlang/ord`, as Markdown files, with one shared version.

- Appendices A and B of the Spec (the AST dump and the test format) are the companion spec [Test format](Test_format.md), with their sections and the rule IDs `D` and `T` unchanged.
- Appendix E of the Spec (files) is Part 3, section 21. The rule IDs `F` are unchanged.
- Appendices C and D of the Spec (grammar and parsing strategy) are the informative [Grammar](Grammar.md).
- The changelogs of all the specs are this file.
- S2: a removed rule is deleted, and its ID is listed above as retired. S10: the specs share one version, which can have a pre-release suffix.
- Semantics: its open questions are no longer part of the spec.

### Spec

- C5: the separator is the first `::` outside spans and brackets, whatever follows it. `due::2026-10-10` is a field line; a line no longer turns into a node when the space after `::` is missing.
- C51: brackets, `[` to its matching `]`, hide `::`. C26: a key with `[` and a label with a `::` outside spans and brackets are quoted.
- L5: an inline field is written `[key:: value]`, in a bracket. The value runs to the `]`, so it can hold spaces, and a datetime can be written with a space. `key::value` on a node line is a field line now.
- F1, F3: `.txt` is the usual extension. In a workspace, files without an extension are read as Ord too; `.ord` stays the way to mark a file as Ord outside one.
- L28: a label starting with `??` and a space or tab, after any list marker, is an inline search, short for `search::` with the rest of the label. L4: such a line is written as it is.
- C42: a node with an empty label is written `""`. `::` is written only for a label that is empty and not quoted, which tools no longer create except for the JSON mapping's `null`.
- F5: the workspace file is named `Ord.workspace`, in any letter case, and there is no hidden variant. The `F5` warning for a folder with both names is gone.
- L11, D11: custom markers belong to custom states, which replace statuses in [Semantics](Semantics.md) 0.3.0. Wording only.
- L15, D11: no sigil is bound by default. `@` is no longer bound to `person` when no kind binds it; a kind binds it with `sigil:: @`.

### Semantics

- M17, M19, M61, M62: inline fields and field terms in queries are written `[key:: value]`, after [Ord specification](Ord_Specification.md) L5.
- M19: a kind's `color` setting, and tag settings in the workspace file: a line that is only `+tag`, e.g. `+urgent [color:: red]`.
- M60: a search node can be written `?? query` ([Ord specification](Ord_Specification.md) L28). Several `search` fields on one node are combined with and, and a search without a label is named by its query.
- M5, M17: the workspace file is `Ord.workspace` and is part of the workspace; in it, a line that is only `#name` defines the kind `name`.
- M43: the random ID generator for auto expressions is `$id()`, as `~id` is (Expansions), not `$rid()`.
- M19: no sigil is bound by default; `@` is no longer bound to `person` without a definition.
- Built-in kinds: the `person` ID rule is `auto $slug(label)`, with the `$` every JSONata function call needs (M41). Wording only.
- Built-in kinds: no `sigil` on `person`, and no date kinds. Journal nodes are ordinary nodes found by their ID, `journal-` and the date.

### JSON mapping

- J3, J8, J14: an object without `$ord:label` and a nested array become a node `""` instead of `::`, and an empty label is left out of `$ord:label`. `::` stays for `null` (J4, J11) and an empty nested array, following Spec C42.

### CSV mapping

- V8: an empty label from a cell, or a row without a `label` column, is quoted, so it is written `""`, not `::` (Spec C42).

## Spec, before 0.4.0-draft

### 0.3.0 (2026-10-16)

Simpler Core: fewer quote characters, fewer rules, one block syntax.

- C21, C22, C25: `"` and `` ` `` are the quote characters; `'` is ordinary text. Backticks open spans anywhere; `"` opens a span only where a key, label, value or item starts. The letter and digit rule for spans is gone.
- C29, C31, C32: blocks are backtick fences only, closed by a fence at least as long as the opening one. `"""` and `'''` lines are ordinary text.
- C5: the 60-character limit on keys is gone.
- C16, C17, C18, C28, C38 to C40, C42, C43: empty items, the list marker and list nodes are removed. Empty parts of a value add no item, and a line `;` is a node labelled `;`.
- C20: `\;` is removed; a backslash outside `"` strings is ordinary text.
- C15: in a formula item's groups, `"` and `'` strings are skipped, as in JSONata.
- C26: quoting follows the new spans; keys over 60 characters, items ending in `\` and the label `;` are no longer quoted.
- L2, L9, L18, L24, T4: expansions (`~today`) are removed from the spec; they are an editor feature. Tests no longer run at a fixed time.
- D3, D4, D6, D10, A5: the dump has no `listnode`, `empty` or `list`.
- T1: tests are backtick blocks; a test holding a block uses a longer fence.
- F5: a workspace file is `workspace.ord` or `.workspace.ord`.
- Appendix C is informative.
- From Unreleased: C15, C20, C26: in a formula item, one that starts with `=`, a `;` inside parentheses doesn't separate items, and the writer doesn't quote such an item for it, nor for spans that close within it.

### 0.2.0 (2026-10-15)

- C45: `fmt` keeps a file's line endings and BOM, and every line gets the file's line ending.
- L6, L11: the `state` trigger reads as a state name, so `[ ]` is `state::new` and `[x]` is `state::done`.
- L6: a link reads as itself, brackets included, as in `link::[[anna-47xu]]`.
- L9: dynamic references are now called expansions. In a label, `~now` and generators such as `~uuid` expand to their value.
- L10: in a reference field, a quoted value is a reference only in a field line. In an inline field it stays text, as L5 says.
- D10, D12 to D14: fields read from a label are marked `inline` or `embedded`, items of embedded fields have no name, and a `state` item's range is its marker.
- F5: hidden workspace files come after all others.
- S9, T3 to T5, T7: tests for the companion specs, with the `from-json`, `to-json`, `from-csv` and `to-csv` options.
- T3: `⟨U+XXXX⟩` stands for any character in tests.
- T4: `fmt` with `labels` tests L4. Tests run at a fixed time, and `today:` sets another date.
- Tests for every rule in Parts 1 and 2 that a test can show. C48 and C49 can't be shown with these test options.

### 0.1.0 (2026-10-15)

First numbered version. The spec was rebuilt from scratch and has:

- Core: the data model, reading order, blocks, quoting and spans, lines, tree, fields and items, writing in canonical form, and diagnostics (C1 to C50).
- Label syntax: inline fields, triggers, sigils, and value forms for numbers, booleans, dates, datetimes, weeks and months (L1 to L27).
- The AST dump and the test format, with tests for both parts (D1 to D13, T1 to T7).
- A grammar, a parsing strategy, and rules for files and workspaces (F1 to F5).
- Conventions, versioning and conformance (S1 to S10).

The JSON mapping moved to its own companion spec.

## Semantics, before 0.4.0-draft

### 0.3.0 (2026-10-16)

- M11, M19, M26 to M31: statuses are custom states. A kind's `state` setting defines them, each with an optional marker and an optional base, a built-in state. `status` is no longer reserved, and `M30.1` to `M30.4` are removed: a node has one state, so a marker and a field can't disagree, except as the error `M10`.
- M26: the warning covers custom states, not just the four built-in ones.
- M62: a state trigger in a query matches the base too.
- M72: the graph dump shows `base` instead of `status`.

### 0.2.0 (2026-10-16)

- M6, M7, M9, M20, M32 to M35: follow Spec 0.3.0: no list nodes or empty items, and expansions are a typing aid, not a part of the language, so expansion names are no longer reserved IDs (M20.2 removed).
- Built-in kinds, from Workspace structure, as an informative part of section 5.

- M23: letter case compares by Unicode default lowercase, without normalization.
- M24: without `target`, plain values are text, never references.
- M41: JSONata 2.x is the formula language.
- M14.2: a disagreement between `parent` and `children`, not a one-sided column.
- M20: duplicate IDs resolve to the first; M20.3 for an ID that isn't a name.
- M21, M24: plain values of `link`, and of a field named after a sigil's kind, are references.
- M29: a marker no status has gives no state.
- M71: nodes in another file show their path; node items show their field.
- A third test: ownership through CSV, loops, IDs and quoted labels.

### 0.1.0 (2026-10-15)

First draft. Graph, fields, ownership, kinds, IDs, references, states and statuses, expansions and diagnostics as rules; field definitions, formulas and queries as an outline; the graph dump and two tests.

## JSON mapping, before 0.4.0-draft

### 0.3.0 (2026-10-16)

- J2, J5, J6, J10, J13 to J15: the Spec has no list nodes, empty items or list marker any more. Arrays become node children; nested and root arrays become `::` nodes and root lines, and come back as objects. Empty and one-item arrays come back as `null` and the item.

### 0.2.0 (2026-10-15)

- J1 and the rules that use it: `$ord:value` is renamed `$ord:label`, since a node has a label.

### 0.1.0 (2026-10-15)

First numbered version. The mapping moved out of the Spec into this companion spec, in the layout the companion specs share, with tests in place of the tables.

## CSV mapping, before 0.4.0-draft

### 0.3.0 (2026-10-16)

- V8, V9, V14: follow Spec 0.3.0: `~today` and `;` labels are plain, `\;` is gone, and cells have no list marker, so `a; b;` is two items.

### 0.2.0 (2026-10-15)

- V8: label cells are quoted only where they have to be.

### 0.1.0 (2026-10-15)

First numbered version, in the layout the companion specs share.
