# datastar.blood

A zero-dependency, pure-Blood (`caps: []`, `deps: []`) **Datastar v1 SDK** conforming 1:1 to the official [`starfederation/datastar/sdk/ADR.md`](https://github.com/starfederation/datastar/blob/develop/sdk/ADR.md) specification, with the official **Datastar v1.0.5** client bundle (`35,673` bytes) embedded directly inside the library — plus **AI-friendly structured errors**, **typed attribute builders**, and a **built-in `datastar.lint` engine**.

## Installation

```sh
blood pkg add github:calionauta/datastar.blood@v0.8.1 --name datastar
blood pkg lock
```

Or in `package.blood`:

```blood
Dep {
    name: "datastar"
    source: .Git { url: "https://github.com/calionauta/datastar.blood.git", tag: "v0.8.1" }
    caps: []
}
```

## Quickstart (with Blood's `pkg/http`)

```blood
@derive(std.Json)
struct CounterSignals {
    count: i64,
}

fn serve_datastar_js() -> http.Response {
    http.Response.text(200, datastar.datastar_js())
        .with_content_type("application/javascript; charset=utf-8")
        .with_header("Cache-Control", "public, max-age=3600")
        .with_header("ETag", "\"datastar-v${datastar.DATASTAR_VERSION}\"")
}

fn handle_increment(method: str, query: str, body: str) -> http.Response {
    let sig = try { datastar.read_signals<CounterSignals>(method, query, body)? } catch {
        e => return http.Response.text(400, e.format())
    }
    let next = sig.count + 1
    let w = datastar.SseWriter.new()
    w.patch_elements_outer("<div id=\"counter\">$next</div>")
    w.patch_signals_typed(CounterSignals { count: next }, datastar.PatchSignalsOptions {})
    http.Response.text(200, w.finish())
        .with_content_type(datastar.SSE_CONTENT_TYPE)
        .with_header("Cache-Control", datastar.CACHE_CONTROL_NO_CACHE)
        .with_header("Connection", datastar.CONNECTION_KEEP_ALIVE)
}
```

For strict Content Security Policies without `'unsafe-eval'`, add `datastar.csp_nonce_attr(nonce)` to your `<html>` tag to activate Datastar v1.0.5's built-in inline `<script>` compiler.

## Live Streams & Security Hardening (v0.3.0)

- **`SseEvent` + `SseWriter.events()` / `SseWriter.into_events()`**: pure framework-agnostic events (`{ event, id, retry_ms, data }`) for pushing Datastar patches directly into `http.SseHub.publish` / `hyper.publish` while keeping `deps: []`, `caps: []`. Standalone helpers: `patch_elements_sse_event`, `patch_signals_sse_event`, `remove_elements_sse_event`, `execute_script_sse_event`.
- **Script breakout escaping**: `execute_script` escapes `</` → `<\/` inside the JS body so embedded strings cannot close `<script>`.
- **SSE line-injection sanitization**: `selector`, `view_transition_selector`, and `event_id` strip/flatten `\r`, `\n`, and `\0`.
- **Same-origin redirect validation**: `is_local_path(path)`, `SseWriter.redirect_local(path)` (falls back to `/`), and `SseWriter.try_redirect_local(path)` (fails with `INVALID_REDIRECT`).
- **Compression-safe headers**: `CACHE_CONTROL_NO_CACHE_NO_TRANSFORM` and `sse_headers_no_transform()` for safe use behind compression middlewares.
- **Case-insensitive `Datastar-Request` header check**: `is_datastar_request_header` now accepts `"true"`, `"TRUE"`, etc.
- **Single-mode SSE writers & fail-fast helpers (v0.7.0)**: `SseWriter.new_text()` (zero `SseEvent` allocation, direct text writes for single-line patches), public `SseWriter.new_events_only()` (skips text rendering for `http.SseHub`), `root_tag_id(html)` (stops at the root opening tag so child IDs cannot false-positive in `try_patch_elements`), single-pass `read_signals<T>`, and `try_csp_nonce_attr(nonce)` (escapes and rejects blank nonces).

## AI-Friendly Errors & Typed Builders (v0.2.0)

Every `DatastarError` now carries a stable `UPPER_SNAKE_CASE` `code`, explanation `message`, and actionable `fix`, formatted via `e.format()` as:

```text
[ERROR] PATCH_ELEMENTS_NO_TARGET: ... | fix: Set PatchElementsOptions.selector for inner/prepend/append/before/after/remove modes
```

### Validated Types & Strict Writers

- `Selector.parse(s)` / `Selector.by_id(id)` — rejects blank selectors (`PATCH_SELECTOR_EMPTY`) and invalid IDs (`INVALID_ELEMENT_ID`).
- `ElementId.parse(id)` — bare DOM ID (no leading `#`, no whitespace), convertible via `.to_selector()`.
- `SignalName.parse(name)` — JS identifier or dotpath (`[A-Za-z_$][A-Za-z0-9_$.]*`), `.ref_expr()` returns `"$$<name>"`.
- `ClientSignal<T>` — marker type for two-way `data-bind` client-owned inputs.
- `WindowEvent`, `DocumentEvent`, `OnModifier` — typed enums for `attr_on_window`, `attr_on_document`, `attr_on`, `attr_on_click`, `attr_on_submit`, `attr_on_interval`, `attr_bind`, `attr_class`, `attr_style`, `attr_indicator`, `attr_init`, `attr_effect`, `attr_show`, `attr_text`, `attr_signals`, `attr_signals_if_missing`.
- `SseWriter.try_patch_elements`, `try_remove_elements(sel: Selector, ...)`, `try_patch_signals`, `try_execute_script` — fail early with structured `DatastarError` codes before emitting broken SSE frames.

## Built-in `datastar.lint` (inspired by [`calionauta/datastar-lint`](https://github.com/calionauta/datastar-lint))

Run directly inside your app's `blood test` suite — no external binary or AST plugin required:

```blood
let cfg = datastar.lint.LintConfig {
    allowed_data_attrs: ["data-custom"],
    allows: [
        datastar.lint.LintAllow {
            code: "CLIENT_BOUND_SIGNAL_WRITTEN",
            reason: "auto-select newly created item",
        },
    ],
}
let findings = datastar.lint.lint_exchange(page_html, sse_body, cfg)
datastar.lint.assert_no_errors(findings)?
```

- **HTML rules (`lint_html`)**: `UNKNOWN_ATTR`, `UNKNOWN_ATTR_TYPO` (Levenshtein suggestion), `KEY_NOT_ALLOWED`, `INVALID_MODIFIER`, `PRO_ATTR` (`strict_pro: true`, includes `data-match-media`), `FOREIGN_ATTR`, `INLINE_JS_HANDLER`, `ON_INIT_NO_EVENT`, `ON_LOAD_NO_EVENT`, `ON_DOM_CONTENT_LOADED_NO_EVENT`, `ON_RESIZE_NO_EVENT`, `ON_HASHCHANGE_NO_EVENT`, `PATCH_ELEMENTS_NO_ID`, `BIND_NO_NAME`, `BIND_NON_FORM`, `FORM_SUBMIT_MISSING`, `INDICATOR_AFTER_INIT`, `UNSAFE_URL_ATTR`, `UNSAFE_SRCDOC`, `ORPHAN_HTML_TARGET`.
- **SSE & cross-reference rules (`lint_sse`, `lint_exchange`)**: `PATCH_ELEMENTS_NO_TARGET`, `PATCH_SELECTOR_EMPTY`, `PATCH_SIGNALS_NOT_OBJECT`, `EXECUTE_SCRIPT_EMPTY`, `CROSSREF_ORPHAN_SELECTOR`, `CLIENT_BOUND_SIGNAL_WRITTEN` (allows `onlyIfMissing: true`).
- **Suppression & config policy**: enforces `SUPPRESS_UNKNOWN_CODE`, `SUPPRESS_NO_REASON`, `SUPPRESS_BLOCKED` (for silent-failure rules), `SUPPRESS_UNUSED`, and `ALLOW_REDUNDANT_CORE` (flags core attrs like `data-nonce` in `allowed_data_attrs`). `LintAllow.target` scopes a suppression to one signal, selector ID, or attribute; `allowed_data_attrs` also supports trailing prefix wildcards (e.g. `"data-tl-*"`). Use `assert_clean(findings)` to fail on warnings as well as errors.
- **Outputs**: `format_findings(findings)` (human & LLM readable) and `findings_to_json(findings)` (machine readable).

## Pro-Free Shims, Typed HTML, Typed Signal Frames (v0.4.0 → hardened in v0.5.0)

No Datastar Pro code or licence is needed: every Pro convenience is reproduced with free attributes and plain JS expressions, and agents get the mapping from the lint itself.

### `datastar.compat` — free-attribute shims for the Pro features

Each helper returns one HTML attribute string (or several attributes joined by a space) built with the `attr_*` builders, ready to splice into an element's open tag and accepted by the MIT `datastar.js` bundle.

| Pro attribute / action | Free shim | Emits |
| --- | --- | --- |
| `data-persist` | `compat.persist_signal(sig, key)` / `compat.persist(sig)` | `data-init` + `data-effect` over `localStorage` |
| `data-query-string` | `compat.query_string_signal(sig, param)` | `data-init` + `data-effect` over `URLSearchParams` |
| `data-replace-url` | `compat.replace_url(expr)` / `compat.replace_url_once(url)` | `data-effect` / `data-init` calling `history.replaceState` |
| `data-scroll-into-view` | `compat.scroll_into_view()` / `compat.scroll_into_view_smooth()` | `data-init="el.scrollIntoView(…)"` |
| `data-match-media` | `compat.match_media_signal(sig, query)` | `data-init` with `matchMedia` + change listener |
| `data-view-transition` | `compat.view_transition(name)` | `style="view-transition-name: …"` (name sanitised) |
| `data-on-raf` | `compat.on_raf(expr)` | `data-init` with a `requestAnimationFrame` loop |
| `data-on-resize` | `compat.on_resize(expr)` | `data-init` with a `ResizeObserver` on `el` |
| `data-animate` | `compat.animate_style(prop, expr, ms)` | `data-effect` driving a CSS transition on `el` |
| `data-custom-validity` | `compat.custom_validity(expr)` | `data-effect="el.setCustomValidity(…)"` |
| `@clipboard()` | `compat.clipboard(expr)` | `navigator.clipboard.writeText(…)` expression |
| `@fit()` | `compat.fit(expr, in_min, in_max, out_min, out_max)` | clamped linear interpolation expression |
| `@intl()` | `compat.intl_number(expr, locale, json)` / `compat.intl_datetime(…)` | `Intl.NumberFormat` / `Intl.DateTimeFormat` expression |

Every fallible helper returns `fails { datastar.DatastarError }` (`?` at the call site) and rejects empty expressions, empty keys/params, impossible `fit` ranges, and `view_transition` names that sanitise to nothing — no silent `data-*=""` attributes.

`compat.shim_hint(attr_base)`, `compat.pro_action_hint(action)` and `compat.pro_attr_base(helper)` expose the same mapping to tooling and agents. Two behaviours are approximations, not clones: `animate_style` animates a CSS property with a transition instead of interpolating an HTML attribute, and persistence/query-string are per signal rather than a whole-tree mask.

### `datastar.html` — typed signals and elements

Signals are values (`Sig`), never raw strings inside expressions, so you cannot mistype a signal name at a binding site: every attribute builder takes a `Sig`, and `Signals.attr()` emits `data-signals` from the same handles the markup uses. Seed defaults from a struct with `@derive(std.Json)` via `signals_from(value)`.

Add `@derive(datastar.Signals)` to the JSON state struct: the deriver emits a companion `CounterSignals.Signals` struct with one `datastar.html.Sig` field per field of the target, built by `CounterSignals.Signals.of(counter)`. A misspelt field (`refs.cuont`) is a compile error with a did-you-mean, and `Signals.add(sig, default_json)` registers the derived handle with the same validation as `Signals.sig`.

```blood
@derive(std.Json, datastar.Signals)
struct CounterSignals {
    count: i64,
    name: str,
}

let refs = CounterSignals.Signals.of(CounterSignals { count: 0, name: "" })
let s = datastar.html.Signals.new()
let count = s.add(refs.count, "0")?
let name = s.add(refs.name, "\"\"")?
```

Dynamic names built at runtime still go through `s.sig(name, default_json)?` and `SignalName.parse`, which fail with `INVALID_SIGNAL_NAME`; derived fields are the compile-checked path.

```blood
let s = datastar.html.Signals.new()
let count = s.sig("count", "0")?
let name = s.sig("name", "\"\"")?

let d = datastar.html.el("div")?
d.attr(s.attr())?
d.attr(count.text_attr())?
d.attr(datastar.compat.persist_signal(datastar.SignalName.parse("count")?, "counter")?)?
let btn = datastar.html.el("button")?
btn.attr(count.bind_attr())?
btn.text("+")
d.child(btn)
d.render()   // <div data-signals="{&quot;count&quot;:0,&quot;name&quot;:&quot;&quot;}" data-text="$count" …>
```

`Sig` methods: `expr()` (`"$count"`), `name()`, `text_attr()`, `show_attr()`, `bind_attr()`, `indicator_attr()`, `set(js_expr)`; `signals_from(value)` emits `data-signals` from any `@derive(std.Json)` struct.

Fail-fast contracts: `el(tag)` rejects non-lowercase/invalid tag names, `El.attr(attr)?` accepts one or more space-separated `name="value"` (or boolean `name`) attributes — so multi-attribute `compat` helpers pass — and rejects anything malformed or containing a raw `"`/`<`/`>` in a value, `Signals.sig(name, json)?` rejects invalid names, duplicate declarations, and defaults that are not valid JSON, and `Sig.set(expr)?` rejects an empty expression.

### Lint help for agents

`datastar.lint.PRO_ATTR` now names the compat helper to use, detects Pro actions inside expressions (`@clipboard(`, `@fit(`, `@intl(`), and every finding's JSON carries a `"help"` field. `datastar.lint.code_help(code)` explains one diagnostic (failure mode, fix, shim) and `datastar.lint.known_codes()` lists all 31 codes.

## Safe HTML/URL/Secret, Tier 0 Native HTML & BLAKE3 Assets (v0.8.0 → hardened in v0.8.1)

Zero new dependencies or capabilities (`deps: []`, `caps: []` preserved).

### `datastar.html` safety & Tier 0 helpers (`src/safe.blood`, `src/native.blood`)

- **Escaping & sealed wrappers:** `esc_html(s)` (clean fast-path, escapes `& < > " '` as `&#39;`), `escape_script_json(json)` (escapes `<`, `>`, `&`, `U+2028`, `U+2029`), `SafeHtml` (`escaped`, `raw_trusted`, `empty`, `join`, `as_str`, `into_str`), `SafeUrl` (`parse`, `local`, `or_fallback`, `as_str` — rejects `javascript:`, `vbscript:`, `data:`, protocol-relative `//`, `/\`, leading `\`, and control bytes), `is_safe_url`, `is_safe_data_image_url` (strict `;`/`,` delimiter after exact `data:image/*` MIME), `is_safe_attr_name`, `is_url_attr`, and `Secret<T>` (no `Show` or `std.Json`).
- **Safe `El` methods:** `El.kv`, `El.bool_attr`, `El.id`, `El.class`, `El.href`, `El.src`, `El.action`, `El.safe`, `El.to_safe_html` (existing `El.attr`/`El.raw` preserved).
- **Tier 0 native HTML attributes:** `popover_attr(.Auto|.Manual|.Hint)`, `popover_target_attrs(id, .Toggle|.Show|.Hide)`, `command_attrs(id, .ShowModal|.Close|.TogglePopover|.ShowPopover|.HidePopover)`, `dialog_closedby_attr(.Any|.CloseRequest|.None)`, and `details_group_attr(group)`.

### `datastar.assets` (`src/assets.blood`)

- Pure BLAKE3 fingerprinting using `std.hash.blake3`: `blake3_short`, `blake3_short_str`, `etag_for`, `etag_for_str`, `matches_etag` (`*`, comma lists, `W/`), `fingerprint_path`, `parse_fingerprinted_path`, `immutable_headers`, `datastar_js_hash`, `datastar_js_etag`.
- `AssetManifest`: `new`, `register_bytes`, `register_str`, `url`, `resolve` (valid hash → `is_immutable: true`; tampered hash → `.None` for `404`; canonical path → `is_immutable: false`), `rewrite_html_refs`, `rewrite_css_urls` (rewrites single-quoted, double-quoted, and unquoted CSS `url(...)` references).

### New `datastar.lint` rules

- `UNSAFE_URL_ATTR` (unsuppressible error): decodes ASCII HTML entities (`&#DEC;`, `&#xHEX;`, `&colon;`, `&tab;`, `&newline;`) before checking schemes; blocks `javascript:`, `vbscript:`, and non-image `data:` URLs while allowing exact `data:image/*` on `<img>` and `<link>`.
- `UNSAFE_SRCDOC` (unsuppressible error): blocks `srcdoc`.
- `ORPHAN_HTML_TARGET` (warning, full documents only): flags empty or missing `popovertarget` / `commandfor` target IDs.

### `bloodstream` (`pkg/stream`) — typed signal frames for Blood-to-Blood UIs

Workspace member for apps whose client is compiled from Blood (`pkg/ui.web`, Wasm) and whose server is Blood (`pkg/http`, SSE): one `@derive(std.Json)` struct on both ends, no attribute strings. It stays pure (`deps` only on `datastar`) and carries the protocol: `patch_signals`, `read_patch`, `encode_sse`; both fail fast with `WRONG_EVENT` for a non-`datastar-patch-signals` event.

The `http` attachment lives in a separate standalone package, `integrations/http` (`bloodstream-http`), so the root package keeps `deps: []`, `caps: []` and this workspace member stays pure. It maps `datastar.SseEvent` to `http.SseFrame` and publishes/subscribes through the real `http.SseHub` service: `frame`, `publish`, `publish_signals`, `publish_typed`, `join`, `send`, `join_with`, `leave`. `frame` refuses non-zero `retry_ms` (an `http.SseFrame` has no retry field) instead of dropping it silently.

`ui.web` wasm modules are zero-import by design (`pkg/ui/web/js/window.js` instantiates with `{}` and throws on any import), so no SSE client can live inside a `ui.web` app; the host JavaScript owns the transport and feeds events into the Blood client, where `bloodstream.read_patch<T>` turns each event into the typed state struct.

```blood
let ev = bloodstream.patch_signals(Counter { count: 3, label: "hi" }, datastar.PatchSignalsOptions {})
let back = bloodstream.read_patch<Counter>(ev)?
let sse = bloodstream.encode_sse(ev)?
```

The root package stays `deps: []`, `caps: []`; `pkg/stream` depends only on `datastar`. `integrations/http` is its own workspace (deps `datastar` at the matching release tag + `http`), checked and tested from its own directory with `blood check && blood test`.

## Performance & Fail-Fast Inputs (v0.5.0)

`blood bench` (workspace) guards the request path: `src/bench.blood` holds benchmarks for JS-bundle serving, SSE writer (text and structured), signals validation, attribute building, and HTML linting. Measured on this host (`--release`, ns/iter, lower is better):

| Benchmark | Before | After | Why |
| --- | ---: | ---: | --- |
| `datastar_js()` (35,673-byte bundle) | 1576 | 2.7 | bundle is one `pub const DATASTAR_JS: str` instead of ~25 `push_str` rebuilds per call |
| `read_signals_json` | 1933 | 805 | validated with a `std.json.Cursor` pass; the old path `std.json.format_pretty`-printed the payload just to test it |
| `try_patch_signals` | 2176 | 1551 | same cursor validation, single pass; valid JSON starting with `{` is an object |
| `patch_elements_sse_event` | 768 | 377 | structured-only helpers skip rendering the SSE text buffer they used to discard |
| `append/patch_elements_event` | 496 | 439 | single-line payloads no longer go through an intermediate builder; control-char scans short-circuit clean input |
| `lint_html` (sample fragment) | 10739 | 6751 | slice/lowercase fast paths copy less per tag and attribute |
| `attr_text` | 158 | 91 | attribute escape fast path returns the input when no `& " < >` byte is present |

Input fast paths (`ascii_lower`/`ascii_upper`, `url_decode`, `escape_js_single`, `esc_attr_val`, `one_line`, `strip_id_ctrl`, `push_prefixed_lines`, `has_html_id_attr`) scan first and return untouched input when nothing needs rewriting; `is_valid_json` / `is_json_object` expose the zero-allocation JSON validators.

Fail-fast additions so mistakes surface at the call site instead of as a silent no-op in the browser:

- `try_patch_elements` rejects `mode: .Remove` with a non-empty `elements` payload or `use_view_transition` (both were silently ignored), and rejects non-remove modes with whitespace-only `elements`.
- `execute_script` HTML-escapes attribute values; `try_execute_script` rejects invalid attribute names.
- `El.attr`, `Signals.sig`, `Sig.set`, and every expression-taking `compat` helper validate and fail with a coded `DatastarError` (new codes: `EMPTY_ELEMENTS`, `REMOVE_ELEMENTS_IGNORED`, `INVALID_ATTRIBUTE`, `EMPTY_ARGUMENT`, `DUPLICATE_SIGNAL`).

## Official SDK Parity (`starfederation/datastar/sdk/ADR.md`)

| Official ADR / `datastar-go` | `datastar.blood` |
| --- | --- |
| `EventType` (`datastar-patch-elements`, `datastar-patch-signals`) | `datastar.EventType` |
| `ElementPatchMode` (`outer`, `inner`, `replace`, `prepend`, `append`, `before`, `after`, `remove`) | `datastar.ElementPatchMode` + `.from_str()` |
| `Namespace` (`html`, `svg`, `mathml`) | `datastar.Namespace` + `.from_str()` |
| `ServerSentEventGenerator.send` (ADR order, `eventId`, omit default `retry: 1000`) | `SseWriter.send` |
| `PatchElements` (`selector`, `mode`, `useViewTransition`, `viewTransitionSelector`, `ns`, multiline) | `SseWriter.patch_elements`, `try_patch_elements`, `patch_elements_outer`, `patch_elements_inner`, `patch_elements_event` |
| `RemoveElements` / `RemoveElementByID` | `SseWriter.remove_elements`, `try_remove_elements`, `remove_element_by_id`, `remove_elements_event` |
| `PatchSignals` (`onlyIfMissing`, RFC 7386 JSON Merge Patch, multiline) | `SseWriter.patch_signals`, `try_patch_signals`, `patch_signals_if_missing`, `patch_signals_typed<T: std.Json>`, `patch_signals_event` |
| `RemoveSignals` (RFC 7386 `null`, supports dot-nested paths like `"two.alpha"`) | `SseWriter.remove_signals` |
| `ExecuteScript` (`autoRemove`, custom `attributes`, multiline) | `SseWriter.execute_script`, `try_execute_script`, `execute_script_event` |
| `ReadSignals` (`GET`/`DELETE`/`HEAD` query `datastar`, `POST`/`PUT`/`PATCH` body, strict JSON error) | `read_signals_raw`, `read_signals_json`, `read_signals<T: std.Json>` |
| `Datastar-Request: true` detection | `is_datastar_request_header` |
| Sugar (`Redirect`, `ReplaceURL`, `ConsoleLog`, `ConsoleError`, `DispatchCustomEvent`) | `SseWriter.redirect`, `replace_url`, `console_log`, `console_error`, `dispatch_custom_event` |
| Attribute helpers (`GetSSE`..`DeleteSSE`) + typed builders + CSP helper | `get_sse`..`delete_sse`, `attr_*`, `csp_nonce_attr` |
| Embedded JS client bundle (`datastar.js` v1.0.5) | `datastar_js()` + `script_headers()` |

## Tests

```sh
blood check && blood test && bandage --fail-on warn
(cd integrations/http && blood check && blood test)
```

Runs across the workspace: `src/datastar_tests.blood` (all **20 official Datastar SDK ADR golden conformance test vectors**, typed builders, strict `SseWriter.try_*` validators, `compat` shims, `html` builder, fail-fast validators, and a rendered page using every `compat` helper asserted lint-clean with `strict_pro: true`), `src/lint_tests.blood` (HTML/SSE/cross-reference rules, suppression policy, `PRO_ATTR` shim hints and `code_help`), and `pkg/stream/src/stream_tests.blood` (typed signal frames round-trip). `blood bench` runs `src/bench.blood`.

## License

MIT License — see [LICENSE](LICENSE). The embedded Datastar client bundle (`src/bundle.blood`) is MIT-licensed by Star Federation.
