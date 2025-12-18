# AI Training Portfolio - Financial Analysis

**Focus:** Quality control in financial calculations and accounting methodology

---

## Case Study 1: ROE Calculation Error

**Problem:** Asked to calculate ROA and ROE from financial statements. AI calculated ROA using average assets but ROE using only ending equity - methodological inconsistency.

**Given data:**
- Net Income: $136,000
- Average Total Assets: $550,000 (provided)
- Ending Equity: $250,000 (provided)
- Beginning Equity: not provided

**Initial calculation:**
```
ROA = $136,000 / $550,000 = 24.73% ✓
ROE = $136,000 / $250,000 = 54.40% ✗
```

**Issue:** If using averages for ROA, should use averages for ROE. Standard practice is:
```
ROE = Net Income / Average Equity
```

**Correct approach:**

Since Beginning Equity wasn't provided, three options exist:

1. Request the missing data (best)
2. Estimate: Beginning Equity ≈ $250,000 - $136,000 = $114,000
   - Average Equity = $182,000
   - ROE = 74.73%
3. Use ending equity with clear disclaimer about limitation

The 20 percentage point difference between methods matters for investment decisions and company comparisons.

**Key takeaway:** Financial ratios need consistent methodology. Using different approaches for similar metrics (ROA vs ROE) undermines the analysis. When data is missing, state it explicitly rather than proceeding with inconsistent methods.

---

## Case Study 2: Expense Accrual Allocation

**Problem:** Company reported September profit of $1,576. After month close, received invoice for $26.43 covering services from September 15 to October 14. AI initially wanted to book the entire amount to September.

**Invoice details:**
- Amount: $26.43
- Service period: Sept 15 - Oct 14 (30 days)

**Error identified:**
AI ignored the matching principle. Expenses should be recognized in the period when benefits are received, not based on invoice date.

**Correct allocation:**
```
Daily rate: $26.43 / 30 days = $0.881/day
September (15 days): $13.22
October (15 days): $13.21
```

**Impact:**
- Reported September profit: $1,576.00
- Adjustment: -$13.22
- Corrected profit: $1,562.78

**Why it matters:**
- Booking the full amount to September would overstate expenses by $13.21
- October would be understated by the same amount
- Distorts month-over-month trends
- Violates accrual accounting principles

**Key takeaway:** Cross-period transactions need proportional allocation based on service period, not invoice timing. This applies to subscriptions, insurance, consulting fees, and other services spanning multiple periods.

---

## Analysis approach

When reviewing AI-generated financial analysis, I check for:

**Data completeness**
- Are all required inputs available?
- What assumptions are being made?
- Should we request more information?

**Methodology consistency**
- Are similar metrics calculated using comparable methods?
- Do the approaches align with GAAP/IFRS standards?
- Are there internal contradictions?

**Accounting principles**
- Matching principle properly applied?
- Revenue/expense recognition timing correct?
- Period cutoff procedures followed?

**Transparency**
- Are limitations clearly stated?
- Are estimates vs. facts distinguished?
- Would a user understand the uncertainty level?

---

## Technical background

**Financial analysis:** Ratio analysis, financial modeling, accrual accounting, GAAP principles, period-end close procedures

**Technical skills:** Excel financial modeling, SQL, Python for data analysis

**Focus areas:** Data validation, methodology verification, quality control in AI-generated financial content

---

## Deliverables from these cases

- Quality control frameworks for financial ratio calculations
- Validation checklists for cross-period transactions
- Documentation of common AI errors in financial analysis
- Training feedback to improve model accuracy in accounting contexts

---

*These case studies demonstrate practical experience identifying and correcting methodological errors in AI-generated financial analysis, with focus on GAAP compliance and analytical consistency.*