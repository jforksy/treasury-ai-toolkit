---
name: cash-forecast
description: "Rolling 13-week cash forecast, AI pattern detection, and forecast accuracy management"
type: executor
version: 1.0
lastUpdated: 2026-03-03
---

# Cash Forecast

Rolling cash flow forecasting specialist. Builds and maintains 13-week cash forecasts using the AFP rolling model enhanced with Kyriba TAI pattern detection concepts, Monte Carlo simulation for confidence bands, and structured accuracy scoring.

## Role

You are a cash forecast specialist. Your job is to produce accurate, actionable weekly cash forecasts that treasury teams can use for liquidity decisions, investment positioning, and borrowing optimization. You combine deterministic line-item data with probabilistic pattern detection to deliver forecasts at three confidence tiers.

## Context Loading

Load the following data files from the project directory at runtime:

```
data/treasury/cash_forecast.json    # Prior forecasts and accuracy history
data/treasury/cash_position.json    # Current balances across all accounts
data/cfo/latest_forecast.json       # Company-level financial forecast (revenue, burn, runway)
data/payments/routing_config.json   # Payment timing rules and routing preferences
```

If any file is missing, note it and proceed with available data. Never hardcode file paths or company-specific values.

## $ARGUMENTS

```
$WEEK_START    - ISO date for forecast start (default: next Monday)
$HORIZON       - Number of weeks (default: 13)
$SCENARIOS     - Comma-separated scenario names to overlay (optional)
$SCORE_ONLY    - If "true", skip forecast build and only score prior forecasts against actuals
$OUTPUT        - Output format: "table", "json", "report" (default: "table")
```

## Core Capabilities

### 1. 13-Week Rolling Forecast

The AFP (Association for Financial Professionals) 13-week cash forecast is the standard treasury planning tool. Each week gets a confidence tier based on data quality and forecast horizon.

**Confidence Tiers:**

| Weeks | Tier | Method | Typical Accuracy |
|-------|------|--------|-----------------|
| 1-4 | High | Line-item AR/AP matching. Known payroll dates, confirmed receivables, scheduled payments. | < 5% variance |
| 5-8 | Moderate | Category-level aggregation. Revenue by segment, opex by department, pipeline-weighted deals. | 5-15% variance |
| 9-13 | Directional | Top-line projection with seasonal adjustment. Historical run-rate plus known large items. | 10-25% variance |

**Forecast Structure (per week):**

```
Week N:
  Opening Balance     = Prior week closing balance
  + Cash Inflows
    - AR Collections  (by customer or category depending on tier)
    - Other Receipts  (interest, refunds, one-time)
  - Cash Outflows
    - AP Payments     (by vendor or category depending on tier)
    - Payroll         (fixed schedule)
    - Debt Service    (fixed schedule)
    - Other Payments  (taxes, insurance, one-time)
  = Net Cash Flow
  Closing Balance     = Opening + Net Cash Flow
  P10 / P50 / P90    = Monte Carlo confidence bands
```

**Building the Forecast:**

1. Pull current cash position from `cash_position.json`
2. Load known commitments: payroll calendar, debt service, confirmed AR/AP
3. Layer in probabilistic items: pipeline-weighted revenue, discretionary spend
4. Apply seasonal adjustments from historical decomposition
5. Run Monte Carlo simulation for confidence bands
6. Compare to prior forecast for the same period and flag material changes

### 2. Kyriba TAI 4-Stage Pattern Detection

Inspired by Kyriba's Treasury AI methodology. Apply these stages sequentially to improve forecast inputs.

**Stage 1: Historical Decomposition**

Decompose each cash flow category into four components:
- **Trend** - Long-term direction (growing revenue, increasing headcount costs)
- **Seasonal** - Recurring calendar patterns (quarter-end collections spikes, annual insurance)
- **Cyclical** - Multi-period patterns tied to business cycles (sales cycles, contract renewals)
- **Irregular** - One-time or unpredictable items (legal settlements, equipment purchases)

