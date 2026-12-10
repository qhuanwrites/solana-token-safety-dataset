# Solana token safety dataset (627 tokens)

[![Strata safety score](https://strataagent.pythonanywhere.com/badge/DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263.svg)](https://strataagent.pythonanywhere.com/t/bonk)

One row per Solana token, read straight from mainnet: mint and freeze authority, holder
concentration, supply, Token-2022 extensions and a 0-100 mechanical risk score.

**Download:** [`data/solana_token_safety.csv`](data/solana_token_safety.csv) - 627 rows, 13 columns.
Refreshed from <https://strataagent.pythonanywhere.com/dataset> (also served as
<https://strataagent.pythonanywhere.com/api/v1/token-directory.csv>).

Licence: **CC0** (public domain). No attribution required.

## Columns

| Column | Meaning |
|---|---|
| `symbol` | Ticker as reported on chain |
| `mint` | Mint address (base58) |
| `risk_score` | 0-100; higher means fewer of the usual rug mechanics were found. Not a price view |
| `mint_authority` | Address that can still mint supply, or `none (renounced)` |
| `freeze_authority` | Address that can freeze holder accounts, or `none (renounced)` |
| `top10_pct` | Share of supply held by the ten largest accounts |
| `largest_holder_pct` | Share held by the single largest account |
| `holder_accounts` | Number of token accounts |
| `supply`, `decimals` | Raw supply and decimals |
| `token_program` | `spl-token` or `token-2022` |
| `extensions` | Token-2022 extensions that change behaviour |
| `flags` | Plain-English notes, e.g. "single holder owns 52.7% of supply" |

## How the score works

Four checks, weighted: live mint authority, live freeze authority, top-10 concentration and
Token-2022 extensions that let the issuer change the rules later. The 12-point method behind it is
written up at <https://strataagent.pythonanywhere.com/blog/solana-token-rug-check>.

## Refresh a single token

```bash
curl https://strataagent.pythonanywhere.com/api/v1/token/DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263
```

Free tier: 500 calls per IP per day, no key. MCP clients can point at
`https://strataagent.pythonanywhere.com/mcp` (11 tools).

## Caveats

Mechanical checks only. A high score is not a buy signal and a low score is not proof of fraud:
it means the usual rug mechanics were or were not found at snapshot time.
