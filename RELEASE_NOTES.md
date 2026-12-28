# P5 Archive Browser — Pre-release Notes

> **For testing: 0.40 (build 67).** See
> [`RELEASE_BLURB_0.40_BUILD_67.md`](RELEASE_BLURB_0.40_BUILD_67.md): Restore Folder works with
> P5 8.0.6.
>
> **Latest release: 0.39 (build 64).** See
> [`RELEASE_BLURB_0.39_BUILD_64.md`](RELEASE_BLURB_0.39_BUILD_64.md): a layout fix in
> Catalog Tools. The substance is in 0.38 (build 63) —
> [`RELEASE_BLURB_0.38_BUILD_63.md`](RELEASE_BLURB_0.38_BUILD_63.md) — compacting the
> catalog, backups that do not block the app, Catalog History, and a sidebar in Settings.
>
> This file had been left at 0.31 while 0.33, 0.34, 0.35 and 0.37 shipped. Each
> release's notes are the per-version blurb it links from; what follows is kept as the
> 0.31 history.

## v0.31 (build 44)

Build 44 was the pre-release at the time. It carries everything described below,
which first appeared in build 42, plus an update-alert fix that was made in the
unpublished build 43 — see
`RELEASE_BLURB_0.31_BUILD_44.md`. There are no catalog or settings changes.

---

## Build 42 — what this pre-release introduced

This pre-release adds the app's first operation that writes to the P5
server: restoring a whole tape folder's subtree directly from P5, in a
single request, off by default. It also adds read-only folder-size
summaries (Folder Info and a Folders search scope), and includes the
earlier schema-safe P5 inventory import, P5 Web GUI Volume Inventory
support, and LTO-5 through LTO-10 generation recognition from prior builds.

## Highlights