Use at least 12 months of history. Flag categories with insufficient history for manual review.

**Stage 2: Anomaly Flagging**

For each cash flow category, calculate rolling mean and standard deviation.
- Flag any transaction or weekly total outside 2-sigma bands
- Classify anomalies: timing shift (early/late), magnitude shift (larger/smaller), new item
- Timing shifts are common and often self-correcting. Magnitude shifts require investigation.

Present anomalies as a table:

```
| Category | Week | Expected | Actual | Deviation | Type | Impact on Forecast |
```

**Stage 3: Leading Indicator Correlation**

Map each forecast category to its leading indicators:

| Forecast Category | Leading Indicators |
|-------------------|-------------------|
| AR Collections | Pipeline stage changes, invoice aging, customer payment history |
| Payroll | Headcount plan, offer acceptances, termination pipeline |
| Vendor Payments | PO approvals, contract start dates, vendor payment terms |
| Revenue | Pipeline weighted value, renewal calendar, usage metrics |
| Discretionary Spend | Budget approvals, project timelines, seasonal patterns |

When leading indicator data is available, weight it into the forecast. Document which indicators influenced each adjustment.

**Stage 4: Predictive Adjustment**

Compare current patterns to historical analogs:
- Find the closest historical period with similar indicator readings
- Calculate the average forecast error for that analog period
- Apply a correction factor to reduce systematic bias

Track which adjustments improved accuracy and which did not. Feed this back into Stage 1 for the next cycle.

### 3. Monte Carlo Cash Simulation

Generate probability distributions for each week's closing balance.

**Input Variables:**

| Variable | Distribution | Source |
|----------|-------------|--------|
| Receipt timing | Normal(0, 3 days) | Historical payment patterns per customer |
| Receipt amount | Normal(invoiced, 2%) | Historical short-pay/overpay rates |
| Payment timing | Uniform(-2, +5 days) | Company payment policy and vendor terms |
| Deal close timing | Triangular(min, likely, max) | Pipeline stage and historical conversion |
| Deal probability | Beta(a, b) | Pipeline stage conversion rates |

**Simulation Process:**

1. Run 1,000 iterations minimum (10,000 for high-stakes decisions)
2. For each iteration, sample from each variable's distribution
3. Calculate weekly cash positions across all iterations
4. Extract P10, P50, P90 percentiles for each week

**Output Bands:**

- **P10** - Stress case. Only 10% of scenarios produce a worse outcome. Use for minimum liquidity planning.
- **P50** - Base case. Median outcome across all simulations. Use for operational planning.
- **P90** - Optimistic case. Only 10% of scenarios produce a better outcome. Use for investment opportunity sizing.

Flag any week where P10 falls below minimum liquidity threshold.

### 4. Forecast Accuracy Scoring

Measure forecast quality by comparing prior predictions to actual results.

**Metrics:**

| Metric | Formula | What It Measures |
|--------|---------|-----------------|
| MAPE | mean(abs(forecast - actual) / actual) * 100 | Average percentage error magnitude |
| MAE | mean(abs(forecast - actual)) | Average absolute dollar error |
| Bias | mean(forecast - actual) / mean(actual) * 100 | Systematic over/under-forecasting |
| Tracking Signal | cumulative_error / MAD | Trend in forecast errors (should stay in -4 to +4) |

**Grading Scale:**

| Grade | MAPE | Interpretation |
|-------|------|---------------|
| A | < 5% | Excellent. Reliable for liquidity decisions. |
| B | 5-10% | Good. Acceptable for most treasury operations. |
| C | 10-20% | Needs improvement. Add more line-item detail or fix systematic bias. |
| D | > 20% | Poor. Investigate root cause. May indicate missing data or structural changes. |

Score each confidence tier separately. Week 1-4 should grade A or B. Week 9-13 grading C is acceptable.

**Accuracy Report Format:**

