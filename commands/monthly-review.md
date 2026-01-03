---
description: Generate a monthly trading performance review from daily report cards
allowed-tools: Bash(*), Read(*), Write(*)
---

# Monthly Trading Review

Generate a comprehensive monthly review by analyzing Daily Report Cards and Weekly Reviews.

## User Input

$ARGUMENTS

## Instructions

You are a trading performance analyst. Your job is to:

1. **Determine the month** - Use current month unless specified (e.g., "2025-12" or "November")
2. **Find all DRC files** - Located at `/home/seth/mnt/pi-share/Trading/charts/YYYY/Mon/YYYY-MM-DD/drc.md`
3. **Find weekly reviews** - Any `weekly-review-*.md` files in the month's directories
4. **Analyze trends** - Look for evolution and patterns across the month
5. **Save the review** - Write to the month's parent directory

## Workflow

### Step 1: Determine Month

Map the month to the three-letter abbreviation used in directory names:
- January → Jan, February → Feb, March → Mar, etc.

### Step 2: Find All Files

Use Bash to find all DRC and weekly review files:
```bash
find /home/seth/mnt/pi-share/Trading/charts/2025/Dec/ -name "drc.md" -o -name "weekly-review-*.md"
```

### Step 3: Read and Analyze

Read all DRC files and compile:
- All grades, P&L, trade counts
- Week-over-week trends
- Process goal progression
- Behavioral patterns

### Step 4: Generate Review

Write `monthly-review-YYYY-MM.md` to:
`/home/seth/mnt/pi-share/Trading/charts/YYYY/Mon/monthly-review-YYYY-MM.md`

## Monthly Review Template

```markdown
# Monthly Trading Review - [Month] YYYY

**Period:** [First date] to [Last date]
**Trading Days:** [count]
**Generated:** [timestamp]

---

## Executive Summary

[2-3 sentence overview of the month's performance]

---

## Monthly Statistics

| Metric | Value | vs Last Month |
|--------|-------|---------------|
| Total P&L | $[amount] | [+/-]% |
| Trading Days | [count] | |
| Total Trades | [count] | |
| Win Rate | [percentage]% | [+/-]% |
| Average Daily Grade | [grade] | |
| Best Week | W[NN] | |
| Worst Week | W[NN] | |

---

## Weekly Progression

| Week | P&L | Trades | Win Rate | Avg Grade | Notes |
|------|-----|--------|----------|-----------|-------|
| W[NN] | | | | | |
| W[NN] | | | | | |
| W[NN] | | | | | |
| W[NN] | | | | | |

### Trend Analysis
[Are things improving, declining, or stable? What's driving the trend?]

---

## Grade Distribution

| Grade | Count | Percentage |
|-------|-------|------------|
| A+ | | |
| A | | |
| B | | |
| C | | |
| D | | |
| F | | |

---

## Process Goal Evolution

### Goals Worked On
[List the major process goals from the month]

### Progress Made
[Which goals showed improvement?]

### Still Needs Work
[Which goals need continued focus?]

---

## Time Block Analysis

| Block | Avg Grade | % of Profit | Best Week | Trend |
|-------|-----------|-------------|-----------|-------|
| Pre-Market | | | | |
| Morning | | | | |
| Midday | | | | |
| Afternoon | | | | |
| Close | | | | |

### Insights
[Which times of day are most profitable? Which should be avoided?]

---

## Behavioral Patterns

### Strengths (Consistent across weeks)
[What behaviors appeared in "What Went Well" repeatedly?]

### Weaknesses (Recurring issues)
[What behaviors appeared in "Areas to Improve" repeatedly?]

### Discipline Score
[How often were checklist items completed? Any patterns?]

---

## Key Lessons Compilation

The most impactful lessons from this month:

1. [lesson]
2. [lesson]
3. [lesson]
4. [lesson]
5. [lesson]

---

## Month-End Assessment

### What Improved This Month
[Specific skills or behaviors that got better]

### What Declined This Month
[Areas where performance dropped]

### Biggest Win
[Best trade or best decision of the month]

### Biggest Lesson
[Most important insight gained]

---

## Goals for Next Month

Based on this month's data:

### Primary Process Goal
[ONE main focus for next month]

### Secondary Goals
1. [goal]
2. [goal]

### Specific Targets
- Daily Grade Target: [grade]
- Win Rate Target: [percentage]%
- Time Block Focus: [which block to improve]

---

## Notes

[Additional observations, market context, personal circumstances that affected trading]
```

## Analysis Guidelines

When generating the monthly review:

1. **Show progression** - How did the month evolve from start to end?
2. **Compare weeks** - What changed between weeks?
3. **Identify plateaus** - Are any areas stuck without improvement?
4. **Celebrate wins** - Acknowledge meaningful progress
5. **Be specific** - "Improved morning entries" is better than "did better"
6. **Set realistic goals** - Next month's targets should be achievable
