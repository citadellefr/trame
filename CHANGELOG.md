# Changelog

## 0.6.0 — 2026-12-01

- A `File` that implements `SavedFile` is told of every save that went
  through, the file and what is kept beside it both, with the document and
  the bytes the store kept, before the peers receive `saved`. It is never
  told of a failed save, and a `File` without it works as before.
- A `DocSession` disposed with edits the hub has not confirmed writes their
  draft at once: the last two seconds typed offline were lost when the
  editor closed. It clears the draft when everything was confirmed.
- `DocSession.flushDraft` writes at once the draft the session would write
  in a moment.
- A draft that cannot be read is cleared once told in `rejections`, rather
  than told again at every opening.

## 0.5.2 — 2026-11-13

- `Hub.Snapshot` returns the state of a document, the `doc` frame a peer
  receives on joining, reading it if nobody has it open. It announces no
  presence: reading a document through `Serve` made a peer appear then
  disappear for the editors connected.

## 0.5.1 — 2026-11-10

- A session that was disposed no longer starts a timer: a selection or an
  edit made after `dispose` used to start the presence or draft timer again.

## 0.5.0 — 2026-10-15

- The hub sends a `beat` frame with every ping. A browser answers pings on
  its own and shows them to no page; the Dart session now takes a link that
  beat and then stayed quiet for 65 s (`silence`) for gone and reconnects,
  where a link the network dropped without a word looked open until TCP gave
  up, many minutes later. A hub that never beats is not held to it, and a
  client that does not know the frame ignores it.
- The Dart session spreads each reconnection delay from half to one and a
  half of its step, so that the clients a cut dropped do not all come back
  in the same second.
- A client that says `batch` in `sync` is written to every 20 ms at most,
  what waits meanwhile leaving as one message, a JSON array of frames; the
  first frame after a quiet time still leaves at once. With 128 people
  typing in one document, each frame was a write to 127 connections: the
  hub went from two and a half processors to less than half of one
  (`BenchmarkCrowd`). The Dart session asks for it; a client that does not
  is served as before.
- A document is saved 500 ms after the last edit instead of 2 s, and every
  3 s instead of 10 s while edits keep coming. Both delays stretch to four
  times what the last save took, for a document long to write.
- Clients that connect together share the frame of the whole document, not
  only its encoding: 128 of them no longer hold 128 copies of it.

## 0.4.0 — 2026-10-09

- The hub does less per keystroke: an edit is read in one scan and decoded
  before the room is locked, relayed as the client wrote it when nothing was
  rebased, and typed or deleted inside one run of a paragraph it costs a
  single copy of the run. A keystroke in a document of 200 pages went from
  37 to 13 allocations and from about 40 to 7 microseconds.
- Several clients connecting together share one encoding of the document,
  which a save no longer builds with repeated growth: connecting went from
  12 MB and 14 ms to 1 MB and 0.3 ms, saving from 2.2 MB to 1 MB. Reading a
  paste of cells takes a quarter of the time.
- `ot.DecodeEdit` reads an edit and tells whether it is as compact as it can
  be written; `Edit` decodes through it.
- A client connecting to a large document no longer waits for the hub to join
  its paragraphs one copy at a time: a document of 200 pages went from a
  second and a gigabyte of memory to a few milliseconds. Applying an edit
  across many paragraphs gains the same.
- A document with no node is sent as `[]`, not `null`: a client reads `null`
  as no document at all, and never opens an empty board.
- Dart: `DocSession.share` shows the others something of this person beside
  its selection — a pointer, a stroke being drawn — and `onShared` tells what
  a peer shares, as presence frames carry it. The hub already relayed them
  as they are. `share(now: true)` sends at once; `DocSession.authored` tells
  who made the edits of others.
- Dart: `DocSession(othersPrevail: true)` lets what others changed since stand
  against an undo or a redo that would overwrite it, for documents whose
  edits replace attributes rather than text.
- `MetaStore` and `MetaFile`: a format can keep something beside its file
  (the comments of a note) in a store that has room for it.
- Dart: `DocSession(drafts:)` keeps what the hub has not confirmed (the
  document it was editing and its edits, those in flight apart) in a
  `DocDrafts` store, and takes it up again when the document is opened
  next, offline or not: the hub tells what it had applied, and the rest is
  rebased over what changed meanwhile.
- Dart: when an undo gives new ids to the nodes it brings back, the
  attributes of text named `prefix.id` follow them.

## 0.3.0 — 2026-10-05

- `Follower.Follow` is told who made the edit it follows, and the
  documentation says what was already so: it applies its changes itself.
- `hello` tells the client the `id` it is known by; the Dart session keeps
  it as `DocSession.id`, to sign what it writes.

## 0.2.0 — 2026-10-04

- Dart: a tree keeps the text of its nodes paragraph by paragraph, in
  blocks, as the Go package does: a keystroke in a note of 1 MB no longer
  copies the note (from 22 ms to about 1 ms under `flutter test`).
  `Node.text` is made the first time it is read after an edit;
  `Node.textLength` tells its length without making it.

## 0.1.1 — 2026-10-04

- A keystroke in a long paragraph no longer walks through it a dozen
  times: the length of an op is measured once, that of the edited paragraph
  deduced, and ASCII text counted eight bytes at a time. In a paragraph of
  1 MB, from 20 ms to 2.5 ms.

## 0.1.0 — 2026-10-02

- The hub, `ot` and the Dart session of L'Office, moved out of it to be shared
  with Bref. The hub takes a `Format`; `Text` serves plain text files.
  `trametest` and `package:trame/testing.dart` are what their tests connect
  with.
