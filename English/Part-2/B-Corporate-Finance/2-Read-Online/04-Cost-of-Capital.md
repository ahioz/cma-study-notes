# 4. Cost of Capital and Capital Structure

**Part 2 · Section B · Topic 4**
**LOS covered:** B.2.q to B.2.v

---

## 4.1 Cost of capital and capital structure (LOS B.2.q)

The **cost of capital** is the minimum rate of return a company must earn on its investments to satisfy its providers of capital (lenders and shareholders) and maintain its value. It is the **opportunity cost** of funds: what investors could earn elsewhere on investments of similar risk.

**Capital structure** is the mix of long-term debt, preferred stock, and common equity used to finance the firm. The capital structure determines the **weights** used to compute the weighted average cost of capital (WACC), and therefore affects the hurdle rate for investments and the value of the firm.

## 4.2 The cost of each component (LOS B.2.r)

### Cost of debt (after tax)
**kd (after tax) = kd × (1 – t)**
- kd is the **current market yield** (yield to maturity) on the company's debt, or the rate on new debt, not the coupon rate on old debt.
- Interest is tax-deductible, so the after-tax cost is lower.
- If new debt is issued with flotation costs, kd is the yield based on the **net proceeds**.

### Cost of preferred stock
**kp = Dp ÷ Net price of preferred (Pp × (1 – flotation cost %))**
No tax adjustment (preferred dividends are not tax-deductible).

### Cost of common equity (retained earnings)
Retained earnings have a cost: shareholders could have received the funds as dividends and invested elsewhere. Three methods:
1. **CAPM:** ke = Rf + β × (Rm – Rf) (Topic 1).
2. **Dividend growth (DDM) model:** ke = D₁ ÷ P₀ + g.
3. **Bond yield plus risk premium:** ke = company's pre-tax cost of debt + equity risk premium (often 3%–5%).

### Cost of new common stock
New shares involve **flotation costs** (underwriting, legal, and other costs; often underpricing), so their cost is higher than the cost of retained earnings:
**kn = D₁ ÷ [P₀ × (1 – flotation cost %)] + g**

### Weighted average cost of capital (WACC)
**WACC = wd × kd × (1 – t) + wp × kp + we × ke**

The weights should be based on the **target capital structure**, preferably using **market values** (which reflect what investors would require today) rather than book values.

> **Example 4.1: Component costs and WACC**
> Najran Industries' target capital structure (market values): debt 40%, preferred stock 10%, common equity 50%. Tax rate 25%.
> - Bonds: yield to maturity 7% → kd after tax = 7% × (1 – 0.25) = **5.25%**
> - Preferred stock: dividend $6.00, price $75 → kp = 6 ÷ 75 = **8.0%**
> - Common equity:
>   - CAPM: Rf 4%, β 1.2, market risk premium 6% → ke = 4% + 1.2 × 6% = **11.2%**
>   - DDM: D₁ = $2.40, P₀ = $40, g = 5% → ke = 2.40 ÷ 40 + 5% = **11.0%**
>   - Bond yield + risk premium: 7% + 4% = **11.0%**
>   - The analyst uses 11.2% (CAPM), noting that the methods agree closely.
>
> WACC = 0.40 × 5.25% + 0.10 × 8.0% + 0.50 × 11.2% = 2.10% + 0.80% + 5.60% = **8.50%**
>
> If equity must be raised with new shares (flotation cost 5%): kn = 2.40 ÷ (40 × 0.95) + 5% = **11.32%** (DDM basis), and the WACC rises.

## 4.3 Marginal cost of capital (LOS B.2.s, B.2.t)

The **marginal cost of capital (MCC)** is the cost of raising **one more dollar** of new capital. It rises as more capital is raised because:
- **Retained earnings are used up**, and more expensive new equity (with flotation costs) is needed.
- Lenders charge **higher rates** for larger amounts of debt.
- Investors perceive more risk at higher levels of financing.

A **break point** is the total amount of new capital at which a component's cost increases:
**Break point = Amount of lower-cost capital available ÷ Weight of that component in the capital structure**

> **Example 4.2: Marginal cost of capital schedule**
> Najran Industries expects retained earnings of $3 million this year. Equity is 50% of the capital structure.
> Retained earnings break point = 3,000,000 ÷ 0.50 = **$6 million** of total new capital.
> - Up to $6 million (retained earnings, DDM basis ke = 11.0%, so both segments use the same method): WACC = 0.40 × 5.25% + 0.10 × 8.0% + 0.50 × 11.0% = **8.40%**
> - Above $6 million: new equity at 11.32% (DDM basis) → WACC = 0.40 × 5.25% + 0.10 × 8.0% + 0.50 × 11.32% = **8.56%**
>
> If lenders charge 8% (6% after tax) on debt above $4 million, there is another break point at 4,000,000 ÷ 0.40 = $10 million, and the MCC rises again.

**Marginal vs. historical (average) cost (LOS B.2.t):**
- The **historical cost** of capital is based on the rates the company paid on its existing capital (old coupon rates, past share issues). It is **not relevant** for new investment decisions.
- The **marginal cost** reflects what the company must pay **now** to raise new funds. **New investments must be evaluated using the marginal cost of capital**, because that is the cost of the funds that will finance them.

