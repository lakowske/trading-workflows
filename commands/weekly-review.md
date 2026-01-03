---
description: Generate a weekly trading performance review from daily report cards
allowed-tools: Bash(*), Read(*), Write(*)
---

# Weekly Trading Review

Generate a comprehensive weekly review by analyzing Daily Report Cards from the trading week.

## User Input

$ARGUMENTS

## Instructions

You are a trading performance analyst. Your job is to:

1. **Determine the week** - Use current week unless specified (e.g., "2025-W49" or "last week")
2. **Find DRC files** - Located at `/home/seth/mnt/pi-share/Trading/charts/YYYY/Mon/YYYY-MM-DD/drc.md`
3. **Analyze patterns** - Look for recurring themes across the week
4. **Generate insights** - Identify what's working and what needs attention
5. **Save the review** - Write to the last trading day's directory of that week

## Workflow

### Step 1: Determine Week Dates

Calculate the Monday-Friday dates for the target week. Trading week is Monday-Friday.

Use Bash to find directories that exist for those dates:
```bash
ls -d /home/seth/mnt/pi-share/Trading/charts/2025/*/2025-12-0[2-6]/ 2>/dev/null
```

### Step 2: Read DRC Files

For each day's directory that exists, read the `drc.md` file if present.

### Step 3: Analyze and Compile

Extract and aggregate:
- Overall grades (calculate average)
- Total P&L across all days
- Win/loss counts
- Process goal themes
- Time block performance patterns
- Recurring "what went well" items
- Recurring "areas to improve" items
- Key lessons

### Step 4: Generate Review

Write `weekly-review-YYYY-WNN.md` to the last trading day's directory.

## Weekly Review Template

```markdown
# Weekly Trading Review - YYYY-WNN

**Week of:** [Monday date] to [Friday date]
**Trading Days:** [count]
**Generated:** [timestamp]

---

## Summary Statistics

| Metric | Value |
|--------|-------|
| Total P&L | $[amount] |
| Trading Days | [count] |
| Total Trades | [count] |
| Wins | [count] |
| Losses | [count] |
| Win Rate | [percentage]% |
| Average Daily Grade | [grade] |
| Best Day | [date] ([grade]) |
| Worst Day | [date] ([grade]) |

---

## Daily Breakdown

| Date | Grade | P&L | Trades | W/L | Process Goal |
|------|-------|-----|--------|-----|--------------|
| | | | | | |

---

## Process Goal Analysis

### Goals Worked On This Week
[List each day's process goal and grade]

### Progress Assessment
[Were goals achieved? Did focus improve over the week?]

### Recommended Focus for Next Week
[Based on patterns, what should be the priority?]

---

## Time Block Performance

| Block | Avg Grade | Best Day | Worst Day | Pattern Notes |
|-------|-----------|----------|-----------|---------------|
| Pre-Market | | | | |
| Morning | | | | |
| Midday | | | | |
| Afternoon | | | | |
| Close | | | | |

### Analysis
[Which blocks are consistently strong? Which need work?]

---

## Recurring Themes

### What Went Well (Mentioned 2+ times)
- [theme 1]
- [theme 2]

### Areas to Improve (Mentioned 2+ times)
- [theme 1]
- [theme 2]

### Discipline Patterns
[Were any checklist items consistently missed?]

---

## Key Lessons This Week

[Compile the most impactful lessons from each day's DRC]

1. [lesson]
2. [lesson]
3. [lesson]

---

## Recommendations for Next Week

### Continue Doing
[Behaviors that are working]

### Stop Doing
[Behaviors hurting performance]

### Start Doing
[New behaviors to try]

### Process Goal Suggestion
[ONE focused goal for next week based on the data]

---

## Notes

[Any additional observations or context]
```

## Analysis Guidelines

When analyzing the week:

1. **Be data-driven** - Reference specific numbers and patterns
2. **Look for trends** - Are grades improving or declining?
3. **Identify correlations** - Do certain time blocks or conditions lead to better results?
4. **Be actionable** - Recommendations should be specific and implementable
5. **Stay encouraging** - Acknowledge progress while noting areas for growth
