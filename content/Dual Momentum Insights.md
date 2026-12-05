---
category: Money and Career
subcategory: Investing & Market Research
publish: true
---
from ChatGPT in 2026-07 & Combined with doing back testing using the Python scripts that I had KIRO create

### My Prompt:
- (after a lot of back-and-forth about Dual Momentum and reviewing back testing results):

I guess it's tough to know whether or not to use it. If the Bull Market continues sounds like buy and hold is A LOT better than DM. But if the market turns, then DM wins. What is the thinking around when to use it and when NOT to use it?


### Response:

I actually think you've put your finger on the **single most important question** about Dual Momentum. It's not "Does it beat the S&P 500?" It's **"What problem am I trying to solve?"**

The answer depends on your objectives.

## There are really three investor mindsets

### 1. "I want the highest expected return."

If that's your goal, it's hard to argue against simply buying a broad U.S. index fund (or total market fund) and holding it for decades.

Historically, every timing strategy—including Dual Momentum—has periods where it underperforms a roaring bull market because it occasionally moves to bonds or switches to international stocks at the "wrong" time.

If you truly believe:

- you'll stay invested through a 50% drawdown,
    
- you won't panic sell,
    
- and your horizon is 20–30+ years,
    

then buy-and-hold is an incredibly tough benchmark to beat.

---

### 2. "I want a smoother ride."

This is where Dual Momentum becomes attractive.

Imagine these two hypothetical paths:

**Portfolio A**

```text
+10%
+15%
-52%
+35%
+20%
```

**Portfolio B**

```text
+8%
+12%
-18%
+16%
+10%
```

Portfolio A might end up with slightly more money after 25 years.

But many investors would sleep much better with Portfolio B because the worst loss is far smaller.

That's really Antonacci's pitch.

---

### 3. "I know I won't survive a 50% crash."

This is the most practical case.

Many people say they'll hold through a bear market.

Very few actually do.

The 2008 financial crisis and the COVID crash showed that many investors abandoned their plans at the worst possible time.

If Dual Momentum helps you stay invested because the drawdowns are less severe, it can produce **better real-world results**, even if its theoretical CAGR is only slightly higher—or occasionally lower.

---

## The tradeoff

This is how I think about it.

**Buy & Hold**

Pros:

- Simple
    
- Tax-efficient
    
- Lowest costs
    
- Usually wins in long, uninterrupted bull markets
    

Cons:

- You must endure very large drawdowns.
    

---

**Dual Momentum**

Pros:

- Much smaller drawdowns
    
- Lower volatility
    
- Rule-based (less emotional decision-making)
    

Cons:

- Can lag in strong bull markets
    
- More trades
    
- Potential tax consequences in taxable accounts
    
- Sometimes switches just before markets reverse
    

---

## The key insight

One thing I like about your backtest is that it illustrates something subtle.

Your CAGR wasn't dramatically higher:

```
8.98%

vs

8.68%
```

At first glance, that doesn't seem compelling.

But then:

```
Max Drawdown

-19.7%

vs

-50.8%
```

That's an enormous difference.

So the strategy isn't really saying:

> "I'll make you much richer."

It's saying:

> "I'll try to get you to approximately the same destination with a much less frightening journey."

---

## What do professionals do?

Interestingly, many institutional investors don't choose between buy-and-hold **or** tactical strategies.

They combine them.

For example:

```
70%
Buy & Hold

30%
Dual Momentum
```

or

```
50%
VTI forever

50%
Dual Momentum
```

That gives you:

- a permanent allocation to the U.S. market,
    
- some downside protection,
    
- and less regret if one approach outperforms the other.
    

---

## What would I do?

Given everything we've talked about over the past few weeks, I don't think I'd go "all in" on either approach.

You've told me that:

- you're investing a significant amount of money from the condo sale,
    
- you're planning to invest primarily in low-cost index funds,
    
- and you've taken the time to build and validate a backtesting framework.
    

That tells me you're comfortable following a disciplined process rather than chasing headlines.

If I were in your position, I'd be inclined to think of Dual Momentum not as a replacement for buy-and-hold, but as a **risk-management overlay**. For example, keep a meaningful core allocation in broad index funds that you never touch, and use Dual Momentum on another portion of the portfolio. That way:

- If the U.S. market has another decade like 2010–2020, you'll still participate substantially.
    
- If we experience another 2000–2002 or 2008-style bear market, the tactical portion has the opportunity to reduce losses.
    
- You avoid the regret of having committed 100% to the approach that happened to underperform over a particular cycle.
    

One final thought: I wouldn't decide based on which strategy had the highest CAGR in a backtest. I'd decide based on **which investment policy you can realistically follow for the next 20 years without abandoning it**. The best strategy is the one you'll stick with through both bull markets and bear markets. For many investors, consistency ends up mattering more than finding the mathematically "best" backtest.