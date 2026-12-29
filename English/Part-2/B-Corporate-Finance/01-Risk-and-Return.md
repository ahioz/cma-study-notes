# 1. Risk and Return

**Part 2 · Section B · Topic 1**
**LOS covered:** B.1.a to B.1.h

---

## 1.1 Calculating rates of return (LOS B.1.a)

**Holding period return (HPR)** is the total return earned over the period an investment is held:

**HPR = (Ending price – Beginning price + Cash distributions) ÷ Beginning price**

> **Example 1.1:** An investor buys a share of Yanbu Cement for $40.00, receives dividends of $1.60, and sells it one year later for $44.00.
> HPR = (44.00 – 40.00 + 1.60) ÷ 40.00 = **14.0%** (10% capital gain + 4% dividend yield).

**Expected return** is the probability-weighted average of possible returns:

**E(R) = Σ (Probability of outcome × Return in that outcome)**

**Other return concepts**
- **Required rate of return:** the minimum return investors demand for bearing the investment's risk (the discount rate used in valuation).
- **Realized (historical) return:** the return actually earned.
- **Nominal vs. real return:** the **Fisher relationship**: (1 + nominal rate) = (1 + real rate) × (1 + expected inflation). Approximation: nominal ≈ real + inflation.
  *Example:* a nominal return of 7% with inflation of 3% gives a real return of 1.07 ÷ 1.03 – 1 = **3.9%**.
- **Annualized returns:** returns over different periods must be put on a common (annual) basis before comparison.

## 1.2 Measuring risk: standard deviation and coefficient of variation

**Risk** is the possibility that actual returns will differ from expected returns. It is measured by the dispersion of possible returns:

- **Variance (σ²)** = Σ Probability × (Return – Expected return)²
- **Standard deviation (σ)** = √Variance: the most common measure of total risk.
- **Coefficient of variation (CV)** = σ ÷ E(R): risk **per unit of expected return**; useful for comparing investments with different expected returns.

> **Example 1.2: Expected return and risk**
> Analysts expect the following returns for Asir Mining stock:
>
> | Economy | Probability | Return | Deviation | Probability × Deviation² |
> |---|---|---|---|---|
> | Boom | 0.25 | 32% | +19% | 0.25 × 0.0361 = 0.009025 |
> | Normal | 0.50 | 14% | +1% | 0.50 × 0.0001 = 0.000050 |
> | Recession | 0.25 | –8% | –21% | 0.25 × 0.0441 = 0.011025 |
>
> E(R) = 0.25 × 32% + 0.50 × 14% + 0.25 × (–8%) = **13.0%**
> Variance = 0.0201 → σ = **14.2%**; CV = 14.2 ÷ 13.0 = **1.09**
>
> A government bond fund with E(R) = 6% and σ = 3% has CV = 0.5, so it has less risk per unit of return.

## 1.3 Systematic and unsystematic risk (LOS B.1.b)

| | Systematic (market, non-diversifiable) risk | Unsystematic (firm-specific, diversifiable) risk |
|---|---|---|
| Source | Economy-wide factors that affect all companies: interest rates, inflation, recessions, wars, pandemics, exchange rates, political events | Factors specific to a company or industry: a strike, a lawsuit, a product recall, the loss of a major customer, management changes |
| Diversification | **Cannot** be eliminated by diversification | **Can** be largely eliminated by holding a well-diversified portfolio |
| Rewarded by the market? | **Yes**: investors require a premium for bearing it | **No**: because it can be diversified away at little cost, the market does not pay for it |
| Measure | **Beta (β)** | Part of total standard deviation not explained by the market |

**Total risk = Systematic risk + Unsystematic risk**

## 1.4 Types of risk (LOS B.1.c)

