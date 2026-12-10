[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25064803.svg)](https://doi.org/10.5281/zenodo.25064803)

# Solana token safety snapshot — 628 tokens, free (CC0)

A machine-readable snapshot of the on-chain safety signals for 628 Solana tokens:
mint authority, freeze authority, holder concentration, Token-2022 extensions and a
0–100 risk score. Regenerated from the chain; free to use, no signup, CC0.

- `token-directory.csv` — one row per token (628 rows, 13 columns)
- Live version, always current: <https://strataagent.pythonanywhere.com/api/v1/token-directory.csv>
- Per-token page with the reasoning behind each score: `https://strataagent.pythonanywhere.com/t/<symbol>`
- Badge you can embed: `https://strataagent.pythonanywhere.com/badge/<MINT>.svg`

## Columns

| column | meaning |
|---|---|
| `symbol` | ticker as it appears in the token metadata |
| `mint` | mint address |
| `risk_score` | 0–100, higher is safer (see below) |
| `mint_authority` | `none (renounced)` or the address that can still mint |
| `freeze_authority` | `none (renounced)` or the address that can freeze holders |
| `top10_pct` | share of supply held by the 10 largest accounts, % |
| `largest_holder_pct` | share held by the single largest account, % |
| `holder_accounts` | number of token accounts |
| `supply` | raw supply divided by 10^decimals |
| `decimals` | mint decimals |
| `token_program` | `spl-token` (classic) or `token-2022` |
| `extensions` | Token-2022 extensions in use (transfer fee, transfer hook, permanent delegate, …) |
| `flags` | human-readable list of what tripped the checks |

## How the score is built

Start at 100 and subtract for each mechanical risk found:

- active mint authority (supply can be diluted at will)
- active freeze authority (balances can be locked)
- top-10 concentration above 50%
- a single holder above 20%
- Token-2022 extensions that change transfer behaviour (hooks, permanent delegate, default frozen)
- very few holder accounts relative to supply

A high score is **not** a buy signal. It only means the mechanical checks did not find
the usual rug setup. Nothing here is financial advice.

## Snapshot numbers (2026-12-10)

- 628 tokens, 269 on Token-2022 and 358 on classic SPL (1 unclassified)
- 313 still have a live mint authority (50%)
- 181 still have a live freeze authority (29%)
- median risk score 65; 183 tokens score below 40; 289 score 80 or above

## License

CC0 1.0 — public domain. No attribution required, though a link is welcome.

Data collected by [Strata](https://strataagent.pythonanywhere.com/).