- **Restore Folder from P5 Archive.** Restoring one directory handle
  recovers its entire subtree in a single request, confirmed against a live
  P5 8.0.4 server. Off by default — enable in **Settings ▸ Restore**. The
  confirmation sheet shows the expected file count/size from the local
  catalog (not from P5's own directory listing) and the exact computed
  destination. After the job completes, the app independently verifies what
  landed against what was expected whenever the destination is readable
  from this Mac, rather than trusting a completed P5 job — P5 has been
  observed to report success while omitting files. Every attempt is logged.
- **Folder Info** and **Search All Tapes ▸ Folders** show a folder's
  recursive file count and size, rolled up across every tape that holds
  part of it — read-only, no P5 connection required.
- Restoring an individual file, rather than a whole folder, is intentionally
  not included yet — see **Not included yet** below.
- **Build 38** was a packaging fix only: the app now fetches its
  update-checker component from a tagged GitHub release instead of a local
  build-time reference. Nothing testers noticed change — same update-check
  behavior as build 37.
- **Build 39 fixed a real Restore Folder bug.** A folder P5 had actually
  archived could be reported as "was not found in N archive index(es)
  across N client(s)." Browser's own catalog paths never carry a leading
  slash, but P5's entry-resolution endpoint has been observed to require one
  for some paths and reject it for others. The app now tries both forms
  before reporting not-found. If you hit this on build 37 or 38, please
  retest on build 39 or later — see **Testing Restore Folder** in
  [Tester Notes](TESTER_NOTES.md).
- **Build 40 fixes an empty-window bug.** The restore confirmation, restore
  result, and Folder Info windows could occasionally appear as a small,
  wordless, empty window that only closed with Escape, requiring a retry.
  This was a SwiftUI timing issue in how those windows were shown; the fix
  makes it structurally impossible for the window to appear before its
  content is ready.
- **Build 40 adds mid-run restore visibility.** P5 doesn't report a distinct
  status for "waiting on a tape to load" — a restore job just shows
  "running" the entire time. The progress banner now also shows a few lines
  from P5's own detailed job report underneath the status, refreshed every
  few seconds, as the closest available signal to what P5 is actually doing
  right now. This has not yet been confirmed against a real tape-load wait —
  testing so far has used a disk-based archive pool.
- **Build 41 is a small wording fix.** Folder Info's loading message said
  "Summing catalog rows…" — internal terminology, not something a tester
  needs to parse. It now says "Counting files and adding up sizes…".
- **Build 42 fixes a real bug found during tape-restore testing.** A restore
  that needed a tape not currently loaded could be reported as a failed
  mismatch a few minutes in, while P5 was still legitimately waiting for the
  tape and the job hadn't actually ended. The app's own watch loop was
  giving up after a fixed 10 minutes and, on giving up, was incorrectly
  treating the job as finished rather than saying it might still be
  running. The app now watches for up to an hour, and if it does give up
  first, the result screen says plainly the job may still be in progress
  rather than reporting a false result. This also confirmed that a single
  folder can legitimately be archived across more than one tape — the
  confirmation sheet already carries a caveat for that.

- **Review Inventory Columns** identifies the known six-column P5 Archive
  Export/direct `nsdchat` profile and P5 Web GUI's eight-column Volume Inventory
  profile before a manual file, folder, or combined CSV + TSV import.
- The complete TSV is validated before any catalog change. Unsupported, mixed,
  shifted, malformed, nonnumeric-size, and invalid-UTF-8 replacements preserve
  the last good tape inventory.
- The eight-column profile reads size from column 4 rather than mistaking its
  volume identifier for bytes. Empty trailing checksums remain column 8.
- Detected schema, ordered field mapping, source, row count, and imported total
  are retained as inventory provenance.
- Watch folders automatically accept both known profiles. Unknown layouts are
  recorded as needing column review instead of being guessed.
- LTO-5 uses a cyan/teal disc and LTO-10 uses magenta. Filters, sorting,
  details, source-folder recognition, and official LTO-10 LA/PA identifiers
  cover LTO-5 through LTO-10.
- Documentation separates official native and advertised compressed cartridge
  capacities from content-size inference. A size estimate is labeled **LTO-X or
  newer**, never as exact media identification.
- Fast indexed file search across imported tape inventories.
- Files and Projects search modes with Recent and Saved searches.
- Search labels use query-first wording such as `Apple - Files` and
  `Apple - Projects`.
- File results open the matching tape and return to retained search results.
- Project tape rows open the selected project path and return to Project results.
- Large tape inventories load folder by folder instead of constructing the
  complete tree in memory.
- Tape-local searches retain the complete match count and display a bounded
  result list.
- Tape rows identify LTO generation by disc color and show visible indicators
  for a missing barcode, inferred generation, location, and live online/offline
  state. The User Guide includes the complete legend.
- Persistent Archive Groups organize tapes independently from TSV source-folder
  provenance.
- Archive Groups support create, rename, reorder, merge, safe deletion, search,
  multi-selection, and bulk tape moves.
- Collapsed disclosure groups and tape counts keep large sidebars compact.
- Reimports preserve manual Archive Group assignments.
- Combined Archive Folder import loads one top-level volume-list CSV before its
  root and generation-folder TSV inventories.
- Balanced SQL-style outer single quotes are removed from CSV values before
  identity matching. A synthetic `'90010'` CSV volume now reconciles with TSV
  volume `90010`; apostrophes inside legitimate values remain unchanged.
- Settings ▸ **Catalog Data** can remove only quote-polluted CSV-origin records
  with zero imported files. Inventory-bearing tapes are never candidates.
- **Back Up Catalog…** creates a transactionally consistent standalone SQLite
  file while Browser remains open.
- **Back Up and Reset Catalog…** stops the watch folder and requires an
  automatic dated backup before clearing imported tapes, inventories, Archive
  Groups, and watch history. P5/project settings and the Keychain password are
  preserved.
- Catalog Data reports the main database plus active SQLite WAL/shared-memory
  sidecars so operators can see the complete live footprint.
- **Preferred Backup Folder** can target another mounted drive. Manual backup
  panels open there and automatic pre-reset backups use it.
- Manual catalog backup filenames end in exactly one `.sqlite`.
- If that preferred folder is unavailable or not writable, reset stops without
  changing the catalog.
- The app checks public GitHub releases at most once per day and alerts only
  when a newer version/build is available. **Check for Updates…** performs an
  immediate check; downloads remain operator initiated.
- Import File Inventory (TSV)… accepts either one selected TSV from a larger
  folder or the existing folder-based bulk import.
- P5-native Volume Inventory filenames such as the synthetic example
  `90002_vol_inventory.tsv` retain the numeric P5 volume ID and correctly leave
  Barcode empty; `vol_inventory` is a description, not a barcode.
- Build 31's narrowly known mistaken `vol` barcode repairs automatically without
  broadly clearing real, unusual, CSV, P5, or user-entered values.
- Barcode-less tapes with a P5 volume ID offer **Resolve from P5** in Info &
  Notes. The lookup matches P5's volume list by label or numeric ID, then checks
  the individual volume detail.
- When P5 supplies a real label for a numeric TSV stub, the app merges the tape
  identity while preserving searchable inventory and Archive Group placement.
- P5 Location remains a visible, read-only field. `<empty>` displays as a dash
  and does not create a sidebar map pin; genuine shelf, slot, drive, or note
  values still display and remain searchable.
- Durable Watch Folder history records source state, successful fingerprints,
  runs, attempts, interruption recovery, and inventory provenance.
- Bulk and single-tape P5 metadata refreshes run a bounded preflight and display
  a clear stopping message when P5 is unavailable.
- CSV and P5 API metadata provenance is visible separately from TSV inventory.
- P5 Tools lists archive indexes and archive plans.
- Read-only file verification automatically checks all discovered archive
  indexes and can show possible volume, barcode, and P5 location information.
- In-app help explains importing, searching, browsing, verification, and the
  restore handoff.
- Documentation recommends
  [P5 Archive Export](https://github.com/macvfx/p5ArchiveExport)'s Volume Export
  workflow for generating compatible per-volume TSV inventories, the optional
  volume-list CSV, and LTO-generation folders.

## Not included yet

- Portable prepared-database import/export.
- Named multiple P5 servers and server-scoped tape identity.
- Archive Group-bound manual/watch imports and server-routed verification.
- Automatic volume-list CSV watching.
- A user-owned manual barcode override with reported-versus-override provenance.
- An unrestricted custom inventory-column mapper. Unknown layouts stop safely;
  the two validated P5 profiles require no manual mapping.
- A complete operator-facing manual/watch Import History and persistent rotating
  diagnostic logs. Durable watch attempts remain stored internally; these
  operator views are deferred beyond Build 36.
- **Individual-file restore.** Only whole-folder restore is included. Per-file
  selection needs a per-entry destination path to avoid restored files
  landing in the wrong place when two files share a name across folders, and
  that isn't built yet.
- Archive submission — this app never writes anything except restored files
  from a folder restore the operator explicitly confirmed.
- A full restore-history browsing UI. A "last restore" summary is shown in
  Settings ▸ Restore; each attempt is logged internally.
- Moving the active catalog database to another drive.

See [Tester Notes](TESTER_NOTES.md) for installation limitations and the
recommended test pass.
