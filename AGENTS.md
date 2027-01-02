# Agent Instructions

This is a zero-dependency, pure-Blood (`deps: []`, `caps: []`) workspace implementing the minimal Datastar v1 SDK (`pkg/datastar`, `datastar`), optional test-time linter (`pkg/lint`, `datastar.lint`), optional ADR sugar extensions (`pkg/sugar`, `datastar.sugar`), and optional official `pkg/html` bridge (`pkg/html`, `datastar.html`).

## Workflow & Checks

- Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
- Run `blood check`, `blood test`, `blood lint`, and `bandage --fail-on warn` after edits (both `blood` commands auto-sync disk). Also run `blood bench` (on a copy without `unloaded:` in `pkg/datastar/package.blood`) after touching `pkg/datastar/src/sse.blood`, `pkg/datastar/src/attrs.blood`, `pkg/datastar/src/signals.blood`, `pkg/datastar/src/sugar.blood`, or `pkg/datastar/src/bundle.blood`.
- Resolve `blood lint` warnings and applicable advice; keep functions within `bandage` complexity limits (`bandage complexity`, `max = 25`). Never silence real findings with `blood-lint.json` allow lists or unjustified `bandage-ignore-next-line` comments.
- Preserve zero external `deps` (`deps: []` on `pkg/datastar`, only workspace-internal `datastar` on `pkg/lint` and `pkg/sugar`, and workspace `datastar` + first-party `html` `.Blood` on `pkg/html`) and `caps: []` in every workspace `package.blood` — framework integrations must go through pure `std.bytes.Bytes` writers or `SseEvent` values rather than adding HTTP dependencies.
- Keep `src/bench.blood` in `unloaded` in `pkg/datastar/package.blood` so dependents do not compile benchmark code.
- Never ship or reference Datastar Pro code. `pkg/sugar` holds small opt-in helpers emitting standard core `data-init`/`data-effect`/Web API patterns; docs should keep a respectful tone and note [Datastar Pro](https://data-star.dev/pro) for first-class reactive attributes.
- Frontend-agnostic web primitives live in companion repo [`calionauta/web.blood`](https://github.com/calionauta/web.blood); Blood-to-Blood Wasm live state lives in [`calionauta/live.blood`](https://github.com/calionauta/live.blood).
- **Scope & stdlib first:** Check `blood guide packages`, `std.sig`, and `pkg.sig` before writing helpers — never duplicate official Blood primitives (`html`, `std.Redacted`, `std.enc`, `std.url`, `std.bytes` SIMD), and keep test-only or optional tooling in separate `pkg/*` workspace members (`test_deps`).
- **Orthogonal, immediate-mode APIs:** Keep one primary verb per operation — let Blood carry the semantics (`mut buf`, defaulted `options = ...` with struct labels, `Vec.push`, `linear` frame tokens) instead of adding single-field wrappers, preset variants, or intermediate trees/buffers that force double passes.

## Language Convention

- All code, identifiers, filenames, comments, and documentation must be in **English**.

## Where Docs Live

- `README.md` — core SDK setup, quickstart, 2-layer SSE API + immediate-mode `ElementsFrame`, benchmarks, ADR parity, and links to optional packages / companion repos.
- `pkg/html/README.md` — `datastar.html` setup, `html.Js` action/signal helpers, and SSE bridges.
- `pkg/lint/README.md` — `datastar.lint` setup (`test_deps`), rules, suppression policy, and agent help output.
- `pkg/sugar/README.md` — `datastar.sugar` setup, helpers table, and Datastar Pro note.

Update the page that already owns the fact; create a new page only when no existing page can own it.
