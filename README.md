# OKX Perpetual ETH Trading Guide: From Account Setup to Your First ETH-USDT-SWAP Position — Contract Specs, Leverage, Fees, Funding Rates, and Risk Controls All in One Place

If you've been around crypto long enough, you've probably heard the phrase "trade ETH with leverage" thrown around like it's the most natural thing in the world. Perpetual futures are how most people actually do that — and OKX has quietly become one of the deepest, most liquid places to trade ETH perpetuals. But "deep" and "liquid" don't tell you anything about how the contracts actually work, what they cost, or how not to blow up your account the first week.

This guide walks through the whole thing from the ground up: what OKX perpetual ETH contracts are, the exact specifications for each ETH perp variant, how fees work tier by tier, how to open and manage your first position, how funding rates eat into (or add to) your P&L, and the risk controls that keep you from getting liquidated on a random wick. By the end you should be able to place an ETH-USDT-SWAP trade with a clear picture of what you're actually paying for and what's protecting you.

## What Are OKX Perpetual ETH Contracts?

A perpetual futures contract is a derivative that lets you take a long or short position on an asset's price without ever owning the asset itself, and without an expiry date. Unlike traditional quarterly futures that settle on a specific day, perpetuals stay open as long as your margin covers the position. The mechanism that keeps the perpetual price anchored to the spot price is the funding rate — periodic payments exchanged between longs and shorts.

On OKX, ETH perpetuals come in three settlement flavors, and the one you pick changes your collateral currency, your contract size, and even your maker fee:

- **USDT-margined perpetuals (ETH-USDT-SWAP)** — settled in USDT, the most popular variant. You deposit USDT, you trade ETH price exposure, your P&L is in USDT. Contract size is 0.1 ETH per contract.
- **USD-margined perpetuals (ETH-USDC or ETH-USDG)** — settled in USDC, USDG, or USD depending on jurisdiction. Same exposure, slightly lower maker fee (0.018% vs 0.020%), leverage capped at 50x instead of 100x.
- **Crypto-margined perpetuals (ETH-USD perp)** — settled in ETH itself. Contract size is 100 USD. Useful if you want to keep your collateral in ETH and avoid stablecoin exposure entirely.

For most retail traders reading this, the USDT-margined ETH-USDT-SWAP is where you'll start. It has the deepest liquidity, the most intuitive P&L (denominated in a stablecoin), and the full 100x leverage ceiling if you ever want to live dangerously.

## OKX ETH Perpetual Contract Specifications

Here are the exact specs for the three ETH perpetual contracts on OKX, pulled from the official contract information page:

| Parameter | ETH-USDT-SWAP (USDT-margined) | ETH-USDC/USDG (USD-margined) | ETH-USD (Crypto-margined) |
| --- | --- | --- | --- |
| Symbol | ETHUSDT-PERP | ETHUSD-PERP | ETHUSD-PERP (inverso) |
| Underlying | ETH/USDT index | ETH/USD index | ETH/USD index |
| Settlement currency | USDT | USDC, USDG, or USD | ETH |
| Contract size | 0.1 ETH | 0.01 ETH | 100 USD |
| Tick size | 0.01 | 0.01 | 0.01 |
| Leverage | 0.01–100x | 0.01–50x | 0.01–100x |
| Trading hours | 24/7 | 24/7 | 24/7 |
| Funding interval | Every 8h (00:00, 08:00, 16:00 UTC) | Every 8h | Every 8h |
| Margin modes | Cross / Isolated | Cross / Isolated | Cross / Isolated |
| Position modes | One-way / Hedge | One-way / Hedge | One-way / Hedge |

A few things worth noticing. The USDT-margined contract is denominated in ETH units (0.1 ETH per contract), so 10 contracts = 1 ETH of exposure. The crypto-margined inverse contract is denominated in USD units (100 USD per contract), so your P&L is calculated back into ETH — meaning your collateral itself fluctuates with ETH price, which adds a second layer of risk. Tick size of 0.01 USDT means the smallest price increment is one cent, which matters when you're placing tight limit orders.

