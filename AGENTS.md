# Agent Instructions

This is a zero-dependency, pure-Blood package (`deps: []`, `caps: []`) implementing the Datastar v1 SDK and `datastar.lint`.

## Workflow & Checks

- Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
- Run `blood check` and `blood test` after edits (both auto-sync disk).
- Preserve `deps: []` and `caps: []` in `package.blood` — framework integrations must go through pure types such as `SseEvent` rather than adding HTTP dependencies.

## Language Convention

- All code, identifiers, filenames, comments, and documentation must be in **English**.

## Where Docs Live

- `README.md` = setup, usage, API surface, and SDK parity (only existing doc page)

Use the repo's exact filename and only pages that exist. Update the page that already owns the fact; create a new page only when no existing page can own it.
