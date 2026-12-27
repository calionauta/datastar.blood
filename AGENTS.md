# Agent Instructions

This is a zero-dependency, pure-Blood package (`deps: []`, `caps: []`) implementing the Datastar v1 SDK and `datastar.lint`.

## Workflow & Checks

- Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
- Run `blood check`, `blood test`, and `bandage --fail-on warn` after edits (both `blood` commands auto-sync disk). Also run `cd integrations/http && blood check && blood test` after touching that package, and `blood bench` after touching `src/sse.blood`, `src/attrs.blood`, `src/signals.blood`, `src/bundle.blood`, or `src/lint_html.blood`.
- Run `blood lint` on edited files and resolve warnings and applicable advice; keep touched functions within `bandage` complexity limits (`bandage complexity`). Never silence real findings with `blood-lint.json` allow lists or unjustified `bandage-ignore-next-line` comments.
- Preserve `deps: []` and `caps: []` in the root `package.blood` — framework integrations must go through pure types such as `SseEvent` rather than adding HTTP dependencies. The workspace has one member, `pkg/stream` (`bloodstream`), which depends on `datastar` only. HTTP transport attach lives in `integrations/http` (`bloodstream-http`), a standalone package (own caps/grants, `datastar` from the release tag + `http`) outside the root workspace, because workspace root grants are bounded by the root package ceiling.
- Never ship or reference Datastar Pro code; Pro conveniences live in `src/compat.blood` as free-attribute shims, and `datastar.lint.PRO_ATTR` points to them.

## Language Convention

- All code, identifiers, filenames, comments, and documentation must be in **English**.

## Where Docs Live

- `README.md` = setup, usage, API surface, and SDK parity (only existing doc page)

Use the repo's exact filename and only pages that exist. Update the page that already owns the fact; create a new page only when no existing page can own it.
