# 2. Long-Term Financing and Valuation of Securities

**Part 2 · Section B · Topic 2**
**LOS covered:** B.2.a to B.2.g, B.2.o, B.2.p, B.2.w, B.2.x

---

## 2.1 The term structure of interest rates (LOS B.2.a)

The **term structure of interest rates** is the relationship between yields and **maturities** for debt of the same credit quality, shown graphically as the **yield curve**.

| Shape | Description | Usual interpretation |
|---|---|---|
| **Normal (upward sloping)** | Long-term rates higher than short-term rates | Most common; expectations of stable or rising rates plus a premium for longer maturities |
| **Inverted (downward sloping)** | Short-term rates higher than long-term rates | Markets expect rates to fall, often before a recession |
| **Flat** | Similar rates for all maturities | Transition between normal and inverted |
| **Humped** | Medium-term rates highest | Expectations of rising then falling rates |

**Theories explaining the shape**
- **Pure expectations theory:** long-term rates are the average of expected future short-term rates; an upward slope means investors expect rates to rise.
- **Liquidity preference (liquidity premium) theory:** investors prefer short-term securities (less interest rate risk), so they require a **premium** for longer maturities; the curve normally slopes upward even if rates are expected to stay the same.
- **Market segmentation theory:** different investors and borrowers prefer particular maturities (banks short-term, insurers and pension funds long-term), so supply and demand in each segment set rates independently.
- **Preferred habitat theory:** investors prefer certain maturities but will move to others for a sufficient premium.

**Why the yield curve changes:** expectations of inflation and economic growth, central bank monetary policy (which mainly moves short-term rates), changes in risk premiums, government borrowing, and investors' flight to safety.

**Implications for financing:** when the curve is upward sloping, short-term debt is cheaper but must be refinanced (refinancing and interest rate risk); long-term debt locks in the rate. Companies balance cost and risk (maturity matching, Topic 7).

## 2.2 Common and preferred stock (LOS B.2.b)

| Feature | Common stock | Preferred stock |
|---|---|---|
| Ownership and control | Owners; vote on directors and major issues | Usually no voting rights (except in special circumstances) |
| Dividends | Residual; declared at the board's discretion; can grow | Fixed rate (e.g., 6% of par); paid before common dividends; usually **cumulative** (unpaid dividends in arrears must be paid before any common dividend) |
| Claim on assets in liquidation | Last (residual) | Before common, after all creditors |
| Maturity | None | Usually none (perpetual), but may be callable, redeemable, or convertible into common |
| Risk and return to investors | Highest risk and highest expected return | Between debt and common equity |
| Tax treatment for the issuer | Dividends not tax-deductible | Dividends not tax-deductible (unlike interest) |
| Other rights | **Preemptive right** (in some jurisdictions) to buy new shares to maintain proportional ownership; right to residual profits | Possible **participating** feature (share in extra dividends), conversion, call |

**Advantages of equity financing for the issuer:** no fixed payment obligation, no maturity, increases the borrowing capacity, lowers financial risk. **Disadvantages:** higher cost than debt (investors require more and dividends are not tax-deductible), dilution of control and EPS, high flotation costs.

**Preferred stock** is a hybrid: it adds to equity without diluting voting control, but its fixed dividend behaves like interest without the tax deduction.

## 2.3 Bond features (LOS B.2.c)

