# Template area (`src/`)

The Liquid template that TRMNL renders. **`full.liquid` is a generated file** (do not edit it): `full.liquid.template` is the hand-edited shell, and `bun run build` inlines the `src/lib` helpers into it. Its JS parses the polled JSON and builds the weekly time-grid DOM. `half_horizontal.liquid`, `half_vertical.liquid`, and `quadrant.liquid` are "full view only" stubs (see ADR 0003). `settings.yml` and `form_fields.yml` are the plugin config. The middleware that feeds the template has its own area doc in `src/middleware/AGENTS.md`.

Repo-wide conventions, the ADR index, and the Git workflow live in the root `AGENTS.md`; this file holds only what is specific to the template.

## Pure helpers: single source in `src/lib/`, inlined by the build

`src/lib/*.js` is the only hand-edited copy of the pure helpers and the tested source of truth. `build.mjs` (run `bun run build`) inlines them into the committed `full.liquid` at the `@generated:helpers` marker in `full.liquid.template`. There is no second copy to keep in sync; the drift test enforces it (ADR 0006).

| `src/lib/` module | Functions | Inlined into |
|---|---|---|
| `eventLayout.js` | `toMin`, `layoutOverlaps` | `full.liquid` |
| `dateLabels.js` | `dayInfo`, `calKey` | `full.liquid` |
| `ignoredEvents.js` | `compileIgnoredPhrases`, `isIgnoredEvent` | `full.liquid` |
| `jsonRecovery.js` | `sanitizeJson`, `parseLiquid`, `hasCalData`, `isFailedPollingSlot`, `isEmptyPollingSlot`, `deepParse` | `full.liquid` |
| `diagnosticSeverity.js` | `allDiagnosticsAreTransient` | `full.liquid` |
| `weatherIcon.js` | `wIcon` | `full.liquid` |
| `middleware.js` | `cleanText`, `cacheKey`, `forecastUrl` | `src/middleware/calendar_weather_proxy.gs` |

`isIgnoredEvent` takes its compiled-phrases array as a parameter so the module is pure. The build emits it as `isIgnoredEventPure` plus a wrapper `isIgnoredEvent(ev)` that binds `IGNORED_PHRASES`, so the template's call sites are unchanged. (`cleanText` gets the same treatment in the `.gs`; see `src/middleware/AGENTS.md`.)

## Gotchas

- **`full.liquid` is generated; never edit it directly (critical).** Edit `src/lib/*.js` (and its `*.test.js`) or `full.liquid.template`, then run `bun run build`. The drift test (`src/lib/generated.test.js`) fails CI if the committed `full.liquid` is stale or hand-edited. See ADR 0006.
- **Every `{{ IDX_n }}` injection needs the script-breakout guard (critical).** The polled values go inside backticks inside the one `<script>` block, and Liquid's `json` filter does not escape `<`. Each injection point therefore carries `| replace: '<', '\u003c' | replace: '`', '\u0060' | replace: '${', '\u0024{'`. Without it an HTML error page containing `</script>` ends the script element and the whole screen renders as garbled text. The escaping must stay in Liquid: the HTML parser acts before any JavaScript runs, so no `src/lib` helper can repair it. `src/lib/scriptInjectionGuard.test.js` fails CI if an injection point loses the chain, reverses or reorders it, or a seventh point appears without it. It reads every replacement out of the template, so it cannot pass while the real chain is wrong.
- **Every `{{ IDX_n }}` injection sits inside a `String.raw` literal (critical).** A plain template literal decodes the JSON escapes before `JSON.parse` runs: `\"` becomes a bare `"` and `\\` becomes one backslash. One double quote in an event title then breaks the whole calendar ("Calendar: bad data received"). `String.raw` keeps the text byte for byte, and `JSON.parse` decodes the `\u003c`, `\u0060` and `\u0024` escapes itself. This works because the three characters can occur only inside JSON strings. `src/lib/scriptInjectionGuard.test.js` fails CI if an injection point loses `String.raw`.
- **Never write a script end tag anywhere inside the `<script>` block (critical).** Not in a comment, not in a string. The HTML parser ends the script element at the first `<` `/script` sequence and ignores the JavaScript context, so the rest of the file renders as page text. This shipped once, in the comment that explains the escape chain, and it broke every screen. Write "a script end tag" in prose instead. `src/lib/scriptInjectionGuard.test.js` counts the sequence in `full.liquid.template` and in the generated `full.liquid`, so an inlined `src/lib` comment cannot smuggle one in either.
- **The guard covers the polled `IDX_n` values only.** The settings-derived injections are a known gap, above all `ignored_phrases`, which a user could break with a backtick or `</script>` in their own plugin settings. The same chain does not work there: `ignored_phrases` is plain text, not JSON, so no `JSON.parse` would decode `\u003c` back into `<`.
- **The helper block lives at the `@generated:helpers` marker in `full.liquid.template`.** Everything outside the marker (config, parse flow, DOM building, the `IGNORED_PHRASES` compile call, non-pure helpers like `esc`/`deepParseWeather`) is authored in the template.
- TRMNL framework wraps content in `.screen > .view > .layout` divs that add padding. Override with `padding: 0 !important`.
- `.layout--row` needs explicit `height: 480px !important` or the flex layout collapses.
- `width: 100%` works for width but `height: 100%` does not propagate. Use `height: 480px` explicitly.
- trmnlp's Liquid `json` filter outputs Ruby hash syntax (`=>` instead of `:`). Use `str.replace(/ => /g, ': ')` before JSON.parse (this is what `parseLiquid` does).
- Only use hex colors #000, #555, #AAA, #fff. Everything else gets Floyd-Steinberg dithered on 2-bit displays (see ADR 0004).
- The `calname` field contains email addresses, not display names. Use `calendar_names` map from the API response.
- In `form_fields.yml` the default key is `default`, not `default_value`. TRMNL silently ignores unknown keys, so a wrong key means no default is applied.
- Editing `full.liquid` only reaches the device after you paste it into the TRMNL markup editor and Force Refresh; the repo file is not deployed automatically.
