---
description: Review today's trading session with charts and trades analysis
allowed-tools: Bash(*), Read(*), Write(*), Skill(tradingview-charts), image_read(*)
---

# Trading Session Retrospective

Perform a comprehensive post-session review of today's trading by analyzing charts, executed trades, and pre-market analysis to identify what went well and areas for improvement.

## User Request

$ARGUMENTS

## Workflow

### Step 1: Capture End-of-Day Charts

Capture TradingView charts to see what actually happened during the session:

```bash
tradingview-charts
```

Note the output directory where charts are saved (e.g., `/home/seth/mnt/pi-share/Trading/charts/2025/Dec/2025-12-08/`)

### Step 2: Extract Today's Trades

Pull today's trades from TopstepX:

```bash
topstep-trades --verbose
```

This will extract trades and save them to the same date directory as the charts.

### Step 3: Load Pre-Market Analysis (If Available)

Check if there's a pre-market analysis file from earlier today:

```bash
# Look for setup-analysis files from earlier today
ls -lt /home/seth/mnt/pi-share/Trading/charts/2025/Dec/YYYY-MM-DD/setup-analysis*.md | head -1
```

If found, read the pre-market analysis to understand what levels and conditions were identified before the session.

### Step 4: Analyze Charts

Read the chart images captured in Step 1 to understand the price action that occurred during the trading session.

For each timeframe, note:
- Key price levels that were tested
- Support/resistance interactions
- Trend development
- Volume patterns
- Where reversals or breakouts occurred

### Step 5: Calculate Trade Statistics

**IMPORTANT:** First, run the topstep-trade-stats calculator to get accurate performance metrics:

```bash
# Run the statistics calculator (uses 2.0x fee multiplier by default for TopstepX)
topstep-trade-stats /home/seth/mnt/pi-share/Trading/charts/2025/Dec/YYYY-MM-DD/topstep_trades.json
```

This provides comprehensive statistics including:
- **Overall Performance:** Total trades, win rate, winners/losers/breakeven
- **P&L Summary:** Gross profit/loss, total fees (2x for entry+exit), net P&L
- **Performance Metrics:** Profit factor, expectancy, avg winner/loser, risk:reward ratio
- **Direction Analysis:** Long vs Short performance with separate win rates and P&L
- **Streaks:** Max winning/losing streaks, current streak
- **Best/Worst:** Largest winner and loser

**Use these calculated statistics in your retrospective** - they are accurate and match the TopstepX platform.

### Step 6: Analyze Trade Patterns

Now read the trades JSON file to identify patterns and quality:

**Trade Patterns:**
- Identify clusters of trades (time, price level)
- Detect averaging into losers
- Spot revenge trading patterns
- Find over-trading sequences

**Trade Quality:**
- Which trades aligned with pre-market levels?
- Which trades were at good support/resistance?
- Which trades were counter-trend?
- Which trades showed good risk management?

### Step 7: Compare Trades to Chart Levels

Overlay the trades onto the chart analysis:

For each trade (or trade sequence):
1. **Where was the entry relative to key levels?**
   - At support/resistance?
   - Between levels (chasing)?
   - At extreme highs/lows?

2. **What was the market context?**
   - Trending or ranging?
   - High or low volatility?
   - Near session open/close?

3. **How did it align with pre-market analysis?**
   - Did it follow the plan?
   - Was it a planned setup?
   - Was it emotional/reactive?

### Step 8: Identify Patterns

**Winning Patterns (What to Repeat):**
- Specific entry techniques that worked
- Time of day patterns
- Setups that had good risk:reward
- Trades that followed the plan

**Losing Patterns (What to Avoid):**
- Common mistakes (averaging in, revenge trading)
- Counter-trend trades
- Poor timing (chasing, FOMO entries)
- Risk management failures

**Missed Opportunities:**
- Setups that formed but weren't taken
- Good risk:reward opportunities that were ignored
- Times when NOT trading would have been best

### Step 9: Create Retrospective Report

Generate a comprehensive review document saved to the same directory as charts and trades.

**File:** `trade-review-YYYY-MM-DD.md`

**Structure:**

