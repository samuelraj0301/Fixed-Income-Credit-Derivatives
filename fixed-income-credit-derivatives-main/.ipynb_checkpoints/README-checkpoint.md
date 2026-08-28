# Fixed Income & Credit Derivatives

A comprehensive fixed income and credit derivatives pricing framework
built in Python, covering bonds, forward rate agreements, interest rate
swaps, and credit default swaps — from first principles to MTM P&L.

---

## Overview

This project implements the core pricing tools used by fixed income
and credit derivatives desks at investment banks and asset managers.
Each instrument is built from scratch with clean cashflow modelling,
MTM valuation, and P&L attribution.

**Notional:** £10 million across all instruments  
**Data:** Synthetic yield curve and credit spreads calibrated to
realistic market levels

---

## Instruments Covered

| Instrument | Key Output |
|---|---|
| Bond | Price, yield, duration, DV01 |
| FRA | Fair rate, settlement P&L |
| Interest Rate Swap | Par rate, payer vs receiver MTM |
| Credit Default Swap | Fair spread, premium leg, protection leg, RPV01 |

---

## Modules

### Module 1 — Bond Pricing
- Fixed coupon bond pricing from first principles
- Yield to maturity solver
- Macaulay duration, modified duration and DV01
- Price-yield relationship and convexity
- Duration vs maturity across yield levels

### Module 2 — Forward Rate Agreement
- FRA rate derived from spot yield curve (no-arbitrage)
- Common FRA tenors — 3x6, 6x9, 6x12, 9x12, 12x18
- Settlement P&L under different rate scenarios
- Yield curve vs implied FRA rates

### Module 3 — Interest Rate Swap
- Par swap rate computation across 1Y to 10Y maturities
- Payer swap — pay fixed, receive floating
- Receiver swap — receive fixed, pay floating
- MTM valuation under parallel rate shifts
- Spot rates vs par swap curve comparison

### Module 4 — Credit Default Swap
- CDS pricing — premium leg and protection leg
- Fair spread computation across credit spectrum
- RPV01 — risky present value of 1bp
- MTM P&L for payer CDS under spread widening
- AAA to CCC entities compared

### Module 5 — Summary & Cash-CDS Basis
- Bond yield decomposition — risk free rate + credit spread
- CDS spread vs bond spread comparison
- Cash-CDS basis analysis
- Full derivatives summary dashboard

---

## Key Concepts

**Bond Duration:** Weighted average time of cashflows —
measures sensitivity of bond price to yield changes.
DV01 = £ price change per 1bp yield move.

**FRA:** Agreement to borrow or lend at a fixed rate at a
future date. FRA buyer pays fixed and profits when rates rise.
Building block of interest rate swaps.

**Payer Swap:** Pay fixed, receive floating.
Profits when interest rates rise above the par swap rate.
Par swap rate = fixed rate that makes swap NPV zero at inception.

**Receiver Swap:** Receive fixed, pay floating.
Profits when interest rates fall below the par swap rate.

**Payer CDS:** Buy protection — pay premium leg quarterly,
receive protection leg on default. Profits when credit spreads widen.

**Receiver CDS:** Sell protection — receive premium leg,
pay protection leg on default. Profits when credit spreads tighten.

**Cash-CDS Basis:** Difference between CDS spread and bond
credit spread. Negative basis means bond spread is wider than
CDS — bond is relatively cheap vs CDS protection.

**RPV01:** Risky PV01 — value of 1bp of CDS spread per unit
notional. CDS equivalent of bond DV01. Used to size hedges.

---

## Results

### Bond Pricing
| Bond | Coupon | Yield | Price | Duration | DV01 |
|---|---|---|---|---|---|
| Par | 5.0% | 5.0% | £1,000 | 4.49Y | £ 0.4376 |
| Premium | 7.0% | 5.0% | >£1,000 | 4.34Y | £ 0.4602 |
| Discount | 3.0% | 5.0% | <£1,000 | 4.66Y | £ 0.4150 |

### CDS Fair Spreads
| Entity | Hazard Rate | Fair Spread |
|---|---|---|
| AAA Corporate | 10bps | ~6bps |
| BBB Corporate | 100bps | ~60bps |
| BB High Yield | 300bps | ~180bps |
| CCC Distressed | 1000bps | ~600bps |

> Replace with your actual notebook outputs

---

## Project Structure
```
fixed-income-credit-derivatives/
│
├── fixed-income-credit-derivatives.ipynb
├── README.md
└── requirements.txt
```

---

## Setup & Usage

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/fixed-income-credit-derivatives.git
cd fixed-income-credit-derivatives
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the notebook
Open `fixed-income-credit-derivatives.ipynb` in Jupyter
and run all cells top to bottom.

---

## Requirements
```
numpy>=1.23.0
pandas>=1.5.0
scipy>=1.9.0
matplotlib>=3.6.0
jupyterlab>=3.5.0
```

---

## Limitations & Extensions

**Known limitations:**
- Flat hazard rate — real CDS uses a term structure of hazard rates
- Simple yield curve interpolation — real desks use cubic spline or
  Nelson-Siegel
- No convexity adjustment for FRAs in arrears

**Natural extensions:**
- Bootstrapped credit curve from market CDS quotes
- Swaption pricing — options on interest rate swaps
- CVA — credit valuation adjustment on swap portfolios
- OIS discounting — modern swap pricing uses OIS not LIBOR

---


## Author

**Rabhya Sighat**  
MSc Risk Management & Financial Engineering — Imperial College London  
[LinkedIn](https://www.linkedin.com/in/rabhya-sharabjit-sighat/) |
[GitHub](https://github.com/rabhyasighat)
```

