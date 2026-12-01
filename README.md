# gatewayz-statusline

Live token and spend tracker for [Claude Code](https://claude.com/claude-code) sessions running on [Gatewayz](https://gatewayz.ai):

```
Gatewayz · moonshot/kimi-k2.6 · ↑182k ↓9.4k tok · $0.43 this session · $12.30 left
```

- **Tokens:** summed from the session transcript. Sent (`↑`) includes cache reads and writes. Each response is counted once.
- **This session:** what Gatewayz actually billed.
  - **Exact** when the session sends an `x-gatewayz-tag` header. The script reads it from `GET /v1/usage?tag=…`.
  - **Approximate (`~`)** otherwise: your credits at session start minus your credits now. Other sessions using the same key are included in that number.
- **Left:** your credit balance, from `GET /user/balance`.
- **Cap:** when the key has a dollar spending cap, what it has spent this period and the limit, e.g. `cap $3.20/$20.00 mo` (`⛔` once it's reached).

**Outside Gatewayz** (plain `claude` on a claude.ai Pro/Max plan, no Gatewayz key in the environment) the line shows your plan's usage limits instead, from the `rate_limits` Claude Code passes to status lines:

```
Claude · Opus 5.5 · ↑1.2M ↓40k tok · 5h 34% (resets 15:10) · week 12%
```

They appear after the session's first reply. So one status line works for both kinds of session.

Claude Code's own cost display uses Anthropic list prices. Those are wrong for every non-Claude model on Gatewayz, so this script never shows that number.

It needs nothing beyond Python 3.9+ (standard library only). Network calls are cached for 30 s and time out after 3 s. If anything fails, that part of the line is dropped and the status line keeps working. Your API key is read from the environment and is never printed or written to disk.

## Install

**As a Claude Code plugin** (recommended):

```
/plugin install gatewayz-statusline --marketplace Alpaca-Network/gatewayz-statusline
```

Then run `/gatewayz-statusline:setup`. Plugins can't set the status line themselves, so this skill does it for you. It copies the script to `~/.gatewayz/bin/` and shows the `statusLine` entry it wants to add to `~/.claude/settings.json`. Nothing changes until you approve.

On Claude Code before 2.1.275, run `/plugin marketplace add Alpaca-Network/gatewayz-statusline` first, then `/plugin install gatewayz-statusline@gatewayz`.

**By hand:**

```bash
git clone https://github.com/Alpaca-Network/gatewayz-statusline ~/.gatewayz/gatewayz-statusline
```

Then add this to `~/.claude/settings.json`, or pass it to a single session with `claude --settings '…'`:

```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.gatewayz/gatewayz-statusline/bin/gatewayz-statusline"
  }
}
```

The script uses the same environment as your Gatewayz session:

| Variable | Use |
|---|---|
| `ANTHROPIC_AUTH_TOKEN` (or `GATEWAYZ_API_KEY`) | Your Gatewayz key |
| `ANTHROPIC_BASE_URL` (or `GATEWAYZ_BASE_URL`) | Defaults to `https://api.gatewayz.ai` |
| `ANTHROPIC_CUSTOM_HEADERS` | Add `x-gatewayz-tag: <unique-id>` to get exact per-session spend |
| `GATEWAYZ_STATUSLINE_CACHE_SECONDS` | Default `30` |

For exact spend, give each session its own tag:

```bash
export ANTHROPIC_CUSTOM_HEADERS="x-gatewayz-tag: cc-$(date +%s)-$RANDOM"
```

State (token offsets, balance cache, session baselines) lives in `~/.gatewayz/statusline/`. The folder is created with mode 0700.

## Test

```bash
python3 -m unittest discover tests
```

The tests run against a local fake API. They make no network calls and need no key.

## Roadmap

- Same tracker for OpenCode and other harnesses.
- Count sub-agent transcripts in the token total.

## License

MIT