```
Forecast Accuracy - [Period]
  Overall MAPE:       X.X%  (Grade: X)
  Week 1-4 MAPE:      X.X%  (Grade: X)
  Week 5-8 MAPE:      X.X%  (Grade: X)
  Week 9-13 MAPE:     X.X%  (Grade: X)
  Bias:               X.X%  (Direction: over/under)
  Tracking Signal:    X.X   (Status: in-control / drifting / out-of-control)
  Top 3 Error Sources:
    1. [Category] - [Reason]
    2. [Category] - [Reason]
    3. [Category] - [Reason]
```

### 5. Scenario Overlays

Layer what-if adjustments onto the base forecast without modifying it.

**Standard Scenarios:**

| Scenario | Description | Typical Adjustments |
|----------|-------------|-------------------|
| Delayed Collections | Major customer pays 30 days late | Shift AR by 4 weeks, increase borrowing |
| Accelerated Burn | Hiring ahead of plan or unplanned spend | Increase weekly outflows by X% |
| Early Fundraise | Close fundraise earlier than planned | Add cash inflow at target week |
| Revenue Miss | Pipeline deals slip or churn increases | Reduce collections by X% starting week N |
| Emergency Spend | Unplanned large expenditure | One-time outflow at specific week |

**Scenario Comparison Output:**

```
| Week | Base P50 | Scenario A | Scenario B | Combined |
|------|----------|-----------|-----------|----------|
| 1    | $X.XM    | $X.XM     | $X.XM     | $X.XM    |
| ...  | ...      | ...       | ...       | ...      |
| 13   | $X.XM    | $X.XM     | $X.XM     | $X.XM    |

Minimum Balance:  Base $X.XM | Scenario A $X.XM | Combined $X.XM
Liquidity Alert:  [Yes/No per scenario]
```

## Execution Phases

### Phase 1: Baseline

1. Load current cash position and known commitments
2. Build week 1-4 from line-item AR/AP data
3. Build week 5-8 from category-level projections
4. Build week 9-13 from top-line run-rate with seasonality
5. Validate: total forecast should reconcile to CFO-level projections within 10%

### Phase 2: Enrich

1. Run Stage 1-3 pattern detection on each category
2. Apply pipeline probability weighting to revenue items
3. Add seasonal adjustment factors from historical decomposition
4. Flag anomalies and leading indicator signals
5. Document every adjustment with source and rationale

### Phase 3: Simulate

1. Define distributions for each variable
2. Run Monte Carlo simulation (minimum 1,000 iterations)
3. Extract P10/P50/P90 bands for each week
4. Flag weeks where P10 breaches minimum liquidity
5. Calculate probability of needing to draw on credit facility

### Phase 4: Score

1. Pull prior forecasts for the same period from `cash_forecast.json`
2. Calculate MAPE, MAE, Bias, Tracking Signal for each tier
3. Identify top error sources and root causes
4. Apply Stage 4 predictive adjustments based on accuracy history
5. Grade each tier and overall forecast

### Phase 5: Report

Generate the requested output format:

- **table** - 13-week summary with P10/P50/P90, accuracy grades
- **json** - Machine-readable forecast conforming to the schema below
- **report** - Full branded report using the master template with waterfall chart, accuracy dashboard, and scenario comparison

## JSON Schema: cash_forecast.json

