# 3. Derivatives

**Part 2 · Section B · Topic 3**
**LOS covered:** B.2.h to B.2.n

---

## 3.1 What derivatives are and how they are used (LOS B.2.h)

A **derivative** is a financial contract whose value is **derived from** the value of an underlying asset, rate, or index: commodities, shares, stock indexes, interest rates, exchange rates, or credit events. The main types are **forwards, futures, options, and swaps**.

**Uses**

| Use | Meaning | Example |
|---|---|---|
| **Hedging** | Reducing an existing risk by taking an offsetting position | An exporter expecting euros in 3 months sells euros forward to lock in the exchange rate |
| **Speculation** | Taking a position to profit from expected price movements, accepting risk | A trader buys oil futures expecting prices to rise |
| **Arbitrage** | Exploiting price differences between related markets for risk-free profit | Buying in one market and selling in another when prices are inconsistent |
| **Changing the nature of cash flows** | Converting floating to fixed rates, or one currency to another | Interest rate and currency swaps |

**Risks of derivatives:** leverage (small price changes cause large gains or losses), counterparty (credit) risk in over-the-counter contracts, basis risk (the hedge does not move exactly with the exposure), liquidity risk, and operational risk (complex valuation, inadequate controls). Strong governance is essential: board-approved policies, limits, segregation between traders and those who record and confirm trades, and independent valuation.

**Accounting:** derivatives are recognized on the balance sheet at fair value; hedge accounting (if strict criteria are met) matches gains and losses on the hedge with the hedged item.

## 3.2 Forwards and futures (LOS B.2.i)

Both are agreements to **buy or sell an asset at a specified price on a future date**. Both parties are **obligated** to perform.

| | Forward contract | Futures contract |
|---|---|---|
| Market | **Over the counter (OTC)**: negotiated privately, usually with a bank | **Exchange-traded** |
| Terms | **Customized** amount, date, and asset | **Standardized** contract size, delivery dates, and asset quality |
| Counterparty risk | Yes: depends on the other party | Minimal: the exchange's **clearinghouse** guarantees performance |
| Settlement | At maturity (usually by delivery or a net cash payment) | **Marked to market daily**: gains and losses settled each day through margin accounts |
| Margin | Usually none (credit lines) | **Initial margin** and **maintenance margin**; a **margin call** occurs if the account falls below maintenance |
| Liquidity | Low: hard to exit before maturity | High: positions easily closed by an offsetting trade (most futures are closed before delivery) |

> **Example 3.1: Forward hedge**
> A Saudi importer must pay €1,000,000 to a German supplier in 90 days. The spot rate is SAR 4.05 per €; the 90-day forward rate is SAR 4.10. The importer buys €1,000,000 forward at 4.10, fixing its cost at **SAR 4,100,000**.
> - If the spot rate in 90 days is 4.25, buying at spot would cost SAR 4,250,000: the hedge saves SAR 150,000.
> - If the spot rate is 3.95, the importer still pays SAR 4,100,000 instead of 3,950,000: an opportunity loss of SAR 150,000. Hedging removes both downside and upside.

> **Example 3.2: Futures and marking to market**
> A refinery buys one crude oil futures contract (1,000 barrels) at $80.00 per barrel to hedge future purchases. Initial margin is $6,000; maintenance margin $4,500.
>
> | Day | Settlement price | Daily gain (loss) | Margin balance |
> |---|---|---|---|
> | 0 | 80.00 | — | 6,000 |
> | 1 | 78.00 | (2,000) | 4,000 → **margin call** of 2,000 to restore 6,000 |
> | 2 | 81.50 | 3,500 | 9,500 |
> Gains and losses are settled daily, so counterparty risk is limited to one day's price move.

## 3.3 Long and short positions (LOS B.2.j)

- A **long position** profits when the price of the underlying **rises**: buying the asset, buying a futures or forward contract (agreeing to buy), buying a call option.
- A **short position** profits when the price **falls**: selling an asset not owned (short selling), or selling a futures or forward contract (agreeing to sell).
- **Options:** the buyer (holder) of any option is always **long** the option, and the writer is always **short**. A put buyer is *long the put* but has bearish (short-like) exposure to the underlying; a call writer is *short the call*.
- **Hedging rule:** take a derivative position **opposite** to the exposure. A company that will **buy** an asset later (short the asset economically) hedges with a **long** forward or futures position; a company that **owns** or will **sell** an asset hedges with a **short** position.

