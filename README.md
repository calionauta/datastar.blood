# datastar.blood

A minimal, zero-dependency, pure-Blood (`deps: []`, `caps: []`) **Datastar v1 SDK** conforming 1:1 to [`starfederation/datastar/sdk/ADR.md`](https://github.com/starfederation/datastar/blob/develop/sdk/ADR.md). Sans-I/O by design, with the MIT **Datastar v1.0.5** bundle (`35,673` bytes) and its BLAKE3 hash/ETag embedded as compile-time constants.

Write plain HTML in loops directly into a `std.bytes.Bytes` buffer (matching Blood's `http.Exchange.pull`, `http.ResponseWriter`, `html.escape_*_into`, and `std.json`) or stream straight into an immediate-mode `ElementsFrame` — no DOM tree builder, no wrapper object, no double-buffering.

## Installation

```sh
blood pkg add github:calionauta/datastar.blood@v0.13.1 --name datastar --path pkg/datastar
blood pkg lock
```

Or in `package.blood`:

```blood
Dep {
    name: "datastar"
    source: .Git { url: "https://github.com/calionauta/datastar.blood.git", tag: "v0.13.1", path: "pkg/datastar" }
    caps: []
}
```

## Quickstart

```blood
@derive(std.Json)
struct CounterSignals {
    count: i64,
}

fn serve_js() -> http.Response {
    http.Response.text(200, datastar.DATASTAR_JS)
        .with_content_type("application/javascript; charset=utf-8")
        .with_header("Cache-Control", "public, max-age=3600")
        .with_header("ETag", datastar.DATASTAR_JS_ETAG)
}

fn handle_increment(method: str, query: [u8], body: [u8]) -> http.Response {
    let sig = try { datastar.read_signals<CounterSignals>(method, query, body)? } catch {
        e => return http.Response.text(400, e.format())
    }
    let next = sig.count + 1
    let buf = std.bytes.Bytes.new()
    datastar.patch_elements(mut buf, "<div id=\"counter\">$next</div>")
    datastar.patch_signals_typed(mut buf, CounterSignals { count: next })
    http.Response.bytes(200, buf.into_vec())
        .with_content_type(datastar.SSE_CONTENT_TYPE)
        .with_header("Cache-Control", datastar.CACHE_CONTROL_NO_CACHE)
        .with_header("Connection", datastar.CONNECTION_KEEP_ALIVE)
}
```

Pass `req.query()` and `req.body_bytes()` directly into `read_signals*` / `query_param` with zero copy on `POST`/`PUT`/`PATCH` (and `str` auto-borrows to `[u8]` too). For single-event wire responses, skip the buffer entirely: `datastar.patch_elements_str("<div id=\"counter\">$next</div>")`.

For immediate-mode streaming straight into an HTTP server response buffer (such as `http.Exchange.pull(_meta, _flight, mut out: std.bytes.Bytes)`) with zero intermediate HTML string:

```blood
fn render_rows(mut out: std.bytes.Bytes, rows: Vec<str>) fails { datastar.DatastarError } {
    let f = datastar.begin_patch_elements(mut out, selector: "#rows", mode: .Inner)
    errdefer f.abort()
    for row in rows {
        f.push(mut out, "<li>")
        f.push_escaped(mut out, row) // accepts str or [u8] directly
        f.push(mut out, "</li>")
    }
    f.finish(mut out)
}
```

For strict CSP without `'unsafe-eval'`, add `datastar.csp_nonce_attr(nonce)` (or `try_csp_nonce_attr(nonce)`) to your `<html>` tag.

## Core API — Two-Layer SSE + Immediate-Mode `ElementsFrame`

Every layer shares zero-copy `[u8]` SIMD helpers (`std.bytes.find_byte*`, `std.bytes.find_stop_nibble`), writes `push_bytes` straight into `std.bytes.Bytes` without re-validating UTF-8, uses defaulted `options = ...` parameters supporting Blood struct labels (`selector: "#slot", mode: .Inner`, `only_if_missing: true`), and runs pure validators (`validate_patch_elements`, `validate_patch_signals`, `validate_execute_script`):

1. **Direct `std.bytes.Bytes` writers (zero wrapper, composes with `http.Exchange.pull`, `html.Buffer.as_bytes()`, and `std.json`):**
   `send`, `patch_elements`, `remove_elements`, `remove_element_by_id`, `patch_signals`, `patch_signals_typed<T>` (256-byte stack fast path), `remove_signals` (borrowed `[str]` slices + `std.json.push_str_bytes`), `execute_script`, `retry_ms`, plus zero-alloc sugar helpers (`redirect`, `redirect_local`, `try_redirect_local`, `replace_url`, `console_log`, `console_error`, `dispatch_custom_event`) and fail-fast `try_*` variants. All payload writers and validators (`patch_elements*`, `patch_signals*`, `execute_script*`, `validate_*`, `root_tag_id`, `dispatch_custom_event`) accept `[u8]` or `str` directly.
2. **Stateless value builders:**
   - Complete SSE wire text (`-> str`): `*_str`, `try_*_str`, `patch_signals_typed_str<T>`, `remove_signals_str` (pre-sized single allocation).
   - Framework-agnostic `SseEvent { event, id, retry_ms, data }` (for `Vec.push(...)`, `http.SseHub`, or streaming brokers): `*_event`, `try_*_event`, `patch_signals_typed_event<T>`, `remove_signals_event`, `ev.write(mut buf)` (flush directly into `std.bytes.Bytes`), and `ev.to_str()` matching `*_str` byte-for-byte.
3. **Immediate-mode `linear struct ElementsFrame`:**
   `begin_patch_elements(mut buf, ...)` (wire SSE) and `begin_patch_elements_data(mut buf, ...)` (data-only for `SseEvent.data`) return a linear frame token guaranteeing every opened frame ends with `.finish(mut buf)` or `.abort()` (with `errdefer f.abort()`). `.push` and `.push_escaped` accept `[u8]` or `str` directly with inline short-chunk scanning and `SpareWriter` fast paths; `.push` splits `\r\n`, `\n`, and `\r` across chunk boundaries (WHATWG EventSource compliant); `.push_escaped` HTML-escapes and SSE-frames in a single pass; `.push_u64` / `.push_i64` stream integers directly without allocating; `mode: .Remove` suppresses chunk output.

### Signals, Validation & `@derive(datastar.Signals)`

- `read_signals_raw`, `read_signals_json`, `read_signals<T: std.Json>` (accept `[u8]` or `str`; `GET`/`DELETE`/`HEAD` query param `datastar` via linear SIMD scan in `query_param`, `POST`/`PUT`/`PATCH` decoded directly via `std.json.decode_bytes<T>` with zero intermediate `str` copy).
- `is_valid_json`, `is_json_object` (zero-copy `std.json.Cursor` validators over `[u8]` or `str` without redundant kind peeks).
- `is_datastar_request_header` (zero-alloc case-insensitive check for `Datastar-Request: true`).
- `signals_from<T: std.Json>` / `signals_if_missing_from<T: std.Json>` emit `data-signals` / `data-signals__ifmissing` directly from a typed struct using a 256-byte stack fast path.
- `@derive(datastar.Signals)` generates a companion `TypeName.Signals` struct holding one `datastar.SignalName` field per struct field, with both `TypeName.Signals.new()` (zero-arg) and `TypeName.Signals.of(value)` (`refs.count.as_str()`, `refs.count.ref_expr()`), turning mistyped signal names into compile errors.
- Validated primitives: `Selector`, `ElementId`, `SignalName` (zero-alloc byte pass), `is_html_attr_name`.
- Plain HTML helpers: `esc_html`, `esc_attr_val`, `escape_js_single`, `is_local_path`, `get_sse`..`delete_sse`, `csp_nonce_attr`, `try_csp_nonce_attr`, `sse_headers`, `sse_headers_no_transform`, `script_headers`.
- Structured `DatastarError` (`kind`, `code`, `message`, `fix`, `.format()`), formatted as:
  `[ERROR] PATCH_ELEMENTS_NO_TARGET: ... | fix: ...`

### Security Hardening

- **Script breakout escaping:** `execute_script`, `dispatch_custom_event` (`detail_json`), and all JS sugar helpers (`redirect`, `redirect_local`, `replace_url`, `console_log`, `console_error`) escape `</` → `<\/` in a single pass; `dispatch_custom_event` also SSE-frames newlines in `detail_json`; script attributes are HTML-escaped.
- **SSE line-injection sanitization:** `selector`, `view_transition_selector`, and `event_id` strip/flatten `\r`, `\n`, and `\0` directly into the output buffer via SIMD `find_byte3`.
- **Same-origin redirects:** `is_local_path`, `redirect_local` (falls back to `/`), and `try_redirect_local` (fails with `INVALID_REDIRECT`).
- **Root-only ID check:** `root_tag_id(html)` accepts `[u8]` and stops at the root opening tag so child IDs cannot false-positive in `validate_patch_elements`.
- **Compression-safe headers:** `CACHE_CONTROL_NO_CACHE_NO_TRANSFORM` and `sse_headers_no_transform()`.

## Benchmarks (`-O3`)

Measured on this Linux `x86_64` host (`blood 0.0.28`, `blood bench --samples 30`, median ns/iter, lower is better):

| Benchmark | v0.12.0 | v0.12.1 | Change |
| --- | ---: | ---: | --- |
| `bench_patch_elements_str` (pre-sized single alloc) | 166.2 | 86.62 | **1.92× faster** (`-48%`) |
| `bench_table100_immediate_frame` (100×5 `ElementsFrame`) | 116,703 | 83,790 | **1.39× faster** (`-28%`, `1.1 MiB`) |
| `bench_patch_elements_loop100` (`~66 ns/event`) | 8,130.3 | 6,606.2 | **1.23× faster** (`-19%`) |
| `bench_table100_buffered` (100×5 HTML + escape) | 116,817 | 97,434 | **1.20× faster** (`-17%`, `1.2 MiB`) |
| `bench_execute_script` (coalesced wire header) | 292.6 | 247.7 | **1.18× faster** (`-15%`) |
| `bench_patch_elements_event` (pre-sized `Bytes`) | 99.65 | 85.66 | **1.16× faster** (`-14%`) |
| `bench_patch_elements` (direct `Bytes`) | 160.2 | 146.1 | **1.10× faster** (`-9%`) |
| `bench_esc_html` (hybrid + `SpareWriter`) | 20.43 | 19.21 | **1.06× faster** (`-6%`) |
| `bench_remove_signals` (`std.json.push_str_bytes`) | 311.9 | 296.4 | **1.05× faster** (`-5%`) |
| `bench_read_signals_json` (direct `skip_value`) | 734.1 | 725.5 | `1.01×` (`-1%`) |
| `bench_try_patch_signals` (zero-alloc trim) | 913.5 | 903.0 | `1.01×` (`-1%`) |
| `bench_read_signals_typed_post_bytes` (zero-copy `[u8]`) | 70.47 | 69.82 | unchanged |
| `bench_query_param` (direct `Bytes.with_capacity`) | 252.6 | 261.1 | unchanged (`239.8 ns` solo, `--samples 40`) |
| `bench_datastar_js` (`pub const`) | 1.96 | 1.93 | `~2 ns` |
| `bench_datastar_js_etag` (`pub const`) | 1.97 | 2.08 | `~2 ns` |
| `bench_patch_signals_typed` (stack 256B fast path) | — | 187.1 | `p95 207.1 ns` |
| `bench_signals_from` (stack 256B fast path) | — | 343.2 | `p95 426.0 ns` |
| `bench_try_patch_elements_4kb` (zero-alloc validate) | — | 472.8 | `p95 500.1 ns` |

*(On `bench_table100_*`, `ElementsFrame` removes the intermediate HTML allocation, runs ~14% faster than buffered, and uses ~0.1 MiB less peak RSS: `1.1 MiB` vs `1.2 MiB`.)*

## Official SDK Parity (`starfederation/datastar/sdk/ADR.md`)

| Official ADR / `datastar-go` | `datastar.blood` |
| --- | --- |
| `EventType` (`datastar-patch-elements`, `datastar-patch-signals`) | `EventType` |
| `ElementPatchMode` (`outer`..`remove`) | `ElementPatchMode` + `.from_str()` |
| `Namespace` (`html`, `svg`, `mathml`) | `Namespace` + `.from_str()` |
| `ServerSentEventGenerator.send` (ADR order, omit default `retry: 1000`) | `send` |
| `PatchElements` (`selector`, `mode`, `useViewTransition`, `viewTransitionSelector`, `ns`, multiline) | `patch_elements`, `patch_elements_str`, `patch_elements_event`, `begin_patch_elements*` (+ `try_*`) |
| `RemoveElements` / `RemoveElementByID` | `remove_elements`, `remove_element_by_id`, `remove_elements_str`, `remove_elements_event` (+ `try_*`) |
| `PatchSignals` (`onlyIfMissing`, RFC 7386 JSON Merge Patch, multiline) | `patch_signals`, `patch_signals_str`, `patch_signals_event`, `*_typed<T>` (+ `try_*`) |
| `RemoveSignals` (RFC 7386 `null`, nested dotpaths) | `remove_signals`, `remove_signals_str`, `remove_signals_event` |
| `ExecuteScript` (`autoRemove`, custom `attributes`, multiline) | `execute_script`, `execute_script_str`, `execute_script_event` (+ `try_*`) |
| `ReadSignals` (`GET`/`DELETE`/`HEAD` query `datastar`, `POST`/`PUT`/`PATCH` body) | `read_signals_raw`, `read_signals_json`, `read_signals<T: std.Json>` |
| `Datastar-Request: true` detection | `is_datastar_request_header` |
| Sugar (`Redirect`, `ReplaceURL`, `ConsoleLog`, `ConsoleError`, `DispatchCustomEvent`) | `redirect`, `redirect_local`, `try_redirect_local`, `replace_url`, `console_log`, `console_error`, `dispatch_custom_event` |
| Action helpers (`GetSSE`..`DeleteSSE`) + CSP nonce | `get_sse`..`delete_sse`, `csp_nonce_attr`, `try_csp_nonce_attr` |
| Embedded JS client bundle (`datastar.js` v1.0.5) | `DATASTAR_JS`, `datastar_js()`, `DATASTAR_JS_HASH`, `DATASTAR_JS_ETAG`, `script_headers()` |

### Optional Server-Side Brotli Compression (Blood `0.0.26+`)

`pkg/datastar` stays strictly `deps: []`, `caps: []`. On the HTTP server side, pair buffered responses with Blood's official `pkg/brotli` (`source: .Blood`, `caps: []`) — for example when serving `DATASTAR_JS` or compressed HTML/SSE payloads:

```blood
// In your HTTP server package (not pkg/datastar):
let compressed = brotli.compress_with(
    datastar.DATASTAR_JS,
    brotli.EncodeOptions { quality: 5, window_log: 22 },
)?
// Return with Content-Encoding: br, Vary: Accept-Encoding, and ETag: datastar.DATASTAR_JS_ETAG
```

## Optional Workspace Packages & Companion Repos

The core SDK (`pkg/datastar`) stays minimal (`2,443` lines of non-test/non-bundle/non-bench code, `147` top-level `pub` declarations). Optional tooling lives separately so production builds only compile what they use:

- **[`pkg/lint`](pkg/lint/README.md) (`datastar.lint`)** — test-time HTML/SSE/cross-reference linter (32 rules, suppression policy, JSON + agent help). Add to `test_deps` with `--path pkg/lint --test` for zero production compile cost.
- **[`pkg/html`](pkg/html/README.md) (`datastar.html`)** — optional bridge to Blood's official `html` package (`deps: [datastar, html]`, `caps: []`) providing sealed `html.Js` action/signal helpers for `html.strict"""..."""?` plus zero-copy `html.Html`/`html.Buffer` SSE writers.
- **[`pkg/sugar`](pkg/sugar/README.md) (`datastar.sugar`)** — optional ADR "Sugar Extensions" emitting standard `data-init`/`data-effect`/Web API patterns for the MIT bundle. For first-class reactive attributes with full semantics, consider supporting Star Federation with [Datastar Pro](https://data-star.dev/pro).
- **[`calionauta/web.blood`](https://github.com/calionauta/web.blood)** — zero-dep bridge package (`v0.3.2`) providing only `web.assets` (in-memory BLAKE3 `AssetManifest`, HTML/CSS asset rewriters, and standalone ETag matching). Use Blood's official `html` package (`source: .Blood`, `caps: []`) for escaping/URLs/templates, and `std.Redacted<T>` (or `std.crypto.Secret<T>`) for secrets.
- **[`calionauta/live.blood`](https://github.com/calionauta/live.blood)** — Blood-to-Blood typed full-snapshot live state over SSE for `ui.web` Wasm clients (`js/live.js`).

## Tests

```sh
blood check && blood test && blood lint && bandage --fail-on warn
```

Covers all **20 official Datastar SDK ADR golden conformance vectors**, direct `std.bytes.Bytes` writers (including a 100-item plain HTML loop and Layer 1 `try_*` validators), unified `[u8]` payload writers/validators, `SseEvent.write(mut buf)` / `SseEvent.to_str()` byte-for-byte parity (including manual sanitization), immediate-mode `ElementsFrame` across raw `[u8]` slices, short/medium/long (`>1024 B`) chunks, UTF-8 multibyte text, and every split index (`\r\n`, standalone `\r`, leading/trailing `\n`, empty chunks, `mode: .Remove`, `push_escaped`, `push_u64`/`push_i64`, `std.Box` boxing/unboxing, and `errdefer f.abort()`), zero-copy `[u8]` inbound `query_param` / JSON validators / `read_signals*`, stack (`<=256 B`) and heap (`>256 B`) paths for `patch_signals_typed` / `signals_from`, `std.json.push_str_bytes` key escaping, script-breakout/newline guards on all JS sugar helpers, zero-alloc `SignalName.parse` edge cases, precomputed BLAKE3 constants, `@derive(datastar.Signals)` (`.new()` and `.of()`), `pkg/lint` rules (including `html.Url.parse` guidance and non-ASCII UTF-8 / control characters in `findings_to_json`), and `pkg/sugar` lint-clean output under `strict_pro: true`.

## License

MIT License — see [LICENSE](LICENSE). The embedded Datastar client bundle (`pkg/datastar/src/bundle.blood`, `datastar.js` v1.0.5) is MIT-licensed by Star Federation.