| Risk | Meaning | Example |
|---|---|---|
| **Credit (default) risk** | The risk that a borrower or counterparty will fail to make promised payments | A bond issuer defaults; a customer does not pay; a derivative counterparty fails |
| **Foreign exchange (currency) risk** | The risk that changes in exchange rates will reduce the value of cash flows, assets, or liabilities in foreign currencies | A Saudi exporter selling in euros receives fewer riyals if the euro weakens |
| **Interest rate risk** | The risk that changes in interest rates will reduce the value of investments or increase financing costs | Bond prices fall when market rates rise; floating-rate borrowing costs rise |
| **Market risk** | The risk of losses from movements in market prices (equity prices, commodity prices, rates, currencies) | A stock market decline reduces the value of an equity portfolio |

Other risks: **liquidity risk** (cannot sell quickly at fair value), **inflation (purchasing power) risk**, **reinvestment rate risk** (cash flows reinvested at lower rates), **business risk**, **financial risk** (Section A, Topic 2), **political and country risk**, and **operational risk**.

## 1.5 The relationship between risk and return (LOS B.1.d)

Investors are generally **risk averse**: they require **higher expected returns** to accept **higher risk**. This produces a positive trade-off:

**Required return = Risk-free rate + Risk premium**

- The **risk-free rate** (usually the yield on short-term government securities, such as US Treasury bills) compensates for the time value of money and expected inflation.
- The **risk premium** compensates for the risk of the investment. Only **systematic** risk earns a premium (§1.3).

Historically, asset classes rank by risk and return: Treasury bills < government bonds < corporate bonds < large-company stocks < small-company stocks. Higher risk does not guarantee higher returns; it means higher **expected** returns with a wider range of outcomes.

## 1.6 Individual security risk vs. portfolio risk (LOS B.1.e, B.1.f)

The risk of a **portfolio** is not the weighted average of the risks of its securities, because securities do not move perfectly together.

- **Portfolio expected return** = weighted average of expected returns: E(Rp) = Σ wᵢ × E(Rᵢ).
- **Portfolio standard deviation** (two assets):
  **σp = √(w₁²σ₁² + w₂²σ₂² + 2w₁w₂ × Cov₁₂)**, where Cov₁₂ = ρ₁₂ × σ₁ × σ₂.
- The **correlation coefficient (ρ)** ranges from –1 to +1:
  - ρ = +1: no diversification benefit; portfolio σ = weighted average of σs.
  - ρ < +1: some risk reduction.
  - ρ = –1: risk can, in theory, be eliminated completely with the right weights.

> **Example 1.3: Diversification benefit**
> Combine Asir Mining (Example 1.2: E(R) = 13%, σ = 14.2%) with a gold fund that does well in recessions:
>
> | Economy | Probability | Asir Mining | Gold fund | Portfolio (60% / 40%) |
> |---|---|---|---|---|
> | Boom | 0.25 | 32% | 2% | 20.0% |
> | Normal | 0.50 | 14% | 6% | 10.8% |
> | Recession | 0.25 | –8% | 14% | 0.8% |
>
> Gold fund: E(R) = 7.0%, σ = 4.4%; correlation with Asir ≈ –0.99.
> Portfolio: E(R) = 0.6 × 13% + 0.4 × 7% = **10.6%**; σ = **6.8%**.
> The weighted average of the two standard deviations would be 0.6 × 14.2% + 0.4 × 4.4% = 10.3%, but because the assets move in opposite directions, the portfolio's σ is only 6.8%: diversification removed a large part of the risk while keeping a return of 10.6%.

**Diversification in practice (LOS B.1.f)**
- Adding securities that are not perfectly correlated reduces portfolio risk; most **unsystematic risk** disappears with about 20–30 randomly chosen stocks from different industries.
- **Systematic risk remains**, no matter how many securities are added.
- Diversification across **asset classes** (stocks, bonds, real estate) and **countries** (Topic 9) reduces risk further.
- For a well-diversified investor, the relevant risk of a security is its contribution to portfolio risk, which is measured by **beta**.

## 1.7 Beta (LOS B.1.g)

**Beta (β)** measures a security's **systematic risk**: the sensitivity of its returns to movements in the market portfolio.

**β = Cov(Rᵢ, Rm) ÷ Var(Rm) = ρᵢm × σᵢ ÷ σm**