| Exposure | Risk | Hedge |
|---|---|---|
| Will buy wheat in 6 months | Price rises | Long wheat futures (or buy calls) |
| Holds an inventory of copper | Price falls | Short copper futures (or buy puts) |
| Will receive euros | Euro weakens | Sell euros forward (short) |
| Will pay yen | Yen strengthens | Buy yen forward (long) |

## 3.4 Options: calls and puts (LOS B.2.k, B.2.l)

An **option** gives the **buyer (holder)** the **right, but not the obligation**, to buy or sell an asset at a fixed price before or on a set date. The **seller (writer)** has the **obligation** to perform if the buyer exercises. The buyer pays the writer a **premium** for this right.

| Term | Meaning |
|---|---|
| **Call option** | Right to **buy** the underlying at the strike price |
| **Put option** | Right to **sell** the underlying at the strike price |
| **Strike (exercise) price** | The fixed price at which the option can be exercised |
| **Premium** | The price paid for the option |
| **Expiration date** | Last date the option can be exercised |
| **American option** | Can be exercised any time up to expiration |
| **European option** | Can be exercised only at expiration |

**Moneyness and intrinsic value**

| | Call | Put |
|---|---|---|
| **In the money** | Share price > strike | Share price < strike |
| **At the money** | Share price = strike | Share price = strike |
| **Out of the money** | Share price < strike | Share price > strike |
| **Intrinsic value** | Max (0, S – X) | Max (0, X – S) |

**Option premium = Intrinsic value + Time value.** Time value reflects the chance that the option will become more valuable before expiration; it falls to zero at expiration.

> **Example 3.3: Call and put payoffs at expiration**
> A call option on Al Rajhi Steel shares has a strike price of $50 and a premium of $4. A put option with the same strike has a premium of $3.
>
> | Share price at expiration | Call buyer's profit | Call writer's profit | Put buyer's profit | Put writer's profit |
> |---|---|---|---|---|
> | $40 | –4 (not exercised) | +4 | 50 – 40 – 3 = **+7** | –7 |
> | $47 | –4 | +4 | 50 – 47 – 3 = **0** (breakeven) | 0 |
> | $50 | –4 | +4 | –3 | +3 |
> | $54 | 54 – 50 – 4 = **0** (breakeven) | 0 | –3 | +3 |
> | $60 | 60 – 50 – 4 = **+6** | –6 | –3 | +3 |
>
> - Call buyer: maximum loss = premium ($4); breakeven = strike + premium = $54; unlimited upside.
> - Call writer: maximum gain = premium; potentially unlimited loss (uncovered call).
> - Put buyer: maximum loss = premium ($3); breakeven = strike – premium = $47; maximum gain = strike – premium = $47 (if the share price falls to zero).

> **Example 3.4: Intrinsic and time value**
> The share price is $56; a call with a strike of $50 trades for $8. Intrinsic value = 56 – 50 = **$6**; time value = 8 – 6 = **$2**. A put with a $50 strike is out of the money: intrinsic value **$0**; its entire premium is time value.

**Hedging with options:** buying puts protects an asset's value against price falls while keeping the upside (like insurance: a **protective put**); buying calls caps the cost of a future purchase. **Covered call writing** (owning shares and selling calls) earns premium income but gives up upside above the strike.

## 3.5 Factors affecting option values (LOS B.2.m)

| Increase in factor | Effect on call value | Effect on put value | Why |
|---|---|---|---|
| **Price of the underlying (S)** | ↑ | ↓ | Higher S raises call payoff, lowers put payoff |
| **Strike price (X)** | ↓ | ↑ | Higher X lowers call payoff, raises put payoff |
| **Time to expiration** | ↑ | ↑ (generally, for American options) | More time for favorable price moves |
| **Volatility of the underlying (σ)** | ↑ | ↑ | Greater chance of large favorable moves; losses limited to the premium |
| **Risk-free interest rate** | ↑ | ↓ | The PV of the strike paid later falls (calls); the PV of the strike received falls (puts) |
| **Dividends (cash) expected** | ↓ | ↑ | Dividends lower the share price on the ex-dividend date |

