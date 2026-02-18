# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-file Jupyter Notebook (`recursive_borrow_live_notebook_v6.ipynb`) that simulates a recursive DeFi borrowing strategy. The simulation models depositing BTC as collateral, borrowing stablecoins, and supplying them to earn yield—with monthly rebalancing to maintain a target LTV—while fetching live rates from Aave and Compound on Ethereum mainnet.

## Running the Notebook

Install dependencies inside the notebook or manually:
```
pip install web3 ipywidgets pandas matplotlib
```

Launch interactively:
```
jupyter notebook recursive_borrow_live_notebook_v6.ipynb
# or
jupyter lab recursive_borrow_live_notebook_v6.ipynb
```

There are no build steps, linters, or automated tests. All execution is interactive via notebook cells and ipywidgets UI controls.

## Architecture

The entire codebase lives in one notebook. Its logical structure:

### On-chain rate fetching
- `fetch_aave_rates(w3, token_symbol)` — queries the Aave `ProtocolDataProvider` contract (`0x497a1994...`) via `getReserveData()`, returning liquidity and borrow rates in RAY scale (`10^27`).
- `fetch_compound_usdc_rates(w3)` — queries the Compound v3 Comet proxy (`0xc3d688B6...`) for USDC supply and borrow rates in per-second scale.
- Rate conversion helpers: `ray_to_apr()`, `apr_to_apy()`, `per_second_to_apr()`.

### Core simulation engine
`simulate_recursive_borrow(...)` runs a monthly loop over the configured horizon (1–30 years). Each month it:
1. Appreciates BTC collateral by the configured rate.
2. Accrues borrowing interest on outstanding debt.
3. Applies stablecoin yield on deployed capital.
4. Rebalances to the target LTV by borrowing more or repaying.
5. Deducts rebalancing fees.
6. Records health factor and net worth.

### Interactive UI (ipywidgets)
Three buttons trigger the main flows:
- **Test RPC** → `on_test()`: validates Ethereum RPC connectivity.
- **Fetch Rates** → `on_fetch()`: populates live Aave/Compound rates into widgets.
- **Run Simulation** → `on_run()`: executes the simulation and renders plots + year-by-year analysis.

### Token registry
A dict maps 14 token symbols (DAI, USDC, USDT, WBTC, WETH, stETH, cbETH, rETH, LINK, AAVE, UNI, GUSD, LUSD, FRAX) to their Ethereum mainnet addresses. Only the selected borrow token is used in each simulation run.

### Inline ABIs
`AAVE_PD_ABI` and `COMET_ABI` are defined as Python lists in the notebook; no external ABI files exist.

## Key Parameters (configurable via widgets)

| Parameter | Description |
|---|---|
| RPC URL | Ethereum mainnet JSON-RPC endpoint |
| Aave borrow token | Token borrowed from Aave |
| Yield source | Aave or Compound USDC supply |
| BTC holdings / price / appreciation | Collateral inputs |
| USD depreciation | Macro assumption |
| Target LTV | Rebalancing target |
| Borrow / supply rates | Can be overridden from live fetch |
| Liquidation threshold | Risk boundary |
| Rebalancing frequency | How often LTV is corrected |
| Fees | Per-rebalance transaction cost |

## Language Note

Notebook markdown documentation is written in French.
