# P5 Archive Browser 0.40 (build 67), pre-release

Restore Folder works with P5 8.0.6. This is a pre-release for testing. Build 64 of 0.39 stays the
latest release.

## Fixed

- **Restore Folder works with P5 8.0.6.** P5 8.0.6 sends the ID of an archived folder in a new,
  encoded form. Browser sent it back unchanged, and P5 refused the restore with "could not resolve
  handle". Browser now decodes it first. Nothing changes with P5 8.0.5 and earlier.

## New

- **What's New is brief.** Help ▸ What's New shows a line or two for each version, with buttons
  for the full release notes and the user guide.

## Good to know

- If a restore job is cancelled in P5's own interface, Browser can go on watching for up to an
  hour, because P5 no longer lists the job. Check P5's job list.

## What to test

- Restore a small folder from a P5 8.0.6 server, and check that every file arrives.
- Restore from an older P5 server, if you have one.
- Look at Restore History afterwards.

---

Requires macOS 14.6 or later. Universal, signed and notarized.