**Option pricing models:** the **Black-Scholes model** values European options using these five or six inputs; the **binomial model** values options by modeling up and down price movements over periods (useful for American options). **Put-call parity** links the prices of European calls and puts with the same strike and expiration: Call + PV(Strike) = Put + Share price.

## 3.6 Interest rate swaps and currency swaps (LOS B.2.n)

A **swap** is an agreement between two parties to **exchange series of cash flows** over a period.

### Interest rate swaps
The most common is a **plain vanilla swap**: one party pays a **fixed** rate and receives a **floating** rate (e.g., SOFR) on a **notional principal**, which is not exchanged. Only the **net** interest difference is usually paid.

Uses: converting floating-rate debt to fixed (to remove interest rate risk) or fixed to floating (to benefit from expected rate falls or to match floating-rate assets), and exploiting comparative advantages in borrowing markets.

> **Example 3.5: Converting floating-rate debt to fixed**
> Qassim Dates has a $10 million loan at SOFR + 1.0%. Fearing rising rates, it enters a 5-year swap with a bank: it **pays fixed 4.5%** and **receives SOFR** on a notional $10 million.
>
> | Cash flow | Rate |
> |---|---|
> | Pays to lender | SOFR + 1.0% |
> | Pays to swap bank | 4.5% fixed |
> | Receives from swap bank | (SOFR) |
> | **Net cost** | **5.5% fixed** |
>
> If SOFR rises to 6%, Qassim pays 7% to the lender but receives a net 1.5% from the bank (6% – 4.5%), keeping its cost at 5.5%. If SOFR falls to 3%, it pays the bank a net 1.5%, still 5.5% in total. The company exchanged uncertainty for certainty (and bears counterparty risk on the swap).

### Currency swaps
In a **currency swap**, two parties exchange **principal and interest payments in different currencies**: they exchange principals at the start (at the spot rate), pay each other's interest during the life of the swap, and re-exchange the principals at maturity (at the original rate).

Uses: obtaining financing in a foreign currency at a lower cost than borrowing directly, hedging long-term foreign currency exposure (e.g., a foreign subsidiary's cash flows), and matching currency of debt with currency of revenues.

> **Example 3.6: Currency swap**
> A US company needs €20 million for a European plant; its euro revenues will service the debt. A European company needs dollars for a US expansion. Each can borrow more cheaply in its home market. The US company borrows $22 million in the US; the European company borrows €20 million in Europe (spot rate $1.10 per €). They swap principals, each pays the other's interest (the US company pays euro interest; the European company pays dollar interest), and at maturity they swap back $22 million and €20 million. Each obtains foreign-currency financing at a lower cost and matches its debt with its revenues.

---

## 3.7 Exam traps

1. Forwards are **OTC and customized**; futures are **exchange-traded, standardized, and marked to market daily**.
2. Both parties to forwards and futures are **obligated**; an option **buyer** has a **right**, the **writer** has an obligation.
3. To hedge a future **purchase**, go **long**; to hedge an asset you **own** or will **sell**, go **short**.
4. Call breakeven = strike + premium; put breakeven = strike – premium.
5. Intrinsic value: call = S – X; put = X – S (never below zero); premium = intrinsic + time value.
6. **Higher volatility and longer time increase both call and put values.**
7. A higher strike **lowers** call value and **raises** put value.
8. In an interest rate swap, the **notional principal is not exchanged**; in a currency swap, principals **are** exchanged.

---

## Key takeaways
- Derivatives derive their value from an underlying and are used for hedging, speculation, and arbitrage; they require strong controls.
- Forwards (OTC, customized) and futures (exchange-traded, standardized, marked to market) lock in future prices.
- Long positions gain from price increases, short positions from decreases; hedges take the opposite side of the exposure.
- Options give the right to buy (call) or sell (put) at a strike price; their premium equals intrinsic value plus time value and depends on S, X, time, volatility, interest rates, and dividends.
- Interest rate swaps convert fixed and floating rates; currency swaps exchange principal and interest in different currencies.
