# claude-statusline

[![tests](https://github.com/yanghaod2278827/claude-statusline/actions/workflows/tests.yml/badge.svg)](https://github.com/yanghaod2278827/claude-statusline/actions/workflows/tests.yml)

A single-file, zero-dependency status line for [Claude Code](https://claude.com/claude-code) that shows **what the current session is costing you** — live, in your own currency, at your provider's real rates.

Built for the case the other status lines don't cover: **Claude Code pointed at a third-party, Anthropic-compatible API** — DeepSeek, GLM, Kimi, OpenRouter, a self-hosted gateway.

<img src="docs/demo.svg" alt="claude-statusline" width="100%">

```
deepseek-flash │ ￥1.23 │ 余 ￥200.00 │ 16.9M tok · 40 轮 │ ctx 64K/1M ▋░░░░░░░░░ 6.4% │ hit 99% │ ≈533 tok/s │ ○ 平峰 │ claude-statusline 开源
```

Two hours into a long session, the question is **how much is this costing, and am I in the expensive hour?** On a third-party API the obvious shortcuts get that badly wrong — see [Where this fits](#where-this-fits).

## Features

- **Session cost** — either `$` straight from Claude Code's own accounting, or a **custom price table** for providers whose real rates differ (DeepSeek, regional resellers, self-hosted gateways).
- **Peak / off-peak pricing** — some providers charge double during business hours. The cost shown is what you'd actually be billed, request by request.
- **Public holidays** — days the provider bills off-peak regardless of weekday (DeepSeek excludes Chinese statutory holidays). Configurable date ranges, not a hardcoded calendar.
- **Correct token totals.** Claude Code writes one transcript line *per content block* (thinking / text / tool_use) for the same response, each repeating the full `usage` object. Counting lines inflates totals by ~2.4×. This counts `message.id` once.
- **Precise context usage** — shows the real context tokens (`total_input_tokens`) against the model's full window (`context_window_size`), with a 1/8-block bar so a 1M window doesn't look frozen at zero. Handles Claude Code 2.1.336+, where `used_percentage` is relative to the auto-compact window instead of the full window.
- **Cache hit ratio** — on many providers a cache-hit token costs 1/50 of a miss; a dropping ratio is an early warning.
- **Token rate** — a *perceived* speed (includes queueing and time-to-first-token), labelled `≈` so it isn't mistaken for raw decode throughput.
- **Account balance** for providers with a balance endpoint, mathematically extrapolated between polls so it moves with the cost counter instead of jumping every two minutes.
- **Fast** — the transcript is parsed incrementally (only new bytes), self-capped state, no network calls on the render path. Typical render is a few milliseconds even on a 70 MB transcript.

## Where this fits

The Claude Code status line ecosystem is crowded with good projects — [CCometixLine](https://github.com/Haleclipse/CCometixLine) (Rust, 30+ metrics, configurator, skins), [nilbuild/claude-statusline](https://github.com/nilbuild/claude-statusline), [rz1989s/claude-code-statusline](https://github.com/rz1989s/claude-code-statusline) and many more. They are built around **subscription quota**: the 5-hour and 7-day limits a Pro/Max plan imposes, plus themes and layout. If you drive Claude Code with an Anthropic subscription, use one of those.

This project targets the other setup, where that whole feature set is irrelevant:

| | Subscription (Claude Pro/Max) | Third-party API (this project) |
|:---|:---|:---|
| 5h / 7d quota | the main event | **doesn't exist** |
| `cost.total_cost_usd` | accurate | **wrong** — Claude Code prices unknown models with Claude's rates |
| Peak / off-peak billing | no | possibly 2x, provider-specific |

That second row is the reason this exists. On a real DeepSeek session the payload reported `$45.45`; the same transcript, priced at the provider's official sheet, came to `￥4.66` — off by ~69x. The big projects can't fix it: their model config carries a *name* and a *context window*, not a *price table* ([CCometixLine's `models.toml`](https://github.com/Haleclipse/CCometixLine), for instance, sets exactly those two fields). Here pricing is a first-class part of the configuration.

There are also narrower DeepSeek-specific status lines that predate this one and share some of its goals — see [docs/PRIOR_ART.md](docs/PRIOR_ART.md) for an honest, feature-by-feature comparison.

## Install

```bash
git clone https://github.com/yanghaod2278827/claude-statusline.git
cd claude-statusline
python3 install.py                        # generic: USD, straight from Claude Code
python3 install.py --provider deepseek    # + write the DeepSeek config
```

`install.py` backs up `~/.claude/settings.json`, sets the `statusLine` entry, and — with `--provider` — copies the example config to `~/.claude/statusline.json`. Restart Claude Code to see it.

Manual install: put this in `~/.claude/settings.json` (use absolute paths; JSON needs doubled backslashes on Windows):

```json
{
  "statusLine": {
    "type": "command",
    "command": "\"/usr/bin/python3\" -S -E \"/path/to/statusline.py\""
  }
}
```

`-S -E` skips site-packages and `PYTHON*` env vars: nothing here is imported, and startup stays cheap.

## Configure

Everything is optional. The script merges (in order) the first file it finds among:

1. `$CLAUDE_STATUSLINE_CONFIG`
2. `~/.claude/statusline.json`
3. `pricing.json` next to the script
4. built-in defaults

```json
{
  "currency": { "symbol": "￥", "code": "CNY" },
  "models": {
    "deepseek-flash": [0.02, 1.0, 4.0]
  },
  "peak": { "multiplier": 2.0, "weekdays_only": true, "windows": [[9, 12], [14, 18]],
            "holidays": ["2026-10-01..2026-10-07"] },
  "balance": { "url": "{base}/user/balance", "format": "deepseek", "ttl": 120, "retry": 120 },
  "labels": { "balance": "余", "turns": "轮", "peak": "◉ 高峰", "offpeak": "○ 平峰", "compact_hint": "slow {s}s -> /compact" },
  "show": { "session_name": true, "cache_hit": true, "balance": true, "token_rate": true, "compact_hint": true },
  "compact_hint": { "floor_tokens": 180000, "slow_seconds": 20, "window": 5, "min_out": 100, "max_out": 1000 },
  "rate_mode": "turn"
}
```

| Key | Meaning |
|:---|:---|
| `models` | `model id → [cache-hit, input, output]`, cost per **1M tokens**, off-peak. If the current model is listed, cost is computed from the transcript instead of trusting `cost.total_cost_usd`. Empty = passthrough mode. |
| `peak.multiplier` | Multiplier applied inside `windows` on weekdays (`weekdays_only: false` applies every day). |
| `peak.windows` | `[start_hour, end_hour)` pairs in **local time**, or in the zone given by `peak.utc_offset`. |
| `peak.utc_offset` | Hours east of UTC the windows are defined in — `8` for Beijing time. Use it when the provider bills in a fixed zone and your machine is elsewhere (otherwise a CI runner or an overseas laptop prices the wrong hours). Omit for local time. |
| `peak.holidays` | Date ranges billed off-peak all day, as `"YYYY-MM-DD"` or `"YYYY-MM-DD..YYYY-MM-DD"`. Malformed entries are skipped. This is data, not code — append each year's calendar when it's published. |
| `balance.url` | `{base}` expands to `ANTHROPIC_BASE_URL` minus its `/anthropic` tail. |
| `balance.format` | `"deepseek"` reads `balance_infos[0].total_balance`; `"path"` reads a dot path from `balance.path` (e.g. `"data.credits"`). |
| `balance.ttl` / `retry` | Seconds between refreshes / after a failure. Fetches happen in a detached child process, never on the render path. |
| `labels` | Any text, so you can run it in any language. `labels.compact_hint` accepts `{s}` for the median latency in seconds. |
| `show.compact_hint` | Show the speed-based compaction hint segment (default `true`). |
| `compact_hint` | Speed trigger: when the rolling median latency of the last `window` valid turns (output tokens in `[min_out, max_out]`) exceeds `slow_seconds` for two consecutive windows and context ≥ `floor_tokens`, append a red hint. The same rule is read by the optional `UserPromptSubmit` hook from `state.json`. |
| `rate_mode` | `turn` (last request) or `avg` (session mean; needs `cost.total_api_duration_ms`). |

### DeepSeek

```bash
cp examples/deepseek.json ~/.claude/statusline.json
```

The example bills CNY with the official off-peak rates and doubles them 09:00–12:00 and 14:00–18:00 on weekdays, skipping Chinese public holidays. Its `balance` block hits `/user/balance` using `ANTHROPIC_AUTH_TOKEN`, which Claude Code already exports.

Rates are CNY per 1M tokens, off-peak, verified against the official price sheet on 2026-10-30:

| model | cache hit | input | output |
|:---|---:|---:|---:|
| `deepseek-flash` | 0.02 | 1.0 | 4.0 |
| `deepseek-v4-pro` | 0.15 | 4.5 | 13.5 |

Beware of the `0.025 / 3 / 6` table that circulates online — it matches no official tier and under-prices v4-pro by 2–3x.

### Anything else

Map whatever `message.model` strings appear in your transcripts to rates:

```json
{ "models": { "glm-4.6": [0.0, 4.0, 16.0], "kimi-k2": [0.0, 4.0, 16.0] } }
```

Leave `balance` out if your provider has no balance endpoint — nothing else changes.

## Environment variables

| Variable | Effect |
|:---|:---|
| `CLAUDE_STATUSLINE_CONFIG` | Explicit config path (wins over everything). |
| `CLAUDE_STATUSLINE_HOME` | Where `state.json` / `balance.json` live. Default `~/.claude/statusline/`. |
| `CC_STATUS_WINDOW` | Force the reference window (e.g. `200000`) to compare scales. Overrides the payload's `context_window_size` and disables its percentage. |
| `CC_RATE_MODE` | `turn` or `avg`, overrides the config. |

## How the numbers work

**Deduplication.** For one API response Claude Code writes several transcript lines (one per content block), each with an identical `usage` object. Any tool that trusts line counts over-reports by roughly 2.4×. This keeps a set of `message.id`s and bills each once.

**Cost.** In custom mode, each request is priced individually at the rate in force when it was made — a turn that ran at 09:59 and one at 10:01 are billed differently, which is why the split is per request rather than per day.

**Balance.** A raw cached balance would sit still for up to `ttl` seconds while cost ticks up, which reads as "frozen". So the display is `cached_truth − (current_cost − cost_when_fetched)`, anchored per session and re-calibrated on every fetch. Concurrent sessions each keep their own anchor, and a transcript rebuild (compaction) doesn't break the arithmetic.

**Rate.** The transcript has no streaming timestamps — the content blocks of one response land within about a second of each other, so block-to-block deltas produce absurd figures. The only real interval available is *user/tool_result record → assistant record*. It includes queueing and time-to-first-token, hence the `≈` and the two sanity guards on samples.

**Speed.** State is appended incrementally (a stored byte offset), capped at the 8 most recent sessions, and written atomically (`os.replace`) because the status line is invoked concurrently and often.

**Context.** Since Claude Code 2.1.336, `context_window.used_percentage` counts against the auto-compact window (e.g. 500K) while `context_window_size` stays the model's full window (1M). Using `pct × window` as the absolute would therefore double the token count. The status line uses `total_input_tokens` for the absolute and divides by `context_window_size`; payloads without `total_input_tokens` keep the legacy calculation.

## Requirements

Python 3.8+. No third-party packages. Works on Linux, macOS, and Windows — including the Windows console-code-page trap, where a UTF-8 status line silently renders blank unless `sys.stdout` is reconfigured.

## Development

```bash
python3 tests/test_statusline.py   # 31 assertions, stdlib only
python3 docs/make_demo.py          # regenerates docs/demo.svg from a sample run
```

The tests cover message deduplication, peak multipliers, weekend and public-holiday handling, token rate, compact vs pretty-printed transcripts, context math (including the 2.1.336+ auto-compact-window payload), the speed-based compaction hint (state ring, trigger, silence guards), the five balance-extrapolation edge cases, and "never print a traceback into the status line".

## License

MIT — see [LICENSE](LICENSE).