| Beta | Meaning |
|---|---|
| β = 1.0 | Moves with the market on average (the market's beta is 1.0) |
| β > 1.0 | More volatile than the market (aggressive): e.g., β = 1.5 means the stock tends to rise 15% when the market rises 10% |
| β < 1.0 | Less volatile than the market (defensive): utilities, consumer staples |
| β = 0 | No systematic risk (risk-free asset) |
| β < 0 | Moves opposite to the market (rare; some gold investments) |

- *Example:* the covariance of a stock's returns with the market is 0.024 and the market variance is 0.020 → β = 0.024 ÷ 0.020 = **1.2**.
- **Portfolio beta** = weighted average of the individual betas.
- Beta is estimated by regressing a stock's historical returns on market returns (the slope of the "characteristic line"). Beta changes over time, especially when a company changes its business mix or leverage (higher financial leverage raises equity beta).

**Effect of beta on price:** a higher beta means a higher required return; with the same expected cash flows, a higher required return means a **lower price** (see Example 1.4).

## 1.8 The capital asset pricing model (CAPM) (LOS B.1.h)

The **CAPM** gives the required (expected) return on a security based on its systematic risk:

**Required return = Rf + β × (Rm – Rf)**

- **Rf** = risk-free rate
- **Rm** = expected return on the market portfolio
- **(Rm – Rf)** = **market risk premium**
- **β × (Rm – Rf)** = the security's risk premium

The CAPM is drawn as the **security market line (SML)**: required return on the vertical axis, beta on the horizontal axis, intercept Rf, slope = market risk premium.
- A security plotting **above** the SML offers an expected return higher than required for its beta: it is **undervalued** (investors buy it, its price rises, its expected return falls back to the line).
- A security plotting **below** the SML is **overvalued**.
- Changes in inflation expectations shift the SML up or down (Rf changes); changes in risk aversion change its slope (the market risk premium).

> **Example 1.4: CAPM and price**
> Rf = 4%, Rm = 10%, and Tabuk Pharma's beta = 1.3.
> Required return = 4% + 1.3 × (10% – 4%) = 4% + 7.8% = **11.8%**.
>
> Tabuk Pharma is expected to pay a dividend of $2.00 next year, growing at 5% a year. Using the constant growth model (Topic 2): price = 2.00 ÷ (0.118 – 0.05) = **$29.41**.
> If its beta rises to 1.5 (e.g., because it takes on more debt), the required return becomes 4% + 1.5 × 6% = 13%, and the price falls to 2.00 ÷ (0.13 – 0.05) = **$25.00**.

**Assumptions and limitations of the CAPM:** investors hold diversified portfolios, can borrow and lend at the risk-free rate, have the same expectations, there are no taxes or transaction costs, and beta is the only relevant risk. In practice, beta is unstable, the market portfolio cannot be observed, and other factors (size, value, momentum) also explain returns (multifactor models such as the arbitrage pricing theory and the Fama-French models). The CAPM is still the most widely used method to estimate the cost of equity (Topic 4).

---

## 1.9 Exam traps

1. HPR includes **dividends** as well as price change.
2. Standard deviation measures **total** risk; beta measures **systematic** risk.
3. Only **systematic risk** is rewarded with a risk premium; unsystematic risk can be diversified away.
4. Portfolio expected return is a weighted average; portfolio **standard deviation is less than** the weighted average unless ρ = +1.
5. **CV** = σ ÷ E(R): use it to compare risk per unit of return.
6. **CAPM:** Rf + β × (Rm – Rf); do not multiply beta by Rm alone.
7. If the problem gives the **market risk premium**, it already equals (Rm – Rf).
8. A higher beta → higher required return → **lower** price, other things equal.
9. A security above the SML is **undervalued**.

---

## Key takeaways
- Returns are measured as holding period, expected, required, nominal, and real returns.
- Risk is measured by standard deviation (total risk), coefficient of variation (relative risk), and beta (systematic risk).
- Systematic risk cannot be diversified away and is the only risk rewarded in market prices.
- Credit, foreign exchange, interest rate, and market risks affect companies and investors.
- Diversification reduces portfolio risk when assets are less than perfectly correlated.
- The CAPM links required return to beta through the security market line.