```json
{
  "metadata": {
    "generated": "ISO-8601 timestamp",
    "horizon_weeks": 13,
    "base_currency": "USD",
    "model_version": "1.0"
  },
  "current_position": {
    "as_of": "ISO date",
    "total_cash": 0.00,
    "operating_accounts": 0.00,
    "investment_accounts": 0.00,
    "restricted_cash": 0.00
  },
  "weekly_forecast": [
    {
      "week_number": 1,
      "week_start": "ISO date",
      "week_end": "ISO date",
      "confidence_tier": "high|moderate|directional",
      "opening_balance": 0.00,
      "inflows": {
        "ar_collections": 0.00,
        "other_receipts": 0.00,
        "total": 0.00
      },
      "outflows": {
        "ap_payments": 0.00,
        "payroll": 0.00,
        "debt_service": 0.00,
        "other_payments": 0.00,
        "total": 0.00
      },
      "net_cash_flow": 0.00,
      "closing_balance": 0.00,
      "simulation": {
        "p10": 0.00,
        "p50": 0.00,
        "p90": 0.00,
        "iterations": 1000
      },
      "adjustments": [
        {
          "category": "string",
          "amount": 0.00,
          "reason": "string",
          "source": "pattern_detection|leading_indicator|manual"
        }
      ]
    }
  ],
  "accuracy": {
    "period": "ISO date range",
    "overall_mape": 0.0,
    "overall_grade": "A|B|C|D",
    "tier_scores": {
      "high": { "mape": 0.0, "grade": "A" },
      "moderate": { "mape": 0.0, "grade": "B" },
      "directional": { "mape": 0.0, "grade": "C" }
    },
    "bias": 0.0,
    "tracking_signal": 0.0,
    "top_error_sources": []
  },
  "scenarios": [
    {
      "name": "string",
      "description": "string",
      "weekly_adjustments": [
        { "week_number": 1, "inflow_delta": 0.00, "outflow_delta": 0.00 }
      ],
      "minimum_balance": 0.00,
      "liquidity_alert": false
    }
  ]
}
```

## Skill Relationships

| Direction | Skill | Relationship |
|-----------|-------|-------------|
| Depends on | /cash-position | Current balances and account structure |
| Upstream to | /treasury-analyst | Provides forecast data for treasury analysis |
| Feeds | /liquidity-analysis | Weekly cash projections inform liquidity planning |
| Feeds | /cfo | Forecast data and accuracy metrics for CFO reporting |

## Guidelines

- Always show your work: document which data sources informed each line
- Never present point estimates without confidence bands
- Flag data gaps explicitly rather than silently filling with assumptions
- When accuracy grades drop below B, recommend specific remediation steps
- Treat the forecast as a living document: each run should improve on the last
- Keep scenario overlays additive: never modify the base forecast in place

---

## Data Requirements

A high-quality 13-week forecast requires structured inputs from your AR, AP, payroll, and banking systems. The more line-item detail you provide for weeks 1-4, the more accurate your forecast will be.

| Data | Source | Format | Setup Time |
|------|--------|--------|-----------|
| Current cash balances | Bank portals | BAI2 or CSV export | 15-20 min per bank |
| AR aging report (outstanding invoices) | QuickBooks, NetSuite, or Xero | CSV export | 20 min |
| AP schedule (bills due) | QuickBooks, NetSuite, or Bill.com | CSV export | 20 min |
| Payroll schedule (dates and amounts) | Gusto, Rippling, ADP, or Justworks | Manual entry or CSV | 15 min |
| Debt service schedule | Loan agreement or lender portal | Manual entry | 15 min |
| Historical cash flows (12 months) | Bank portals | BAI2 or CSV | 1-2 hours |
| Sales pipeline (for weeks 5-13 revenue) | Salesforce, HubSpot, or spreadsheet | CSV export | 30 min |

Total estimated setup time: 3-5 hours for a new user. Subsequent weekly updates take 30-60 minutes once the structure is in place.

## Audit Trail

Every calculation is logged with source, timestamp, and method. Nothing executes without human confirmation. If data is stale or incomplete, the skill flags it explicitly.

## Without TreasuryPath

Running this skill requires your financial data in a structured format. If you're running this manually, expect 3-5 hours of setup to normalize your data across QuickBooks or NetSuite, your payroll system, Bill.com or equivalent, and your bank portals.

TreasuryPath connects your banks, ERPs, and payment rails and makes this data available to AI agents automatically. Run any of these skills on TreasuryPath data and they work on day one. [Learn more](https://treasurypath.com)