👉 [Open an OKX account with referral code CASH20 and start trading ETH perpetuals](https://okx.com/join/CASH20)

## Full OKX Futures Fee Tier Comparison (All VIP Levels)

Fees are where most perpetual traders quietly bleed money. OKX runs a tiered system that goes from "Regular" all the way up to VIP 9, and your tier is determined by whichever is higher: your total assets on the platform (in USD) or your 30-day futures trading volume. As of the April 8, 2026 update, the volume thresholds for VIP 1 through VIP 3 were lowered, making preferential rates accessible to more traders.

Here is the complete current fee schedule for ETH-USDT perpetual futures:

| Tier | Asset Requirement (USD) | OR 30-Day Futures Volume | Maker Fee | Taker Fee | Get This Rate |
| --- | --- | --- | --- | --- | --- |
| Regular | < $100,000 | < $5,000,000 | 0.0200% | 0.0500% |  [Start at Regular tier](https://okx.com/join/CASH20) |
| VIP 1 | ≥ $100,000 | ≥ $5,000,000 | 0.0160% | 0.0450% |  [Qualify for VIP 1](https://okx.com/join/CASH20) |
| VIP 2 | ≥ $200,000 | ≥ $10,000,000 | 0.0150% | 0.0360% |  [Qualify for VIP 2](https://okx.com/join/CASH20) |
| VIP 3 | ≥ $2,000,000 | ≥ $50,000,000 | 0.0100% | 0.0280% |  [Qualify for VIP 3](https://okx.com/join/CASH20) |
| VIP 4 | ≥ $5,000,000 | ≥ $200,000,000 | 0.0080% | 0.0270% |  [Qualify for VIP 4](https://okx.com/join/CASH20) |
| VIP 5 | ≥ $20,000,000 | ≥ $600,000,000 | 0.0050% | 0.0260% |  [Qualify for VIP 5](https://okx.com/join/CASH20) |
| VIP 6 | ≥ $50,000,000 | ≥ $1,000,000,000 | 0.0000% | 0.0250% |  [Qualify for VIP 6](https://okx.com/join/CASH20) |
| VIP 7 | ≥ $100,000,000 | ≥ $1,500,000,000 | -0.0020% | 0.0200% |  [Qualify for VIP 7](https://okx.com/join/CASH20) |
| VIP 8 | ≥ $250,000,000 | ≥ $2,000,000,000 | -0.0050% | 0.0200% |  [Qualify for VIP 8](https://okx.com/join/CASH20) |
| VIP 9 | ≥ $500,000,000 | ≥ $20,000,000,000 | -0.0050% | 0.0150% |  [Qualify for VIP 9](https://okx.com/join/CASH20) |

Two things jump out. First, the taker fee drops sharply from VIP 1 (0.0450%) to VIP 2 (0.0360%) — that's a meaningful cliff if you're an active trader knocking on the door of $10M monthly volume. Second, from VIP 6 upward the maker fee hits zero, and at VIP 7+ it goes **negative** — OKX literally pays you a rebate for providing liquidity. That's rare even among top exchanges.

For USDC-margined ETH perpetuals, the base maker fee is 0.0180% instead of 0.0200%, a small but real edge if you're primarily a maker-style trader.

## How to Trade ETH Perpetual on OKX — Step by Step

The actual mechanics of opening a position are straightforward. Here's the full sequence from a fresh account to a live ETH-USDT-SWAP trade.

**1. Create and verify your account**

Sign up using the referral code **CASH20** to lock in a 20% commission rebate on trading fees from day one. The rebate stacks on top of any VIP tier discounts you earn later, so there's no reason to skip it. Complete KYC verification — usually a few minutes for most jurisdictions.

👉 [Register on OKX with code CASH20 for the 20% fee rebate](https://okx.com/join/CASH20)

**2. Deposit USDT (or your chosen collateral)**

Go to the Assets page and deposit USDT via chain of your choice (Tron, ERC-20, Polygon, Arbitrum, etc.). Gas fees vary by network — pick the cheapest that your wallet supports. If you already hold USDC or ETH, those work too for the corresponding contract variants.

**3. Navigate to Perpetual Futures**

On the web app: Trade → Perpetual Futures. On mobile: Trade tab → swipe to Perpetual. You'll land on the default trading pair, which you'll want to change.

**4. Select the ETH-USDT-SWAP contract**

Use the pair selector at the top and search "ETH". You'll see ETH-USDT-SWAP listed along with ETH-USDC-SWAP and other variants. Pick the one matching your collateral.

**5. Set margin mode and leverage**

Choose between **isolated margin** (each position has its own ringfenced collateral — best for limiting risk per trade) and **cross margin** (all your trading account balance is shared as collateral across positions — more capital efficient but riskier if multiple positions go against you simultaneously). Then use the leverage slider to pick your multiplier. ETH-USDT-SWAP supports 0.01x up to 100x, but realistic ranges for new traders are 3x–10x.

**6. Choose order type and size**

- **Market order** — fills immediately at the best available price, pays taker fee (0.05%).
- **Limit order** — sits on the book until matched, pays maker fee (0.02%).
- **Stop-market / Stop-limit / Trailing stop** — for entries on breakout or for stop-loss exits.

Enter the number of contracts (remember, 10 contracts = 1 ETH for ETH-USDT-SWAP), then click **Open Long** (if you expect ETH price to rise) or **Open Short** (if you expect it to fall).

**7. Practice in Demo mode first**

Toggle on "Demo Trading" at the top of the platform. You get simulated funds to test the entire workflow without risking real money. Strongly recommended before your first real ETH position.

## Leverage and Margin Management for ETH Positions

Leverage on ETH perpetuals is a tool, not a flex. Picking the right number is the difference between a manageable trade and a liquidation event.

**Choosing your leverage tier**

OKX uses a tiered maintenance margin system. As your position size grows, your maximum allowed leverage decreases — large positions require a higher maintenance margin percentage, which acts as a built-in circuit breaker. For ETH-USDT-SWAP, you can use 100x on very small positions, but the leverage ceiling drops in tiers as your notional position grows. Check the "Max Lvg" indicator in the order panel before sizing up.

**Initial margin calculation**

For USDT-margined ETH perps:

$$\text{Initial margin} = \text{Number of contracts} \times \text{Contract size} \times \text{Mark price} / \text{Leverage}$$

Example: 100 contracts of ETH-USDT-SWAP at ETH price $3,500 with 10x leverage.

$$\text{Initial margin} = 100 \times 0.1 \times 3500 / 10 = 3{,}500 \text{ USDT}$$

That's $3,500 of margin controlling $35,000 of ETH exposure. A 10% ETH move against you wipes out the entire position.

**Margin modes — when to use which**

- **Isolated margin**: Best when you want a defined maximum loss per trade. If ETH-USDT goes to zero (hypothetically), you only lose the margin allocated to that specific position. Other positions and your account balance stay intact.
- **Cross margin**: Best when you have a portfolio of positions and want maximum capital efficiency. Risk: a single bad position can drain your whole account.

**Adjusting leverage on an open position**

You can adjust leverage on an open position by adding or removing margin (which changes your effective leverage) — useful for de-risking if a position moves into profit, or for extending runway if it moves against you.

👉 [Trade ETH-USDT-SWAP with isolated margin on OKX](https://okx.com/join/CASH20)

## Funding Rates Explained — The Hidden Cost of Holding ETH Perps

Trading fees are charged when you open and close. Funding fees are charged (or paid) while you hold. They're the mechanism that keeps the perpetual contract price anchored to the ETH spot price.

**The basic mechanic**

Every 8 hours (00:00, 08:00, and 16:00 UTC), OKX settles funding between longs and shorts:

- **Positive funding rate** → longs pay shorts. Happens when perp price is above spot (longs are aggressive).
- **Negative funding rate** → shorts pay longs. Happens when perp price is below spot (shorts are aggressive).

You only pay or receive funding if you hold an open position at the moment of settlement. Close the position one second before 00:00 UTC and you skip that cycle's funding. Open it one second after, and you skip it too. This is why funding-aware traders time entries and exits around settlement timestamps.

**The funding rate formula**

OKX calculates the funding rate every minute, but it's applied every 8 hours (for the standard ETH-USDT-SWAP cycle):

$$\text{Funding rate} = \text{clamp}\left[\frac{\text{Avg premium index} + \text{clamp}(\text{Interest rate} - \text{Avg premium index}, 0.05\%, -0.05\%)}{8/N}, \text{cap}, \text{floor}\right]$$

Where:
- Interest rate = 0.01% (fixed across all intervals)
- N = settlement interval in hours (8 for ETH-USDT-SWAP by default)
- Premium index = measures the gap between perp mark price and ETH spot index

**Funding fee calculation**

$$\text{Funding fee} = \text{Position value} \times \text{Funding rate}$$

For USDT-margined:

$$\text{Position value} = \text{Contracts} \times \text{Contract size} \times \text{Multiplier} \times \text{Mark price}$$

**Worked example**

You're long 100 ETH-USDT-SWAP contracts. ETH mark price is $3,500. Funding rate is +0.01%.

$$\text{Position value} = 100 \times 0.1 \times 1 \times 3500 = 35{,}000 \text{ USDT}$$

$$\text{Funding fee (you pay)} = 35{,}000 \times 0.01\% = 3.5 \text{ USDT}$$

Small per cycle, but it compounds. Holding the same position through three funding cycles per day at 0.01% costs you 10.5 USDT/day — about 0.03% of your notional per day. Over a week of a strong uptrend (when funding tends to stay positive), that's 0.21% — not trivial.

**Practical tip**: Always check the "Next estimated funding rate" on the order panel before opening large ETH positions. If the next funding is +0.05%, opening a long right before settlement means you immediately pay that rate. Waiting 30 seconds saves you the fee.

## Real Trading Example: ETH-USDT-SWAP Position Walkthrough

Let's walk through a complete ETH perp trade with real numbers so you can see how fees, funding, and P&L interact.

**Setup**

- Trader: Long ETH-USDT-SWAP
- Entry price: $3,400
- Exit price: $3,520
- Position size: 200 contracts (= 20 ETH notional)
- Leverage: 10x
- Initial margin: 200 × 0.1 × 3400 / 10 = 6,800 USDT
- Order type: Limit (maker) on entry, Market (taker) on exit
- Holding time: 16 hours (crosses 2 funding cycles)
- Funding rate at each cycle: +0.01%

**P&L calculation**

$$\text{Gross profit} = (3520 - 3400) \times 20 = 2{,}400 \text{ USDT}$$

$$\text{Entry fee (maker)} = 20 \times 3400 \times 0.02\% = 13.60 \text{ USDT}$$

$$\text{Exit fee (taker)} = 20 \times 3520 \times 0.05\% = 35.20 \text{ USDT}$$

$$\text{Funding paid (2 cycles)} = 2 \times (20 \times 3500 \times 0.01\%) = 14.00 \text{ USDT}$$

$$\text{Net profit} = 2400 - 13.60 - 35.20 - 14.00 = 2{,}337.20 \text{ USDT}$$

That's a 34% return on the 6,800 USDT margin in 16 hours — leveraged trading in a nutshell. The fees and funding combined cost you 62.80 USDT, which is about 2.6% of your gross profit. Manageable, but you can see how a smaller price move would have fees eating a much larger percentage of P&L.

**With the CASH20 20% rebate applied**

The rebate returns 20% of trading fees back to you:

$$\text{Rebate} = 20\% \times (13.60 + 35.20) = 9.76 \text{ USDT}$$

Adjusted net profit: $2,346.96. Small on one trade, but if you're doing 50 trades a month, that's nearly 500 USDT back in your pocket from the rebate alone.

## Risk Management for ETH Perpetual Traders

OKX has built-in protections, but they only work if you use them. Here are the systems and how to actually take advantage of them.

**Liquidation mechanics**

If your margin ratio drops below the maintenance threshold, OKX's engine automatically closes your position at the mark price. The maintenance margin requirement is tiered — bigger positions need a higher percentage. You'll get UI and mobile push notifications as your position approaches the liquidation zone, giving you time to add margin or close voluntarily.

**Mark price vs last price**

OKX uses a dual price mechanism. The **last price** is the most recent trade on the perp order book. The **mark price** is a weighted reference calculated from multiple exchanges' ETH spot prices plus the perp's premium index. Liquidations trigger off mark price, not last price — this protects you from getting liquidated by a single anomalous trade on the perp book. Always enable this in advanced settings if it's not on by default.

**Stop-loss and take-profit orders**

Set these for every position. OKX supports stop-market, stop-limit, and trailing stops. For ETH perps at 10x leverage, a stop-loss 5–8% away from entry is a reasonable starting point — far enough to avoid getting wicked out by normal volatility, close enough to cap your downside.

**The OKX Security Fund**

When a liquidated position can't be closed at the bankruptcy price (extreme market conditions), the Security Fund covers the gap. OKX publishes the fund's real-time balance and historical performance — one of the more transparent setups in the industry.

**Proof of Reserves**

OKX publishes Proof of Reserves audits verifying that all user collateral is fully backed 1:1. Worth checking periodically if you're parking significant capital on the exchange.

## Five Practical Ways to Cut Your ETH Perp Trading Fees

Knowing the fee structure is one thing. Actually paying less is another.

**1. Sign up with referral code CASH20**

This is the easiest, costs nothing, and applies from your first trade. The 20% commission rebate returns 20% of every trading fee back to your account. On a base taker fee of 0.05%, that effectively brings your rate to 0.04% — competitive with VIP 1 levels without needing to qualify.

👉 [Activate the 20% rebate with code CASH20](https://okx.com/join/CASH20)

**2. Hold OKB tokens**

OKX's native token OKB provides automatic fee discounts based on your balance, up to around 40% off. The discount applies to both spot and futures, and it updates dynamically as your OKB balance changes. For active ETH perp traders, the math often justifies holding OKB even accounting for token price risk.

**3. Default to limit orders when possible**

The maker/taker spread on ETH-USDT-SWAP is 0.03% (0.02% vs 0.05%) — a 2.5x difference per trade. On a $20,000 notional position, that's $4 vs $10 per side, $8 vs $20 round trip. Over hundreds of trades, defaulting to limit orders saves real money. The catch: you need execution patience, since limit orders might not fill if price runs away.

**4. Build toward VIP 1**

The Regular-to-VIP-1 jump requires either $100K in assets on the platform or $5M in 30-day futures volume. The asset threshold is the more accessible path for most traders. Once you cross $100K, your taker fee drops from 0.05% to 0.045% the next day. Combine with the CASH20 rebate and OKB discount, and your effective taker rate gets close to 0.03%.

**5. Consider USDC-margined contracts for maker-heavy strategies**

ETH-USDC-SWAP carries a base maker fee of 0.018% vs 0.020% for USDT-margined. It's a 10% reduction on maker fees specifically — meaningful if you're running a maker-heavy or algorithmic strategy. Leverage is capped at 50x instead of 100x, which most risk-aware traders should be fine with.

👉 [Open an OKX account and stack all fee discounts](https://okx.com/join/CASH20)

## OKX vs Binance vs Bybit for ETH Perpetuals

A quick reality check on how OKX stacks up against the other two heavyweights for ETH perpetual trading.

| Feature | OKX | Binance | Bybit |
| --- | --- | --- | --- |
| ETH-USDT perp maker fee (base) | 0.0200% | 0.0200% | 0.0200% |
| ETH-USDT perp taker fee (base) | 0.0500% | 0.0500% | 0.0550% |
| Max leverage on ETH | 100x | 125x | 100x |
| Funding interval | 8h | 8h | 8h |
| Demo trading mode | Yes | No | Yes |
| Negative maker fees (top VIP) | Yes (-0.005%) | Yes | Yes |
| Referral rebate for new users | Yes (20% via CASH20) | Limited | Limited |
| Proof of Reserves | Yes | Yes | Yes |
| Mobile app ETH perp experience | Excellent | Good | Good |

At the base tier, OKX matches Binance exactly and beats Bybit on taker fees. The differentiation shows up in the demo trading mode (useful for new ETH perp traders), the explicit 20% referral rebate (which neither Binance nor Bybit matches consistently across regions), and the VIP tier structure where OKX's VIP 9 taker fee of 0.0150% is among the lowest available anywhere.

## Common Mistakes New ETH Perpetual Traders Make

Most ETH perp losses for new traders aren't from bad market calls — they're from operational errors. A short list of the ones that hurt the most:

- **Trading at max leverage on day one**. 100x means a 1% ETH move against you wipes the position. ETH regularly moves 1% in 15 minutes. Start at 3x–5x until you've placed 50+ trades and understand how margin ratio behaves.
- **Ignoring the funding rate on long holds**. If you're holding an ETH long for a week during a strong uptrend, cumulative funding payments can eat 0.5%+ of your notional. That's the difference between a winning trade and a break-even one.
- **Using cross margin with multiple correlated positions**. Three ETH longs, three ETH-related altcoin longs, all in cross margin — when ETH dumps, all of them dump, and your whole account gets liquidated together. Use isolated margin per position until you understand correlation risk.
- **No stop-loss, just "I'll watch it"**. You won't watch it. You'll sleep. ETH will wick. Use stops.
- **Placing market orders by default**. The 0.03% maker/taker spread compounds fast. Unless you specifically need instant fills, use limits.
- **Forgetting about the rebate**. If you signed up via CASH20, the 20% rebate applies automatically — but verify it's showing in your fee summary under Settings. Sometimes binding the referral code requires an extra step depending on jurisdiction.

## Frequently Asked Questions

**What is the ETH-USDT-SWAP contract on OKX?**

It's a USDT-margined perpetual futures contract on ETH. Each contract represents 0.1 ETH of exposure, settled in USDT, with leverage up to 100x and no expiry date. Funding is settled every 8 hours.

**How much does it cost to open an ETH perpetual position on OKX?**

The trading fee at the Regular tier is 0.02% maker / 0.05% taker, applied on both entry and exit. With referral code CASH20, you get 20% of fees back as a rebate. Initial margin depends on your chosen leverage — at 10x, a 1 ETH position at $3,500 needs $350 of margin.

**How often is the funding rate charged on ETH perps?**

Every 8 hours, at 00:00, 08:00, and 16:00 UTC, for the standard ETH-USDT-SWAP. Some contracts may have 1h, 2h, or 4h cycles — check the contract info page for the specific pair. You only pay or receive funding if you hold an open position at settlement time.

**Can I trade ETH perpetuals on the OKX mobile app?**

Yes. The OKX iOS and Android apps support full ETH perp trading — order entry, leverage adjustment, margin management, stop-losses, funding rate notifications, and demo mode. The mobile experience is genuinely one of OKX's strengths.

**What's the minimum order size for ETH-USDT-SWAP?**

The minimum is 1 contract, which equals 0.1 ETH of notional exposure. Step size for orders is 1 contract.

**Is OKX safe for trading ETH perpetuals?**

OKX publishes Proof of Reserves, maintains a transparent Security Fund that covers liquidation gaps, uses a dual-price mechanism (mark price vs last price) to prevent malicious liquidations, and has tiered maintenance margin requirements that reduce maximum leverage as position size grows. As with any centralized exchange, the standard guidance applies: don't keep more capital on-exchange than you need for active trading.

## Should You Trade ETH Perpetuals on OKX?

If you've made it this far, you have a clear picture of what OKX perpetual ETH trading actually involves. The contract specs are well-defined, the fee structure is competitive at the base tier and genuinely excellent at upper VIP tiers, the funding rate mechanics are transparent, and the risk controls (mark price, Security Fund, tiered maintenance margin, demo mode) are real safety nets rather than marketing fluff.

The CASH20 referral code's 20% commission rebate is the single highest-leverage fee reduction available to a new trader — it costs nothing, applies from your first ETH perp trade, and stacks with every other discount you'll earn later. There's no scenario where skipping it makes sense.

Whether OKX is the right venue for your ETH perpetual trading comes down to your priorities. If you want the deepest ETH perp liquidity outside of Binance, transparent and competitive fees, a working demo mode, and a fee schedule that rewards volume progression — OKX checks those boxes. If you need 125x leverage on ETH specifically, Binance is the only major exchange that offers it (OKX caps at 100x). For everyone else, the difference is marginal, and OKX's combination of fee structure, demo trading, and rebate program tilts the comparison.

The right next step is to open the demo account, place 10–20 simulated ETH-USDT-SWAP trades, watch how funding and fees interact with P&L, and only then move real capital in. If you do that, the learning curve is gentle. If you skip it and go straight to 50x real ETH perps, the market teaches the same lessons — it just charges you for them.

👉 [Open your OKX account with code CASH20 and start with demo trading](https://okx.com/join/CASH20)

_Risk disclaimer: Trading perpetual futures involves substantial risk of loss and is not suitable for all investors. Leverage amplifies both gains and losses. Use stop-losses, maintain healthy margin ratios, and never trade with capital you cannot afford to lose. Always enable two-factor authentication for account security._
