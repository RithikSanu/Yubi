# Yubi Challenge – Problem 1: High-Precision Bond Pricing Engine

**Candidate:** G. Rithiksanu · **Roll No:** 2023103504

A deterministic bond pricing engine: term-sheet conventions, day-count fractions, cash-flow
schedules (stubs, EOM, business-day adjustment), price↔yield, risk (duration/convexity/DV01),
zero-curve + z-spread pricing, and price elasticity of demand. Runtime is **pure Python standard
library** (zero third-party runtime dependencies); only `pytest` is pinned for tests.

## One-command run (tests + demo + benchmark, ~15 s)

```bash
docker build -t yubi-bond-engine . && docker run --rm yubi-bond-engine
# or, without Docker (Python 3.12):
make run
```

## Execution flow

```
data/sample_bonds.csv ─► Bond (exact Fraction term sheet)
                           │  schedule.py  backward-from-maturity dates, EOM rule, stubs, BDC
                           │  daycount.py  30/360US, 30E/360, ACT/360, ACT/365F, ACT/ACT(ICMA)
                           ▼
                    pricing._ctx(bond, settle)   cached exact w = DSC/E, accrued, remaining flows
                           │
         ┌─────────────────┼───────────────────────────┐
         ▼                 ▼                           ▼
  price_from_yield   yield_from_price            risk_measures
  (float | Decimal50) (bracketed Illinois)       (Macaulay/Modified/Convexity/DV01)
         │
         ├─► curve.py   ZeroCurve, price_from_curve, z_spread
         ├─► demand.py  log-log OLS price elasticity, price-yield elasticity
         └─► batch.py   price_batch / yield_batch (order-preserving, optional processes)
```

## Layout

| Path | Purpose |
|---|---|
| `src/bondengine/` | engine (daycount, schedule, bond, pricing, curve, demand, batch, cli) |
| `tests/` | 48 tests: Excel parity, closed forms, invariants, edge/adversarial cases |
| `data/` | sample term sheets and demand observations |
| `SUBMISSION.md` | technical write-up (≤ 800 words) |

## API example

```python
from datetime import date
from bondengine import Bond, DayCount, price_from_yield, yield_from_price, risk_measures
b = Bond(date(2007,11,15), date(2017,11,15), "0.0575", 2, DayCount.THIRTY_360_US)
q = price_from_yield(b, date(2008,2,15), 0.065)       # clean 94.63436162, accrued 1.4375
yield_from_price(b, date(2008,2,15), q.clean)         # 0.065
price_from_yield(b, date(2008,2,15), "0.065", exact=True).clean   # 50-digit Decimal
```

Conventions: yield is a nominal annual rate compounded `freq` times per year (street convention);
prices are per 100 face; the last coupon period uses the simple-yield formula.
