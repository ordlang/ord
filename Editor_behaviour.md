# Ord editor behaviour

Version 0.9.0-draft, 2026-12-08. An informative companion to the [Ord specification](Ord_Specification.md) and [Semantics](Semantics.md), of the same version. Rule IDs that start with `C`, `L`, `W` or `F` refer to the Spec, `M` to Semantics and `V` to the [CSV mapping](CSV_mapping.md). This document's rules start with `E`; W2 and W3 come from the Spec and keep their IDs.

The specs say what files mean and what tools write into them. This document says what editors are recommended to do around that: how they show things, what they suggest, and when they write. None of it changes what a file means or what is written, and an editor that does otherwise still conforms (Semantics M2, M3). Its aim is that editors behave alike, so that a person moving between them finds the same workspace.

## 1. Showing

- **E1.** **Colors, icons and descriptions** (M19, M52, M53, M59). An editor shows a type in its `color`, such as a pill, and a tag in its tag definition's. With `color` naming a field, as `color:: project`, a node's type shows in the `color` of the node its value there refers to, else in a color the editor picks by that node's label, or, for a value that refers to no node, by its text; a node without the value shows the type as it would without the setting. The system types are `white`, so they show apart from a workspace's own types. An `icon` is shown with its type, tag, field or search, and a `description` where the type, tag, field or search is chosen.
- **W2.** An editor that cycles a node's state with one command or tap goes `[ ]`, `[-]`, `[?]`, `[x]` and back to `[ ]` (or to no state), by the state's base (M27): new, in progress, waiting, done.
- **W3.** An editor shows a node's label by its state's base: a new node's label as other text, an in-progress node's in a light blue, a waiting node's in a light pink-orange of the same lightness and saturation, and a done node's in gray. Types, tags and other marks keep their own colors.
- **E2.** **The workspace and its pins** (M88, M89). An editor shows the workspace's `name` in place of its folder's name, and the folder's name when it has none. It shows the pins first, as pinned.
- **E3.** **Mirrors** (M48, M50). A mirror of a file shows the file's name in the mirror's place. A mirror under its own source shows the source's line but doesn't unfold. For lines under a mirror, an editor may offer to move them into the source.
- **E4.** **Built-in nodes** (M95). An editor puts these in them:
  - `_index`: every file of the workspace, with its node count
  - `_workspace`: the workspace itself, its `workspace` settings (M88, M96), types, tags and fields with how many nodes use them and where each is defined, workspace formulas (M41), pins (M89), the journal's and CSV files' settings, and totals
  - `_built-in`: what Semantics builds in: the system types (M53) and fields (M11) with their aliases (M41), the built-in states (M26), the built-in IDs and Ord's functions
  - `_settings`: the settings (M96), each with its value and where it comes from
  - `_shortcuts`: the editor's keyboard shortcuts in effect, each key with what it does, those the workspace sets first; an editor without keyboard shortcuts shows none
  - `_problems`: every error and warning, by file
  - `_unresolved`: the references, mirrors and paths that name nothing (M22.1, M23.1, M23.2, M48.1)
- **E5.** **Results** (M39, M41, M87, M97, L36). An editor shows each formula item's result after the formula, where it is written, as its text (M39). A result with objects it shows under the formula's line instead, as it shows calculated fields: a row for each field, `key = items`, a field whose value is an object as `key::` with its fields on the rows under it, one level in, and first a row `= items` for the items that aren't objects, so `=({"a": 1, "b": {"c": 2}})` shows `a = 1`, then `b::` with `c = 2` under it. Each object of several shows on a row of its own, its first plain field, with its other fields on the rows under it. An evaluation error shows after the formula, or in a calculated field's place.
  - A calculated field (M87) shows first under the node line, before what is written under the node, as its key, ` = ` and its result's text: `by a boat +expense`, with `line_a:: 2000` and `line_b:: 50` under it, shows `total = 2050` above them. It is drawn apart from field lines, and can't be edited there. A nested calculated field shows first under its field's line.
  - A workspace formula's result shows after its `formula`, a function as `ƒ($x)` (M41).
  - A template's result (L36), and a type template's target (M97), show in its place.
  - A one-time formula (M85) shows its result, as a `=` formula does, until it is written.

## 2. Suggesting

- **E6.** **Suggestions** (M24, M46, M48). When a value is typed, an editor offers the field's `options` first. When `@` is typed, it suggests nodes and the workspace's other files, by their paths. For a field whose plain values name nodes, it may suggest adding `reference:: true` or `options:: +name` to its definition.

## 3. When editors write

Semantics says what tools write into files. These are the recommended moments.

- **E7.** **Type definitions** (M84). An editor writes the edits a change to a type's field definitions makes once the change is done, not while it is being typed, as one edit of all the files, so one undo takes them back.
- **E8.** **One-time formulas and templates** (M85, M97). An editor that knows its cursor writes a one-time formula's result once the cursor is neither in the formula nor right before or after it, as after a space, a line break or a tap elsewhere. When a character typed right after it turns it into another formula that fails, or into text, as `~$date()x`, the result it showed takes its place and the character stays after it. A tool without a cursor writes a formula that ends where the person is typing once a space or a line break follows it, and one elsewhere once edits pause. A type template's target (M97) is fitted or restored when edits settle and the cursor isn't on the target's line, and on save.
- **E9.** **CSV settings** (V16). An editor that opens a CSV file of the workspace without a setting writes the guesses of V3 and V5 there, so that they can be seen and changed, and its CSV view has a command that sets the label column.

## 4. Files

- **E10.** **The language of a file** (F1, F3). An editor switches a file to Ord only when it would otherwise open it as plain text, so a `Makefile` keeps its own language.
