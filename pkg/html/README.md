# datastar.html

Optional bridge between `datastar` and Blood's official first-party `html` package (`deps: [datastar, html]`, `caps: []`). Ships as a separate workspace subpackage so `pkg/datastar` remains strictly zero-dependency (`deps: []`, `caps: []`).

## Why

Blood's `pkg/html` (`html.strict"""..."""?`) intentionally classifies `data-on:*` attributes as `JsExpr` and rejects raw `str` interpolations with `Error.DisallowedHole`. `datastar.html` produces sealed `html.Js` values with automatic `datastar.escape_js_single` escaping, `html.Url.parse` scheme validation, and validated `SignalName` references, plus zero-copy SSE writers for `html.Html` and `html.Buffer`.

## Installation

```sh
blood pkg add github:calionauta/datastar.blood@<tag-or-rev> --name datastar.html --path pkg/html
blood pkg lock
```

## API

### Fetch actions (`-> html.Js`)

- Infallible (fail closed to `void 0` on blank/unsafe URLs or invalid options): `get`, `post`, `put`, `patch`, `delete`
- Strict fallible (`fails { datastar.DatastarError }`): `try_get`, `try_post`, `try_put`, `try_patch`, `try_delete`
- Defaulted `ActionOptions`: `content_type` (`"form"` | `"json"`), `filter_signals_include`, `filter_signals_exclude`, `open_when_hidden`, `request_cancellation` (`"auto"` | `"cleanup"` | `"disabled"`).

### Signal expressions (`-> html.Js`)

- `set_signal_str(sig, value)`, `toggle_signal_str(sig, value)`, `set_signal_expr(sig, js_rhs)` (over validated `datastar.SignalName`)
- Fallible string-name helpers: `try_set_signal_str`, `try_toggle_signal_str`, `try_set_signal_expr`

### SSE bridges (`std.bytes.Bytes`)

- `patch_elements(mut buf, fragment: html.Html, options = ...)`
- `try_patch_elements(mut buf, fragment: html.Html, options = ...)`
- `patch_buffer(mut buf, fragment: html.Buffer, options = ...)`

## License

MIT License — see root [LICENSE](../../LICENSE).