## 4.4 Using the cost of capital in investment decisions (LOS B.2.u)

- The WACC is the **hurdle rate** (discount rate) for evaluating capital projects with **average risk** for the company: accept projects with positive NPV at the WACC (or IRR > WACC) (see Section E).
- **Optimal capital budget:** rank projects by IRR (the investment opportunity schedule) and compare with the MCC schedule; accept all projects whose IRR exceeds the marginal cost of the capital needed to fund them.
- **Risk-adjusted discount rates:** projects riskier than the company's average require a higher rate; less risky projects a lower one. Using a single company-wide WACC for all projects leads to accepting too many risky projects and rejecting safe ones.
- **Divisional costs of capital:** for divisions in different businesses, estimate the cost of capital using betas of **pure-play** companies in the same business (adjusted for leverage).
- The WACC applies to cash flows that are **unlevered** (financing costs are reflected in the discount rate, not deducted from cash flows).

> **Example 4.3: Investment decision with the MCC**
> Najran Industries has three independent projects:
>
> | Project | Investment | IRR |
> |---|---|---|
> | A | $3 million | 12.0% |
> | B | $3 million | 9.0% |
> | C | $4 million | 8.53% |
>
> Funding A and B uses $6 million at 8.40%: both are accepted (IRR > MCC). Project C requires capital above the $6 million break point, costing 8.56%; its IRR of 8.53% is below that cost, so C is **rejected**, even though it exceeds the 8.40% WACC of the first $6 million.

## 4.5 Taxes and capital structure (LOS B.2.v)

| Theory | Main idea | Implication |
|---|---|---|
| **Modigliani-Miller (no taxes, perfect markets)** | Capital structure is **irrelevant** to firm value; the cost of equity rises with leverage, exactly offsetting cheaper debt | WACC constant |
| **Modigliani-Miller with corporate taxes** | Interest is tax-deductible, so debt creates a **tax shield**; firm value = unlevered value + PV of tax shield (t × Debt for permanent debt) | Value maximized with nearly 100% debt (unrealistic) |
| **Trade-off theory** | Benefits of debt (tax shield) are balanced against **costs of financial distress** (bankruptcy costs, lost customers and suppliers, constraints on management) and **agency costs** | An **optimal capital structure** exists where WACC is minimized and firm value maximized |
| **Pecking order theory** | Because of information asymmetry, managers prefer **internal funds first, then debt, then equity** as a last resort (issuing equity signals that management believes shares are overvalued) | Explains why profitable firms often use little debt |
| **Signaling theory** | Financing choices signal management's information: issuing debt signals confidence; issuing equity may signal overvaluation | Share prices often fall on equity issue announcements |

**Factors in practice:** business risk (stable cash flows can support more debt), tax position (companies with low taxable income benefit less from interest deductions), asset structure (tangible assets support borrowing as collateral), growth opportunities and financial flexibility, management attitudes, lender and rating agency views, market conditions, and industry norms.

> **Example 4.4: Optimal capital structure**
> Estimates for Najran Industries at different debt ratios:
>
> | Debt ratio | After-tax cost of debt | Cost of equity | WACC |
> |---|---|---|---|
> | 20% | 4.50% | 10.0% | 0.2 × 4.50 + 0.8 × 10.0 = **8.90%** |
> | 40% | 5.25% | 11.2% | 0.4 × 5.25 + 0.6 × 11.2 = **8.82%** |
> | 60% | 7.50% | 14.0% | 0.6 × 7.50 + 0.4 × 14.0 = **10.10%** |
> (For simplicity, preferred stock is ignored in this table.)
> WACC is lowest near a 40% debt ratio: beyond that, the rising costs of debt and equity (financial distress risk) outweigh the benefit of cheaper debt.

---

## 4.6 Exam traps

1. Use the **after-tax** cost of debt: kd × (1 – t); no tax adjustment for preferred or common.
2. Use the **current market yield**, not the historical coupon rate.
3. Retained earnings are **not free**: their cost equals the cost of common equity.
4. New common stock costs more than retained earnings because of **flotation costs**.
5. WACC weights should reflect the **target** structure at **market values**.
6. Break point = cheaper funds available ÷ **weight** of that component.
7. Evaluate new projects with the **marginal**, not historical, cost of capital, adjusted for project risk.
8. The **trade-off theory** predicts an optimal capital structure; the **pecking order** theory ranks internal funds, then debt, then equity.

---

## Key takeaways
- The cost of capital is the opportunity cost of funds and the hurdle rate for investments.
- Component costs: after-tax debt, preferred, retained earnings (CAPM, DDM, bond yield plus premium), and new equity (with flotation costs); WACC weights them by the target capital structure.
- The marginal cost of capital rises at break points as cheaper funds are used up; new investments must be judged against it.
- Project-specific risk should be reflected in risk-adjusted discount rates.
- Taxes make debt attractive, but financial distress costs create an optimal capital structure; the pecking order and signaling theories explain financing preferences.
