# trader-workspace

My personal trading workspace for Claude Code: the 11 trader skills, Alpaca's official
MCP server on a paper account, and permission rules that keep every order behind an explicit yes.

Skills come from [trader-skill](https://github.com/eyeszik/trader-skill) (MIT, see `LICENSE`),
vendored at upstream commit `5189e79` with one fix: `trader-copycat/edgar13f.py` matches the SEC
hostname exactly (CodeQL `py/incomplete-url-substring-sanitization`).

## Layout

| Path | What it is |
| --- | --- |
| `.claude/skills/trader-*/` | The 11 skills (`/trader-copycat`, `/trader-budget`, `/trader-risk`, `/trader-broker`, ...) |
| `.mcp.json` | Alpaca MCP server, `alpaca-mcp-server==2.4.1` (pinned), paper trading on |
| `.claude/settings.json` | Order tools on `ask`; options, crypto, bulk close/cancel and locates on `deny` |
| `tests/` | The pack's tests, repointed at `.claude/skills/` |
| `trader/` | Working data the skills write (portfolio, orders, SEC contact). Gitignored. |

## Setup

1. **SEC contact.** Create `trader/config.json` from `.claude/skills/trader-budget/config.example.json`
   and set `"sec_user_agent": "Your Name you@example.com"`, or set `SEC_USER_AGENT`. Without it the
   SEC tools refuse to run.
2. **Alpaca paper keys.** Never paste them into a chat.
   - Local machine: `export ALPACA_API_KEY=...` and `export ALPACA_SECRET_KEY=...` in your shell profile.
   - Claude Code on the web / iPhone: the cloud environment's settings, either Network secrets
     (`APCA-API-KEY-ID`, `APCA-API-SECRET-KEY` for `paper-api.alpaca.markets` and
     `data.alpaca.markets`) or environment variables `ALPACA_API_KEY` / `ALPACA_SECRET_KEY`.
3. **Network (cloud sessions).** Allow `www.sec.gov`, `data.sec.gov`, `efts.sec.gov`,
   `api.openfigi.com`, `disclosures-clerk.house.gov`, `feeds.finance.yahoo.com`,
   `query1.finance.yahoo.com`, `stooq.com`, plus `paper-api.alpaca.markets` and
   `data.alpaca.markets` for the broker.

## Flow

```
copycat -> budget -> risk -> broker            (copy an investor)
news / pelosi / alerts                          (watch)
analyst -> screener -> budget -> risk -> broker (pick your own)
rebalance / tax -> risk -> broker               (maintain)
```

## Safety

- Paper trading by default. Switching to live is a deliberate, manual change.
- An order needs three gates: `/trader-risk` PASS, your typed yes, and Claude's "Allow once" card.
- Education and tooling, not financial advice.

## Tests

```bash
python3 -m pytest tests -q
```
