# Yield Curve Bootstrapping & Swap Pricing

Implementation for bootstrapping yield curves and pricing interest rate swaps using Python and **QuantLib** by building a risk-free SOFR curve for discounting and a Euribor curve for forward rate forecasting. The end result is pricing a 30-year vanilla fixed-vs-floating swap.

## Features
* **SOFR Curve Bootstrapping:** Constructs a continuous zero-coupon risk-free curve using short-end SOFR Futures (monthly and quarterly) and long-end OIS (Overnight Indexed Swap) market quotes.
* **Algorithmic Overlap Filtering:** Automatically detects and removes overlapping maturities between futures contracts and OIS swaps to prevent solver convergence crashes.
* **Euribor Forward Curve:** Bootstraps a European IBOR curve using vanilla fixed-vs-floater swap data.
* **Dual-Curve Valuation:** Implements the industry-standard dual-curve framework, utilizing the Euribor curve to project future floating cash flows and the SOFR/OIS curve to discount those cash flows back to present value.
* **Derivative Pricing:** Prices a 30-year Vanilla Swap to calculate its Net Present Value (NPV) and fair/breakeven fixed rate.

## Project Walkthrough

Bootstrapping the risk-free curve (SOFR):
* Short-end quotes derived from 30D Fed Funds and 3M SOFR futures
* Long-end quotes derived from standard OIS tenors
* Smooth, mathematically continuous zero rate curve is interpolated

Bootstrapping the forward curve (Euribor):
* Quotes derived from 3M Euribor swaps
* Generates separate curve representing European forward rates

Swap valuation:
* Values a 30Y fixed-vs-floating swap (paying 1.50% fixed, receiving 3M Euribor + 10bps spread) on $1M notional
* Calculates NPV of the trade and fair breakeven rate

_Note that the market data inputs are hardcoded based on June 2026 market conditions._

## Dependencies
To run this notebook, you will need Python installed along with the following libraries:

```bash
pip install QuantLib-Python pandas matplotlib numpy
