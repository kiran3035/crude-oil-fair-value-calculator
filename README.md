# Crude Oil Futures & Options — Fair Value Calculator

A professional-grade, browser-based pricing tool for crude oil futures and options. No installation, no server, no dependencies — just open the page and calculate.

**[Live Demo →](https://kiran3035.github.io/crude-oil-fair-value-calculator/)**

---

## Features

| Module | Details |
|---|---|
| **Futures Fair Value** | Cost-of-carry model: `F = S · e^((r + c − y) · T)` (Hull eq. 5.11, continuous compounding) |
| **Black-76 Option Pricing** | Industry standard for commodity futures options (CME/NYMEX, ICE) — prices calls & puts directly on the futures price |
| **Full Greeks Suite** | Delta, Gamma, Vega, Theta, Rho — all in Black-76 form (not Black-Scholes, correctly accounts for `e^(-rT)` discounting) |
| **Contango / Backwardation flag** | Instantly identifies the market structure from your inputs |
| **Per-contract P&L** | Scales all greeks by contract size (default 1,000 bbl) |

## How to Use

1. Open [the live page](https://kiran3035.github.io/crude-oil-fair-value-calculator/)
2. Fill in **Section 1 — Market Inputs** (spot price, risk-free rate, convenience yield, cost of carry, time to expiry)
3. Read the **Futures Fair Value** in Section 2
4. For options, fill in **Section 3** (strike, implied volatility, contract size) and choose Call or Put
5. Section 4 shows the **Black-76 option price**; Section 5 shows all **Greeks**

## Models & Formulas

### Futures — Cost of Carry
```
F = S · exp((r + c − y) · T)
```
- `S` — spot price ($/bbl)
- `r` — risk-free rate
- `c` — cost of carry (storage + insurance)
- `y` — convenience yield
- `T` — time to expiry (years)

### Options — Black-76
```
d1 = [ln(F/K) + (σ²/2)·T] / (σ·√T)
d2 = d1 − σ·√T

Call = e^(-rT) · [F·N(d1) − K·N(d2)]
Put  = e^(-rT) · [K·N(−d2) − F·N(−d1)]
```

### Greeks (Black-76 forms)
| Greek | Formula |
|---|---|
| Delta (Call) | `e^(-rT) · N(d1)` |
| Delta (Put) | `e^(-rT) · (N(d1) − 1)` |
| Gamma | `e^(-rT) · N'(d1) / (F · σ · √T)` |
| Vega | `F · e^(-rT) · N'(d1) · √T / 100` |
| Theta | Closed-form per-day decay |
| Rho | `−T · e^(-rT) · option_price` |

## Tech Stack

Pure HTML + CSS + JavaScript — zero external libraries, zero build step. Works offline.

## License

MIT
