# Changelog

All notable changes to toml-edit-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.2 — 2026-12-02

### Changed

- `tedititem.digits_of` reads a digit with `ascii.hex_value` and refuses a value that is not below the base, in place of a private `digit_value`; the four bases TOML has are at most 16, so every literal reads as before.  The decimal tests of `tedititem` and the bare-key class `teditkey.bare_byte_ok` are `ascii.is_digit` and `ascii.is_alnum` with the two punctuation bytes.  27 lines removed, 5 added.  No signature or answer changed.  `teditdoc.is_space` stays: it holds space, tab and carriage return, and `ascii.is_space` also holds line feed, vertical tab and form feed.
- The `novo` floor is `>= 0.26.10`.

## 0.1.1 — 2026-11-29

### Changed

- `tedititem` and `teditkey` call `ascii.hex_value` in place of their private `hex_value` and `hex_digit`; `teditdoc` calls `ascii.is_digit` in place of its private `is_digit`. No signature or answer changes. The `novo` floor is `>= 0.26.3`.

## 0.1.0 — 2026-11-03

### Changed

- Internal: ladders rewritten as `match` with character literals, and the end-of-line lookup answers an optional instead of -1. No public signature changed.

### Fixed

- **`set_comment` replaces the comment an entry already carries.**  A
  non-empty comment takes the entry's existing comment away first —
  above the entry or after its value, written by the file or by an
  edit — and writes the new one where the policy's `comment_above`
  says, so `# old\na = 1\n` becomes `# new\na = 1\n` and
  `a = 1 # old\n` becomes `# new\na = 1\n`.  The empty string removes
  a comment the file wrote after the value as well, leaving the line's
  newline (and a CRLF line's `\r`), so `comment_at` answers `""`
  afterwards.  The `KNOWN LIMITATION` cases in
  `test_set_comment_over_a_comment_the_file_already_carried` now assert
  this behaviour.

This release requires novo 0.23.0 or later.

## 0.1.0 — 2026-10-12

**The bodies land.**  Every `todo()` the 0.0.1 interface shipped — 108 of
them, across the six modules under `src/` and the six suites beside
them — is implemented, and the package parses, edits and renders.
`stability` stays `experimental`: no program outside this repository
has used it yet.

- toml-edit-nv resolves `toml-nv = "^0.1.0"` from the registry at
  0.1.1, as it did before the bodies landed.  Nothing in this package
  names a path into a sibling checkout.

### Added

- `tedititem` — the item and decor model with its bodies: an item
  remembers the exact bytes it was written as (`TeditSpan` into the
  original, or `TeditMade` text), and every `TeditNewValue` constructor
  and reader answers.
- `teditkey` — bare, basic-string and literal-string keys, `key_eq`
  over decoded names, and dotted paths with `path_segments` refusing a
  trailing, leading or doubled dot at the offset of the offending byte.
- `teditfmt` — `infer` with a confidence (a document that shows no
  habit scores 0 rather than guessing), the three named policies, and
  the writers (`eq_separator`, `quote_string`, `indent_for`).
- `teditdoc` — `parse`/`parse_bytes` into an item tree plus a splice
  list, `render`/`render_bytes`, the reads, the six edits
  (`set`, `insert`, `upsert`, `remove`, `rename`, `retype`), and the
  comment pair (`set_comment`/`comment_at`).
- `teditconv` — the toml-nv bridge: `to_value`, `value_at`,
  `from_value`, `apply_value`, `replace_value`, and the value
  comparison helpers.
- `tests/toml_edit_nv_edge_tests.nv` — 32 tests over the edges and the
  refusals the happy path never reaches.  The assertion the suite
  exists for is that every instrumented line under `src/` is exercised
  by a test or excused in place.

### Fixed

- **An entry under an implicit parent is written where it can be read
  back.**  A table that exists only as a segment of a path an edit
  wrote (`insert(d, "a.b.c", ...)` on an empty document) has no line to
  append beside; the entry's own header is written at the end of the
  file instead, and the interior of the chain the edit wrote keeps its
  shape.  Pinned by
  `test_a_new_entry_under_an_implicit_parent_gets_a_line_of_its_own`.
- **An entry with nowhere to go is refused, not misplaced.**  A
  top-level pair cannot be appended after a table an edit wrote (the
  appended byte would be read back as a member of that table), and a
  member cannot be appended at the offset where an edit wrote a table
  of its own.  Both are `TeditWouldChangeShape` refusals rather than
  files whose bytes and whose tree disagree; pinned by
  `test_an_entry_that_cannot_be_placed_is_refused_and_not_misplaced`.

### Known

- **`set_comment` does not replace a comment the file already
  carried.**  `set_comment(d, path, "")` leaves a *parsed trailing*
  comment in place (while `comment_at` still answers it), and a
  non-empty `set_comment` writes a second comment line above an entry
  that had one.  A comment this document wrote itself *is* replaced.
  Filed as
  `projects/novo/bugs/teditdoc-set-comment-leaves-the-comment-a-file-already-carried-in-place.md`;
  the behaviour is pinned, and labelled `KNOWN LIMITATION`, in
  `test_set_comment_over_a_comment_the_file_already_carried`.  The
  workaround is to rewrite the line (a `remove` then an `insert`, or
  `teditconv.from_value`) rather than to ask `set_comment` to clear it.
- **A header with bytes after its closing bracket is read, not
  policed.**  `[a]]` and `[a] x = 1` are spellings the specification
  forbids; the reader stops at the closing bracket and the rest of the
  line rides in the item's decor, so the file round-trips byte for
  byte.  An edit never writes one, and refusing would lock out the one
  caller that has such a file.  Pinned in
  `test_a_header_that_never_closes_is_a_parse_error`.
- **An entry an edit wrote takes three of the four edits**: a second
  `set`, `retype` and `remove` work, and `rename` is the one that does
  not — a written key sits inside the text the edit wrote, and the new
  name is a different length.  The refusal is named at the site.
- **A duplicate key is a parse refusal** (`defined twice`, at the
  offset of the second key); dotted keys and headers that imply tables
  are read as the file spells them, and a `set` through a dotted path
  rewrites the value and nothing else.
- **84 instrumented lines under `src/` are excused in place** with a
  `// cov: skip — <reason>` marker: refusal arms reachable only from a
  document this package cannot itself build (a written splice that is
  gone, the root's parent, an arm of a writer the policy never selects),
  the utf8 and boundary guards, and the two composite arms of
  `new_value_text` that a `from_value` write does not take.  Every
  marker's reason says which of those it is; `teditconv.nv`,
  `tediterr.nv`, `tedititem.nv`, `teditkey.nv` and `teditfmt.nv` are at
  98–100% with the markers' lines counted as not-run.

## 0.0.3 — 2026-09-28

The dependency ranges move to the dependencies' current releases.  A
pre-1.0 caret range admits only the release it names, so the old
ranges held this package on interface releases, and a program could
not take this package beside those packages' current releases.  No
signature in this package changed.

- toml-nv: `^0.0.3` to `^0.1.0`.

## 0.0.2 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

## 0.0.1 — 2026-09-11

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `tedititem` — `TeditRaw` and its two variants, the decor model, the
  five item kinds, a value that keeps its `repr` beside its meaning,
  and the constructors for a new value.
- `teditkey` — the three key spellings as a value, `key_eq` over
  decoded names, and dotted paths with the one place a string path and
  a key list disagree stated rather than discovered.
- `teditfmt` — `TeditPolicy`, the three named policies, and `infer`
  with a confidence.
- `teditdoc` — `parse`, `render`, `render_to<W: Write[e]>`, the reads,
  and the six edits: `set`, `insert`, `upsert`, `remove`, `rename`,
  `retype`.
- `tediterr` — eight refusals, each a refusal rather than a repair.
- `teditconv` — `to_value`, `from_value` under a policy, and
  `apply_value` / `replace_value` as two names rather than one flag.

### Known

- **`TeditRaw` is the load-bearing interface.** Every byte a render
  emits is either a span into the original or text this package made,
  so "untouched bytes come back identical" is a property of the type
  and `made_count` is how a test asserts it.
- **`teditdoc.edits` answers the splice list**, against the original's
  offsets, ascending — which makes `novo pkg add`'s "one line, nothing
  else moves" a one-line assertion.
- **A formatting policy can be read off the document** (`teditfmt.infer`),
  so a new line matches the file it lands in; `manifest_policy()` pins
  the two decisions a manifest must not leave to inference.
- **No `TeditPlacement` variant sorts an existing table**, deliberately.
- **`@tier(embedded)` is not claimed**, and the README says why: three
  heap structures whose size is the file's.
- **The overlap with toml-nv's `tomledit` is named in the README**, with
  a table of what each does, and the decision about the duplicate is
  left to the owner of both rows rather than taken here.
- One dependency, `toml-nv ^0.0.3`, for the value tree and nothing else.
- The scaffold's `src/toml_edit.nv` was dropped: `toml_edit` is not a
  module name this package wants, and `tomledit` is toml-nv's.

### Design notes

- An item tree rather than source text with patched spans. Patching
  spans answers `set` and cannot answer `insert` (there is no span to
  patch and a policy has to be consulted), `rename` (two splices whose
  offsets depend on each other) or creating a table that does not yet
  exist (where "the right place" is a statement about the tree).
- `from_value` exists although toml-nv's `tomledit` refuses the
  direction. The argument for refusing holds for a package with no
  formatting policy. Here the policy that generates a file is the same
  value that governs every later edit, so a generated lock file or a
  scaffolded manifest stays consistent with itself.
- `replace_value` is a separate name rather than a flag on
  `apply_value`. A `true` at a call site does not tell a reviewer that
  a config file's unmentioned half is about to go.
- Two things of `toml_edit`'s are deliberately not ported: mutation
  through a mutable reference, because this package answers new
  documents, and the `Document` deref that makes `doc["a"]["b"]` work
  and a missing key a panic.
- The overlap with toml-nv's `tomledit` is real and unresolved. Both
  packages are interfaces with no bodies. The defensible outcomes are
  that toml-nv's stays as the small path for a caller that only sets a
  value, or that it is dropped in favour of a toml-edit-nv dependency
  before either is implemented. Two implementations of decor
  preservation in one registry is not defensible. The decision belongs
  to whoever owns both.
- `novo pkg add`'s consumer is a pair, not a call. `manifest_insert_dep`
  and `manifest_key_pos` in the compiler scan the same file twice with
  two hand-written scanners. `teditdoc.insert` and
  `teditdoc.position_of` replace both or neither.
