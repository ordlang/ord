# Ord web editor

Version 0.10.0-draft, 2026-12-17. An informative companion to the [Ord specification](Ord_Specification.md) and [Semantics](Semantics.md), of the same version.

The Ord web editor is Ord's reference editor. This document says how it is built, in two parts:

- **Workspace features** (section 1): settings, the workspace's name, pins, date nodes and built-in nodes. They aren't part of the language: a file means the same without them, and a tool that reads Ord need not know them. They work in any workspace, however it is defined ([Ord specification](Ord_Specification.md) F6).
- **Editor behaviour** (sections 2 to 6): how the editor shows things, what it suggests, when it writes what the specs say tools write, and how its commands are named in files. None of it changes what a file means or what is written (Semantics M2, M3).

Other editors may follow it, so that a person moving between them finds the same workspace; one that does otherwise still conforms to the specs. Rule IDs that start with `C`, `L` or `F` refer to the Spec, and `M` IDs not in this document to Semantics. The rules that moved here keep their IDs: M88, M89, M95 and M96 from Semantics, and W2 and W3 from the Spec. This document's own rules start with `E`. Its warnings (section 6) are the editor's own, as Semantics M3 allows.

## 1. Workspace features

- **M96.** **Settings.** A node with the system type `_setting` (Semantics M53) holds **settings** as field lines: `workspace`, the workspace's own, and `editor`, the editor's, with each setting a field line under them and groups of settings as field lines with theirs under them, as in `Settings +_setting` with `workspace::` and `time zone:: Europe/Stockholm` under it. Such a node may be in any file of the workspace. Every `workspace` and every `editor` on such a node counts, and they are merged, at every depth: a setting, or a group of settings, may be written under any of them, as `time zone` under one `workspace` and `pinned` under another. A setting written more than once takes the first value, in the order of the files' paths (Semantics M5), each in file order; the others are ignored, without a diagnostic. The values written as child lines, as pins, are put together. Written on any other node, or at the top level of a file, `workspace` and `editor` are ordinary fields. Keys match ignoring letter case. A `_setting` node and its field lines are data, as any node's: a pin is a node item (M89). The workspace's settings are `name`, `icon` and `description` (M88); `pinned` (M89); `date`, with `file` (`year`, `month` or `week`), `folder` and `fields` under it, how date nodes are made (E1); `upload`, the folder files added to a node are stored in (E12); and `time zone`, the time zone the editor evaluates formulas in (Semantics M77) and today is in: a name from the IANA time zone database, as `Europe/Stockholm`, or an offset from UTC, as `+01:00`, `-0530`, `UTC+2`, `UTC` or `Z`. A time zone that is neither is the warning `M96.1`, and the computer's own is used. What `editor` holds is the editor's own, such as its shortcuts (E10).
- **M88.** **The workspace's name.** The workspace's settings (M96) include its **name**, `name`, which the editor shows for the workspace in place of its folder's name; `icon`, an emoji; and `description`, text about it. `icon` and `description` are informative, as in Semantics M52. As in `workspace::` with `name:: Pontus's notes` and `icon:: 📒` under it, on a `+_setting` node. A workspace without a name has none, and the editor shows its folder's. `_workspace` is no system type (before 0.9.0-draft it was, and a node with it named the workspace), so `+_workspace` is the error `M92` (Semantics).
- **M89.** **Pins.** `pinned`, a workspace setting (M96), lists the workspace's **pins**, which the editor shows first, as pinned. Its values are written as child lines under it, one value each (C13), and each is told by how it is written: a search node, `? query` (M60); a reference alone, as `[[^apollo]]` or `[[Project Apollo]]` (M21); a URL; a folder, a path ending in `/`; a command, as a field line `command::` with the command's name (E9), as `command:: today`, which a tap on the pin runs; or else a file, a path. Paths are the files' paths in the workspace (F6), with `./` before them or not. One that starts with `/` starts at the workspace's root, as in a mirror (Semantics M48), so `/work/plan.ord`, `./work/plan.ord` and `work/plan.ord` are the same pin, and `/work/` is a folder of the workspace, never one elsewhere on the computer. One given twice counts once. A mirror is the warning `M89.1`, a reference with more text `M89.2`, and a path that names nothing, or a folder written without its `/`, `M89.3`. A pin's node item is no query result (M60) and no suggestion for a reference or a mirror, and its label names no node (M23): it only says what is pinned. Written anywhere else, `pinned` is an ordinary field. The older `pinned files`, `pinned nodes` and `pinned searches` are ordinary fields from 0.10.0-draft.
- **E1.** **Date nodes.** Date nodes, where the editor puts things for a date, are ordinary nodes found by their ID: `date-` and the date, such as `Monday 12, 2026 ^date-2026-10-12`, `^date-2026-W42` for a week and `October, 2026 ^date-2026-10` for a month. They have no type. The editor creates them when something goes to a date, where the `date` setting (M96) says.
- **M95.** **Built-in nodes.** The editor makes **built-in nodes** from the workspace as it is now, each named by an ID that starts with `_` (Semantics M92):
  - `_index`: every file of the workspace, with its node count
  - `_workspace`: the workspace itself, its `workspace` settings (M88, M96), types, tags and fields with how many nodes use them and where each is defined, workspace formulas (M41), pins (M89), the date nodes' settings, and totals
  - `_built-in`: what Semantics builds in: the system types (M53) and fields (M11) with their aliases (M41), the built-in states (M26), and Ord's functions; and the built-in nodes
  - `_settings`: the settings (M96), each with its value and where it comes from
  - `_shortcuts`: the editor's keyboard shortcuts in effect, each key with its command's name (E9) and what it does, those `shortcut` sets (E10) first
  - `_problems`: every error and warning, by file
  - `_unresolved`: the references, mirrors and paths that name nothing (M22.1, M23.1, M23.2, M48.1)
  - `_version`: the versions of the Ord specification the editor implements, of the editor, and of any server it uses

  In the editor, a reference to one, as `[[^_index]]` or `@ ^_index`, resolves without a diagnostic. A built-in node is in no file: a mirror of it shows the lines the editor makes for it, which are virtual (M86) and read-only, never written into a file, no query result (M60) and no suggestion for a reference.

## 2. Showing

- **E2.** **Colors, icons and descriptions** (M19, M52, M53, M59). The editor shows a type in its `color`, as a pill, and a tag in its tag definition's. With `color` naming a field, as `color:: project`, a node's type shows in the `color` of the node its value there refers to, else in a color the editor picks by that node's label, or, for a value that refers to no node, by its text; a node without the value shows the type as it would without the setting. The system types are `white`, so they show apart from a workspace's own types. An `icon` is shown with its type, tag, field or search, and a `description` where the type, tag, field or search is chosen.
- **W3.** An editor shows a node's label by its state's base: a new node's label as other text, an in-progress node's in a light blue, a waiting node's in a light pink-orange of the same lightness and saturation, and a done node's in gray. Types, tags and other marks keep their own colors.
- **E3.** **Mirrors** (M48, M50). A mirror of a file shows the file's name in the mirror's place. A mirror under its own source shows the source's line but doesn't unfold. For lines under a mirror, the editor may offer to move them into the source.
- **E4.** **Results** (M39, M41, M87, M97, L36). The editor shows each formula item's result after the formula, where it is written, as its text (M39). A result with objects it shows under the formula's line instead, as it shows calculated fields: a row for each field, `key = items`, a field whose value is an object as `key::` with its fields on the rows under it, one level in, and first a row `= items` for the items that aren't objects, so `=({"a": 1, "b": {"c": 2}})` shows `a = 1`, then `b::` with `c = 2` under it. Each object of several shows on a row of its own, its first plain field, with its other fields on the rows under it. An evaluation error shows after the formula, or in a calculated field's place.
  - A calculated field (M87) shows first under the node line, before what is written under the node, as its key, ` = ` and its result's text: `by a boat +expense`, with `line_a:: 2000` and `line_b:: 50` under it, shows `total = 2050` above them. It is drawn apart from field lines, and can't be edited there. A nested calculated field shows first under its field's line.
  - A workspace formula's result shows after its `formula`, a function as `ƒ($x)` (M41).
  - A template's result (L36), and a type template's target (M97), show in its place.
  - A one-time formula (M85) shows its result, as a `=` formula does, until it is written.
- **E12.** **Images and files** (L14, M48). The editor draws an image of the workspace under a node line that is only a link to it, a path or a Markdown link; a list marker, a checkbox or an ID may be on the line too. The image is virtual, as a result is (E4): the file holds the link and nothing more. An image elsewhere, a PDF, and a link among other text or in a field are shown as links. A file added to a node is stored in the folder the workspace's `upload` setting (M96) names, and linked on a line of its own, last among the node's children. A folder that starts with `/` is from the workspace's root, and the link is the path from the root: `upload:: /pictures` gives `/pictures/login-page.png`. One that starts with `./` is from the folder of the file the link is written in, and so is the link: `upload:: ./` stores the file beside the note and links it as `./login-page.png`, and `upload:: ./img` as `./img/login-page.png`. A `/` at the end makes no difference, and a folder with neither start is from the root. Without the setting, or with one that has a `..` in it, the folder is `/files/`, so the link is `/files/login-page.png`. A link with a space in it is written in angle brackets. Changing the setting moves no files. Its name keeps letters, digits, `-`, `_` and `.`; anything else becomes `-`. A name that says nothing, as `image.png`, gets the date first, as `2026-12-22-image.png`, and one already taken gets a number. A file already in the folder, by its content, is linked, not stored again.
- **E13.** **Checkboxes in fields** (L37). A field's value that is only a checkbox is drawn as a node's checkbox is, in the color its marker gives a node; a custom marker's is a new one's. A tap or click on it changes its marker in the file, in the order a node's checkbox goes, and leaves the node's state as it is. `[` typed where a field line has no value yet writes `[ ]`; typed again right away, it writes `[[`, the start of a link.

## 3. Suggesting

- **E5.** **Suggestions** (M24, M46, M48). When a value is typed, the editor offers the field's `options` first. When `@` is typed, it suggests nodes and the workspace's other files, by their paths. For a field whose plain values name nodes, it may suggest adding `reference:: true` or `options:: +name` to its definition.

## 4. When the editor writes

Semantics says what tools write into files. These are the moments the editor writes it.

- **E6.** **Type definitions** (M84). The editor writes the edits a change to a type's field definitions makes once the change is done, not while it is being typed, as one edit of all the files, so one undo takes them back.
- **E7.** **One-time formulas and templates** (M85, M97). An editor that knows its cursor writes a one-time formula's result once the cursor is neither in the formula nor right before or after it, as after a space, a line break or a tap elsewhere. When a character typed right after it turns it into another formula that fails, or into text, as `~$date()x`, the result it showed takes its place and the character stays after it. A tool without a cursor writes a formula that ends where the person is typing once a space or a line break follows it, and one elsewhere once edits pause. A type template's target (M97) is fitted or restored when edits settle and the cursor isn't on the target's line, and on save.

## 5. Commands

The editor's commands, what each does and where it is found, are listed in its command list (`COMMANDS.md`, with the editor's source). These rules are about what files hold of them.

- **E9.** **Command names.** Each command that can be run from the command palette or a key has a **name**: lowercase words joined by `-`, as `today`, `cycle-state` or `move-to-node`. Settings and pins name a command by it (E10, M89), never by the label the palette shows, which can change or be translated. Once released, a name always names the same command; a removed command's name isn't given to another. A command made for each thing it names, as Add tag's *add #urgent*, is named once, as `add-tag`, and asks for the thing.
- **E10.** **Shortcuts.** `shortcut`, an `editor` setting (M96), holds keyboard shortcuts: a field line under it for each command, its key the command's name (E9) and its value the keys, joined by `+`, as `shortcut::` with `today:: alt+t` and `cycle-state:: mod+enter` under it. A shortcut takes its keys from whatever had them. `shortcut` may be under several `editor` field lines; its field lines are merged as settings are (M96).
- **W2.** An editor that cycles a node's state with one command or tap (`cycle-state`) goes `[ ]`, `[-]`, `[?]`, `[x]` and back to `[ ]` (or to no state), by the state's base (M27): new, in progress, waiting, done.

## 6. Files

- **E8.** **The language of a file** (F1, F3). An editor switches a file to Ord only when it would otherwise open it as plain text, so a `Makefile` keeps its own language.

## 7. Warnings

Codes, severities and positions work as in the Spec (C35 to C37).

| Code | Severity | Given when | Position |
|---|---|---|---|
| `M89.1` | warning | A pin is a mirror | the pin's line |
| `M89.2` | warning | A pin is a reference with more text | the pin's line |
| `M89.3` | warning | A pin's path, starting with `/` or not, names no file or folder of the workspace, or names a folder without its `/` | the pin's line |
| `M96.1` | warning | A `time zone` setting is neither an IANA name nor an offset from UTC | the value |