| Feature | Meaning |
|---|---|
| **Maturity** | The date when the principal must be repaid |
| **Par (face) value** | The amount repaid at maturity (often $1,000 per bond) |
| **Coupon rate** | The stated annual interest rate on par value; coupon payment = coupon rate × par (paid annually or semiannually) |
| **Indenture** | The legal contract between issuer and bondholders, specifying all terms; a **trustee** (often a bank) represents bondholders |
| **Covenants (restrictions)** | **Affirmative** (must maintain insurance, provide financial statements) and **negative** (limits on additional debt, dividends, asset sales; minimum ratios such as current ratio or interest coverage) |
| **Redemption / call provision** | The issuer may repay the bonds before maturity, usually at a **call premium** above par; often after a **call protection** period. Callable bonds pay higher yields to compensate investors |
| **Sinking fund** | Requires the issuer to retire part of the issue each year (by buying bonds in the market or calling them), reducing default risk |
| **Conversion feature** | Bondholders may exchange bonds for a set number of common shares (§2.10); convertibles pay lower coupons |
| **Put option** | Bondholders may sell the bonds back to the issuer at par on specified dates (protects investors if rates rise) |
| **Security** | **Mortgage bonds** (secured by real assets), **collateral trust bonds** (secured by securities), **debentures** (unsecured), **subordinated debentures** (rank below other debt) |
| **Other types** | **Zero-coupon bonds** (sold at a deep discount, no coupons), **floating-rate bonds** (coupon resets with a reference rate), **income bonds** (interest paid only if earned), **junk (high-yield) bonds** (below investment grade), **serial bonds** (portions mature at different dates), **Eurobonds** (issued outside the currency's home country) |

## 2.4 Debt issuance and refinancing (LOS B.2.d)

**Issuing debt** may be done by **public offering** (through investment banks, registered with the securities regulator) or **private placement** (sold directly to a few institutional investors: faster and cheaper to arrange, but often at a slightly higher rate and with tighter covenants). Costs include underwriting fees, legal and rating fees, and any discount.

**Refinancing (bond refunding)** replaces an existing bond issue with a new one, usually when **interest rates have fallen** and the old bonds are callable. The decision is a capital budgeting analysis:

- **Costs (investment):** call premium on the old bonds (tax-deductible), flotation costs of the new issue (amortized for tax), any overlapping interest while both issues are outstanding.
- **Benefits:** after-tax interest savings over the remaining life, discounted at the **after-tax cost of the new debt** (the savings are almost risk-free).

> **Example 2.1: Refunding decision (simplified)**
> Riyadh Utilities has $10 million of callable 10% bonds with 10 years remaining. It can issue new 10-year bonds at 7%. The call premium is 5% ($500,000); flotation costs on the new issue are $200,000; tax rate 25%. (Ignore overlapping interest and the tax effect of amortizing flotation costs.)
>
> - After-tax call premium = 500,000 × (1 – 0.25) = 375,000; total investment = 375,000 + 200,000 = **$575,000**
> - Annual after-tax interest saving = 10,000,000 × (10% – 7%) × (1 – 0.25) = **$225,000**
> - Discount rate = after-tax cost of new debt = 7% × 0.75 = 5.25%; PV factor for 10 years = 7.6288
> - PV of savings = 225,000 × 7.6288 = **$1,716,489**
> - NPV of refunding = 1,716,489 – 575,000 = **$1,141,489** → refund.

## 2.5 Valuing bonds with discounted cash flows (LOS B.2.e)

The value of any security is the **present value of its expected cash flows**, discounted at the investor's **required return**.

**Bond value = Coupon × PVIFA(k, n) + Par × PVIF(k, n)**

where k is the market (required) yield per period and n the number of periods. For **semiannual** coupons, halve the coupon and the yield and double the number of periods.

> **Example 2.2: Bond valuation**
> A 10-year bond with a 7% annual coupon and $1,000 par value; investors require 8%.
> Value = 70 × 6.7101 + 1,000 × 0.4632 = 469.71 + 463.19 = **$932.90** (a **discount** bond, because the coupon rate is below the required yield).
>
> If the required yield were 6%, value = **$1,073.60** (a **premium** bond). If the yield equals the coupon (7%), the bond sells at **par**.
> With semiannual coupons at 8%: 35 × PVIFA(4%, 20) + 1,000 × PVIF(4%, 20) = **$932.05**.

**Key relationships**
- Bond prices move **inversely** to interest rates.
- Longer maturity and lower coupons → greater price sensitivity to rate changes (§2.8).
- As maturity approaches, a bond's price moves toward par.
- **Current yield** = annual coupon ÷ price (70 ÷ 932.90 = 7.5%); **yield to maturity (YTM)** = the discount rate that equates the price with the PV of all cash flows (the bond's internal rate of return; 8% here); **yield to call** assumes the bond is called at the first call date.

## 2.6 Valuing stocks with discounted cash flows (LOS B.2.e, B.2.w)

**Preferred stock** (perpetual, fixed dividend):
**Value = Dp ÷ kp**
*Example:* a preferred share pays a $5 annual dividend; required return 8% → value = 5 ÷ 0.08 = **$62.50**.

**Common stock: dividend discount model (DDM).** The value of a share is the present value of all expected future dividends.

**Constant growth (Gordon) model:** if dividends grow at a constant rate g forever (g < k):
**P₀ = D₁ ÷ (k – g)**, where D₁ = D₀ × (1 + g)

> **Example 2.3: Constant growth model**
> Medina Foods just paid a dividend of $2.00 (D₀); dividends are expected to grow 5% a year; required return 12%.
> D₁ = 2.00 × 1.05 = 2.10 → P₀ = 2.10 ÷ (0.12 – 0.05) = **$30.00**.
> Rearranged, the model gives the expected return: k = D₁ ÷ P₀ + g = 7% dividend yield + 5% growth = 12%.

**Two-stage (non-constant) growth model:** for companies with high growth now, slowing to a stable rate later:
1. Forecast and discount the dividends during the high-growth period.
2. At the end of that period, compute the terminal (horizon) value with the constant growth model: Pₙ = Dₙ₊₁ ÷ (k – g).
3. Discount the terminal value to today and add.

> **Example 2.4: Two-stage dividend growth**
> Jeddah Software just paid D₀ = $1.00. Dividends will grow 20% a year for 3 years, then 5% forever. Required return 12%.
>
> | Year | Dividend | PV at 12% |
> |---|---|---|
> | 1 | 1.200 | 1.0714 |
> | 2 | 1.440 | 1.1480 |
> | 3 | 1.728 | 1.2300 |
> | Terminal value at end of year 3: D₄ ÷ (k – g) = (1.728 × 1.05) ÷ 0.07 = 1.8144 ÷ 0.07 | 25.920 | 18.4493 |
> | **Value today** | | **$21.90** |

**Limitations of DDMs:** very sensitive to k and g (when g approaches k, value explodes); not usable for companies that pay no dividends (use free cash flow models instead); g must be sustainable (Section A, Topic 4: g = ROE × retention).

**Free cash flow model:** value the whole firm as the PV of free cash flows to the firm, discounted at WACC; subtract debt to get equity value (used in M&A, Topic 8).

## 2.7 Relative valuation (LOS B.2.x)

Relative valuation estimates value by applying a **multiple** from comparable companies:

| Multiple | Value estimate | Best used when |
|---|---|---|
| **Price-to-earnings (P/E)** | Value per share = Comparable P/E × Company's EPS | Companies with positive, stable earnings |
| **Price-to-book (market-to-book)** | Value = Comparable P/B × Company's book value per share | Financial firms; companies with mostly tangible assets |
| **Price-to-sales (P/S)** | Value = Comparable P/S × Company's sales per share | Companies with negative or volatile earnings (start-ups); harder to manipulate than earnings |
| Enterprise value to EBITDA | Enterprise value = Comparable multiple × EBITDA | Comparing companies with different leverage and depreciation |

> **Example 2.5: Relative valuation**
> Dammam Logistics has EPS of $2.50, book value per share of $14, and sales per share of $40. Comparable listed companies trade at P/E 14, P/B 2.2, and P/S 0.8.
> - P/E: 14 × 2.50 = **$35.00**
> - P/B: 2.2 × 14 = **$30.80**
> - P/S: 0.8 × 40 = **$32.00**
>
> The estimates range from about $31 to $35. Analysts adjust for differences in growth, risk, and profitability between the company and its peers.

**Advantages:** simple, market-based, widely used. **Disadvantages:** truly comparable companies are hard to find; if the whole sector is mispriced, so is the estimate; accounting differences distort multiples.

## 2.8 Duration (LOS B.2.f)

**Duration** measures a bond's **sensitivity to changes in interest rates**. **Macaulay duration** is the weighted average time (in years) until the bond's cash flows are received, using the PV of each cash flow as the weight.

**Macaulay duration = Σ [t × PV(CFₜ)] ÷ Bond price**
**Modified duration = Macaulay duration ÷ (1 + yield per period)**
**% change in bond price ≈ –Modified duration × change in yield**

> **Example 2.6: Duration**
> A 3-year bond with an 8% annual coupon, yield 8%, price $1,000:
>
> | Year | Cash flow | PV at 8% | t × PV |
> |---|---|---|---|
> | 1 | 80 | 74.07 | 74.07 |
> | 2 | 80 | 68.59 | 137.17 |
> | 3 | 1,080 | 857.34 | 2,572.02 |
> | Total | | 1,000.00 | 2,783.26 |
>
> Macaulay duration = 2,783.26 ÷ 1,000 = **2.78 years**; modified duration = 2.78 ÷ 1.08 = **2.58**.
>
> For the 10-year 7% bond in Example 2.2 (price $932.90 at 8%): Macaulay duration = 7.42 years; modified duration = 6.87. If yields rise to 9%, the estimated price change is –6.87 × 1% ≈ –6.87%, or about –$64 (to about $869); the actual price is $871.65. The difference is due to **convexity**: duration slightly overstates price falls and understates price rises for large rate changes.

**Duration rules:** duration is longer (more interest rate risk) for **longer maturities**, **lower coupons**, and **lower yields**. A zero-coupon bond's duration equals its maturity. Managers **match the duration** of assets and liabilities to **immunize** against interest rate changes.

## 2.9 Taxes and financing decisions (LOS B.2.g)

- **Interest is tax-deductible**; dividends are not. The after-tax cost of debt = kd × (1 – t), which makes debt cheaper than equity.
- The **interest tax shield** = Interest × tax rate increases the value of a leveraged firm (Modigliani-Miller with corporate taxes), up to the point where expected financial distress costs offset it (trade-off theory, Topic 4).
- **Leasing** may transfer tax benefits (depreciation) to the party that can use them best (Topic 5).
- **Preferred dividends** are paid from after-tax income, so preferred stock is costlier than debt to the issuer; in some jurisdictions corporate investors receive a dividends-received deduction, making preferred stock attractive to them.
- Changes in tax rates or rules (e.g., limits on interest deductibility) change the relative attractiveness of debt.

## 2.10 Leases, convertibles, and warrants (LOS B.2.o)

**Leases** allow the use of assets without buying them. Under ASC 842 and IFRS 16, lessees recognize most leases on the balance sheet (a right-of-use asset and a lease liability; see Part 1, Section A). Financially, leasing is a form of debt financing; the lease-versus-buy analysis is in Topic 5.
- Advantages: conserves cash, 100% financing, flexibility and protection against obsolescence (short leases), possible tax benefits, convenience (maintenance included).
- Disadvantages: often a higher implicit cost, loss of residual value, contractual commitments.

**Convertible securities** (bonds or preferred stock) can be exchanged for a fixed number of common shares.
- **Conversion ratio** = number of shares received per bond; **conversion price** = par value ÷ conversion ratio.
- **Conversion value** = conversion ratio × current share price.
- A convertible bond's value is at least the higher of its **straight bond value** (value as ordinary debt, the "floor") and its **conversion value**; it usually trades above both (**conversion premium**).
- Advantages to the issuer: lower coupon than straight debt; a way to issue equity at a price above today's (deferred equity); fewer covenants. Disadvantages: dilution if converted; if the share price does not rise, the company is left with debt.

> **Example 2.7: Convertible bond**
> Jizan Telecom issues $1,000 convertible bonds with a conversion price of $40 → conversion ratio = 1,000 ÷ 40 = **25 shares**. The share price is $36, so the conversion value = 25 × 36 = **$900**. The straight bond value is $950, and the convertible trades at $1,020: conversion premium = 1,020 – 900 = $120 (13.3% over conversion value). Conversion value exceeds par once the share price is above the $40 conversion price; it would exceed today's market price of the bond ($1,020) only above $40.80 (1,020 ÷ 25). While the bond trades at a premium over conversion value, holders normally keep (or sell) the bond rather than convert; conversion is usually triggered by a call or happens at maturity.

**Warrants** give the holder the right to buy shares from the **company** at a fixed **exercise price** for a set period (often several years). They are usually attached to bonds or preferred stock as a "sweetener" to lower the interest rate.
- Intrinsic value of a warrant = (Share price – Exercise price) × shares per warrant (if positive).
- When exercised, the company issues **new shares** and receives cash (unlike traded options, which are between investors), causing dilution.
- *Example:* a warrant to buy 1 share at $30 when the share price is $38 has an intrinsic value of $8; if it trades at $10, the $2 difference is its time value.

## 2.11 Inflation, interest rates, and prices (LOS B.2.p)

- **Interest rates rise with expected inflation** (Fisher relationship): lenders demand compensation for the loss of purchasing power.
- **Rising inflation → rising interest rates → falling bond prices** and usually falling stock prices (higher discount rates; uncertainty about real earnings).
- Inflation **erodes the value of fixed payments** (fixed-coupon bonds, fixed preferred dividends); borrowers with fixed-rate debt benefit from unexpected inflation, lenders lose.
- **Inflation-indexed bonds** (e.g., US Treasury Inflation-Protected Securities) adjust principal for inflation, protecting real returns.
- For companies: inflation raises replacement costs and working capital needs, distorts reported profits (Section A, Topic 5), and increases the cost of capital; companies with **pricing power** can pass costs to customers.

---

## 2.12 Exam traps

1. An **upward-sloping** yield curve is normal; an **inverted** curve often precedes a recession.
2. **Cumulative** preferred dividends in arrears must be paid before common dividends.
3. Bond prices move **inversely** with yields; coupon < yield → discount bond.
4. For **semiannual** bonds, halve the coupon and the rate and double the periods.
5. Constant growth model uses **D₁** (next year's dividend), not D₀; requires g < k.
6. In refunding analysis, discount savings at the **after-tax cost of new debt**.
7. **Modified duration** × change in yield ≈ % price change (with a negative sign).
8. Conversion value = conversion ratio × share price; conversion price = par ÷ conversion ratio.
9. Exercising **warrants** creates new shares; exercising exchange-traded options does not.

---

## Key takeaways
- The yield curve reflects expectations, liquidity premiums, and market segments; its shape guides financing choices.
- Common stock, preferred stock, and bonds differ in risk, return, control, and tax treatment; bond indentures define features such as covenants, call and conversion provisions, and security.
- Securities are valued as the PV of expected cash flows: bonds with coupons and par, preferred stock as a perpetuity, common stock with constant or multi-stage growth models; relative multiples provide a market-based cross-check.
- Duration measures interest rate sensitivity.
- Taxes favor debt; leases, convertibles, and warrants are useful hybrid financing tools.
- Inflation raises interest rates and lowers the value of fixed-income securities.
