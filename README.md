# datastar.blood

A zero-dependency, pure-Blood (`caps: []`, `deps: []`) **Datastar v1 SDK** conforming 1:1 to the official [`starfederation/datastar/sdk/ADR.md`](https://github.com/starfederation/datastar/blob/develop/sdk/ADR.md) specification, with the official **Datastar v1.0.5** client bundle (`35,673` bytes) embedded directly inside the library.

## Installation

```sh
blood pkg add github:calionauta/datastar.blood@v0.1.0 --name datastar
blood pkg lock
```

Or in `package.blood`:

```blood
Dep {
    name: "datastar"
    source: .Git { url: "https://github.com/calionauta/datastar.blood.git", tag: "v0.1.0" }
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
        e => return http.Response.text(400, e.message)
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

## Official SDK Parity (`starfederation/datastar/sdk/ADR.md`)

| Official ADR / `datastar-go` | `datastar.blood` |
| --- | --- |
| `EventType` (`datastar-patch-elements`, `datastar-patch-signals`) | `datastar.EventType` |
| `ElementPatchMode` (`outer`, `inner`, `replace`, `prepend`, `append`, `before`, `after`, `remove`) | `datastar.ElementPatchMode` + `.from_str()` |
| `Namespace` (`html`, `svg`, `mathml`) | `datastar.Namespace` + `.from_str()` |
| `ServerSentEventGenerator.send` (ADR order, `eventId`, omit default `retry: 1000`) | `SseWriter.send` |
| `PatchElements` (`selector`, `mode`, `useViewTransition`, `viewTransitionSelector`, `ns`, multiline) | `SseWriter.patch_elements`, `patch_elements_outer`, `patch_elements_inner`, `patch_elements_event` |
| `RemoveElements` / `RemoveElementByID` | `SseWriter.remove_elements`, `remove_element_by_id`, `remove_elements_event` |
| `PatchSignals` (`onlyIfMissing`, RFC 7386 JSON Merge Patch, multiline) | `SseWriter.patch_signals`, `patch_signals_if_missing`, `patch_signals_typed<T: std.Json>`, `patch_signals_event` |
| `RemoveSignals` (RFC 7386 `null`, supports dot-nested paths like `"two.alpha"`) | `SseWriter.remove_signals` |
| `ExecuteScript` (`autoRemove`, custom `attributes`, multiline) | `SseWriter.execute_script`, `execute_script_event` |
| `ReadSignals` (`GET`/`DELETE`/`HEAD` query `datastar`, `POST`/`PUT`/`PATCH` body, strict JSON error) | `read_signals_raw`, `read_signals_json`, `read_signals<T: std.Json>` |
| `Datastar-Request: true` detection | `is_datastar_request_header` |
| Sugar (`Redirect`, `ReplaceURL`, `ConsoleLog`, `ConsoleError`, `DispatchCustomEvent`) | `SseWriter.redirect`, `replace_url`, `console_log`, `console_error`, `dispatch_custom_event` |
| Attribute helpers (`GetSSE`..`DeleteSSE`) + CSP helper | `get_sse`, `post_sse`, `put_sse`, `patch_sse`, `delete_sse`, `csp_nonce_attr` |
| Embedded JS client bundle (`datastar.js` v1.0.5) | `datastar_js()` + `script_headers()` |

## Tests

```sh
blood check && blood test
```

All **20 official Datastar SDK ADR golden conformance test vectors** pass byte-for-byte inside `src/datastar_tests.blood` (`7/7` test groups passing), along with typed `std.Json` decoding, error validation, sugar helpers, and bundle byte-length integrity (`35,673` bytes).

## License

MIT License — see [LICENSE](LICENSE). The embedded Datastar client bundle (`src/bundle.blood`) is MIT-licensed by Star Federation.