```markdown
# Trade Review - [Date]

## Executive Summary
- Overall P&L
- Win rate
- Key patterns observed
- Main lessons learned

## Performance Metrics
**Use the output from topstep-trade-stats for accurate numbers:**
- Total trades, winners, losers, breakeven
- Gross profit/loss (from gross P&L)
- Total fees (2x fee multiplier accounts for entry+exit)
- Net P&L (should match TopstepX platform within $1)
- Profit factor (gross profit / gross loss)
- Expectancy (expected $ per trade)
- Average winner vs average loser
- Risk:Reward ratio
- By direction (long vs short with separate win rates and P&L)
- Streaks (max winning, max losing, current)

## Chronological Trade Analysis
Group trades into sessions/sequences and analyze each:

### Session 1: [Time Range]
- List trades with entry, exit, P&L
- What was happening on the charts
- What went well / what didn't
- Lessons from this sequence

## Pattern Analysis
### Winning Patterns (What to Repeat)
- Specific examples from today
- Why they worked
- How to recognize them forming

### Losing Patterns (What to Avoid)
- Specific examples from today
- Why they failed
- Warning signs to watch for

## Comparison to Pre-Market Analysis
- How well did you follow the plan?
- Which planned setups triggered?
- Which trades were off-plan?
- How accurate were the level predictions?

## Chart Alignment
For key trades, show how they aligned with technical levels:
- Winners: What made them good setups
- Losers: What warning signs were missed

## What Went Well ✅
Positive highlights from the session

## What Could Be Better ❌
Areas for improvement with specific examples

## Rules Followed / Violated
- Which trading rules were followed?
- Which rules were broken?
- Impact of rule violations

## Action Plan for Next Session
- Specific improvements to implement
- Rules to reinforce
- Setups to focus on
- Patterns to avoid

## Recommended Rules Updates
Based on today's patterns, suggest new or modified trading rules
```

### Step 10: Generate Visual Trade Map (Optional)

If helpful, create a simple markdown table showing trades on a timeline:

```
Time     | Direction | Entry   | Exit    | P&L    | Notes
---------|-----------|---------|---------|--------|------------------
08:31:17 | Long      | 25847.75| 25817.50| -$60.50| Bought resistance
...
```

## Analysis Guidelines

### Pattern Recognition

**Averaging Into Losers:**
- Multiple entries at same level
- Entries getting worse as price moves against
- All exit at same stop level

**Revenge Trading:**
- Rapid-fire trades after a loss
- Increasing position size after losses
- Trades within seconds/minutes after stopout

**Counter-Trend Trading:**
- Buying at resistance in downtrend
- Shorting at support in uptrend
- Fighting the larger timeframe direction

**Over-Trading:**
- High trade count (20+ trades)
- Trades clustered in short time periods
- Low win rate with many small losses

**Good Trading:**
- Entries at key levels
- Quick profit taking
- Following the plan
- Respecting stop losses

### Risk:Reward Analysis

For each trade setup type, calculate:
- Average entry to target distance
- Average entry to stop distance
- Actual R:R achieved
- Theoretical R:R if plan was followed

Identify setups with:
- **High R:R** (2:1 or better) - Focus on these
- **Low R:R** (1:1 or worse) - Avoid these

### Pattern Formation Recognition

Help the trader spot high-probability setups AS THEY FORM:

**Good Setup Characteristics:**
- Price at clear support/resistance
- Confluence of multiple timeframes
- Trend alignment
- Volume confirmation
- Risk:reward 2:1 or better

**Setup Warning Signs:**
- Chasing (price already moved)
- Between levels (no clear support/resistance)
- Counter-trend
- After big winner/loser (emotional)
- High-frequency trading (fatigue)

## Output Files

All files should be saved to: `/home/seth/mnt/pi-share/Trading/charts/YYYY/Mon/YYYY-MM-DD/`

1. **trade-review-YYYY-MM-DD.md** - Main retrospective document
2. Charts (already captured)
3. topstep_trades.json (already extracted)
4. setup-analysis files (from pre-market, if available)

**For Quick Stats (optional):**
```bash
# Get JSON output for scripting/parsing
topstep-trade-stats --json path/to/topstep_trades.json

# Adjust fee multiplier if needed (default is 2.0 for TopstepX)
topstep-trade-stats --fee-multiplier 1.0 path/to/topstep_trades.json
```

## Success Criteria

A good retrospective should:
1. ✅ Clearly identify 2-3 winning patterns to repeat
2. ✅ Clearly identify 2-3 losing patterns to avoid
3. ✅ Compare actual trades to pre-market plan
4. ✅ Show specific examples with chart references
5. ✅ Provide actionable rules for next session
6. ✅ Help trader recognize good setups forming in real-time

## Notes

- Be brutally honest but constructive
- Focus on patterns, not individual trade outcomes
- Use specific examples with timestamps and price levels
- Reference chart images where relevant
- Provide concrete, actionable recommendations
- Help build a library of "good trade" vs "bad trade" patterns
