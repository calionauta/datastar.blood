# bloodstream-http

Standalone package attaching [`datastar.blood`](../..) SSE events to Blood's
[`pkg/http`](https://github.com/anomalyco/blood) `http.SseHub` service. It lives
outside the root workspace on purpose: the root `datastar` package keeps
`deps: []`, `caps: []`, and workspace root grants are bounded by that root
ceiling, so an `http` dependency with capabilities needs its own package root.

```blood
let ev = bloodstream.patch_signals(Counter { count: 3 }, datastar.PatchSignalsOptions {})
let n = bloodstream.http.publish("counter", ev)?      // needs { http.SseHub }
```

API: `frame`, `publish`, `publish_signals`, `publish_typed`, `join`, `send`,
`join_with`, `leave`. `frame` refuses a non-zero `retry_ms` because
`http.SseFrame` has no retry field.

`ui.web` wasm modules are zero-import by design, so the browser transport stays
in host JavaScript; the Blood client decodes each event with
`bloodstream.read_patch<T>` from `pkg/stream`.

```sh
blood pkg lock
blood check && blood test
```
