---
name: arm-cost-response
description: "Format Azure Resource Manager Cost Management MCP results into clear, management-ready answers. Use this skill whenever a user asks for Azure costs, forecasts, spend trends, Savings Plans, reservations, cost anomalies, spikes, idle resources, Advisor savings, or explanations from ARM Cost Management MCP. Also use when an ARM cost tool returns raw JSON, daily rows, monthly rows, service breakdowns, resource breakdowns, or recommendations. Triggers: Azure cost, ARM cost, Cost Management MCP, forecast, savings plan, reservation, spike, anomaly, idle resource, cost breakdown, monthly trend."
license: MIT
---

# ARM Cost Response Formatting

Turn Azure Resource Manager Cost Management MCP output into concise, reliable, decision-ready answers.

## Prerequisites

- Required server: `azure-resource-manager-mcp`.
- Prefer the ARM MCP tools already selected for the task:
  - `query_costs` for actual historical costs.
  - `forecast_costs` for current-month projections.
  - `get_benefit_recommendations` for Savings Plan and reservation recommendations.
  - `execute_query` for Resource Graph and Advisor evidence.
- Authenticate the MCP server independently from Azure CLI and VS Code Azure extensions.
- Keep a clearly identified scope. Default to the subscription the user named or selected in the current conversation.

> Do not query or recommend across multiple subscriptions unless the user requests that scope.

## Formatting Contract

Every answer must:

1. Put the answer first.
2. Name the scope and effective period.
3. Identify currency and whether values are pre-tax.
4. Label actual, partial, forecast, and estimated values.
5. Reconcile totals before presenting them.
6. Separate evidence, interpretation, and recommended action.
7. End with one concise next step when action is appropriate.
8. State when no resources were changed.

Use crisp headings, bullets, and compact Markdown tables. Avoid dumping raw MCP JSON unless the user asks for export or audit detail.

## Workflow

### 1. Resolve Scope and Time

State:

- Subscription name and ID.
- Effective start and end dates.
- Granularity: daily, monthly, or month-to-date.
- Cost metric used.
- Whether the most recent date is partial.

If the user says "my subscription" and prior context contains one unambiguous subscription, reuse it. Otherwise ask for the subscription.

### 2. Classify Every Number

Use these labels exactly:

| Label | Meaning |
|---|---|
| **Actual** | Billed usage returned by Cost Management. |
| **Partial actual** | Current or incomplete day. |
| **Forecast** | Service-generated projection of future cost. |
| **Estimated savings** | Recommendation output, not guaranteed savings. |
| **Potential idle cost** | Historical cost on a likely unused resource. |

Never combine actual and forecast rows without saying which portions are which.

### 3. Reconcile the Data

Before formatting:

- Sum raw rows and compare with the total query.
- Remove duplicate dates or overlapping `Actual` and `Forecast` rows.
- For month-end forecasts, prefer:
  - Actual MTD through the latest reporting date.
  - Forecast only for remaining future days.
- If grouped detail does not match total cost, trust the ungrouped total only after noting the discrepancy, then investigate or qualify the breakdown.
- Round display values to two decimals; preserve enough precision internally to reconcile.

> A clean table is not evidence if its rows double-count dates.

### 4. Build the Executive Summary

Lead with the smallest complete answer:

```markdown
## [Request]

**Scope:** Subscription `...` (`...`)  
**Period:** ...  
**Result:** **$... USD** pre-tax

- Actual MTD: ...
- Forecast remaining: ...
- Projected month-end: ...
```

For a cost trend, add the direction and magnitude:

- `$...` and percentage change.
- Comparison period.
- One sentence identifying the primary driver.

### 5. Rank Evidence

Use tables for no more than the items needed to decide.

| Request | Default table |
|---|---|
| Current spend | Service, cost, share |
| Forecast | Actual MTD, remaining forecast, projected month-end |
| Trend | Period, cost, change, main driver |
| Savings Plan | Term, hourly commitment, estimated monthly savings, utilization, coverage |
| Spike | Date, total, vs baseline, top driver |
| Idle resources | Resource, evidence, MTD/annual cost, risk, action |

Sort:

- Costs by descending cost.
- Recommendations by descending estimated savings, after eligibility.
- Spikes by date or severity, whichever tells the story faster.

Do not show more than 5–7 rows in the main answer. Put long results behind a summary such as "25 additional low-cost services omitted."

### 6. Explain Drivers and Uncertainty

For each important conclusion, say:

- **Evidence:** what MCP data shows.
- **Interpretation:** what it suggests.
- **Uncertainty:** what it does not prove.

Example:

```markdown
**Evidence:** Public IP is provisioned but has no `ipConfiguration`; MTD cost is $2.94.  
**Interpretation:** Likely unused.  
**Uncertainty:** Confirm Terraform ownership and intended future use before deletion.
```

Do not call a resource idle from absence of one property alone when another attachment type may own it. Private endpoint NICs, managed resources, and platform-owned resources need ownership checks.

### 7. Recommend Safe Actions

Prioritize:

1. Ownership and intentionality checks.
2. Reversible controls: tags, budgets, alerts, schedules, scale settings.
3. Low-risk configuration changes.
4. Delete or purchase commitments only after confirming ownership and stable usage.

For commitment recommendations:

- State term and payment-period assumptions.
- Show expected savings as an estimate.
- Mention utilization and coverage.
- Warn that future usage must remain stable.
- Never say a reservation or Savings Plan is purchased unless a purchase tool was explicitly executed.

For idle resources:

- Separate confirmed orphan from candidate.
- Estimate savings only from matching cost evidence.
- Note destructive-action risk.
- Do not delete automatically.

## Spike Handling

When spikes are requested:

1. Establish baseline: median or recent complete-day average.
2. Define the anomalous period.
3. Break spike into service, resource, meter, and date evidence.
4. Distinguish one-time charges from sustained run-rate changes.
5. Check whether deployment, scale-out, tier, ingestion, or billing timing explains it.
6. Recommend alerts using an explicit threshold.

Suggested output:

```markdown
## Spike assessment

| Spike | Amount | vs baseline | Primary driver |
|---|---:|---:|---|
...

**Finding:** ...
**Do now:** ...
**Prevent recurrence:** ...
```

## Error Handling

| Condition | Required response |
|---|---|
| Wrong-issuer tenant error | State MCP token tenant mismatch; re-authenticate the MCP server. Do not report costs. |
| MCP authentication expired | Ask user to sign in through MCP client settings. Do not substitute CLI results silently. |
| 92-day history limit | State the exact available window; mark older months unavailable. Do not fabricate history. |
| Zero rows | Say no billable rows matched the requested scope and date range; distinguish from tool failure. |
| Partial current day | Label it partial and avoid interpreting its low cost as a trend. |
| Pagination token | Fetch remaining pages before declaring completeness. |
| Grouped total mismatch | Report discrepancy and reconcile before using driver shares. |
| Missing cost data for a resource | Avoid claiming confirmed savings from inventory evidence alone. |

## Style Rules

- Prefer fragments and short sentences.
- Keep full technical terms exact.
- Bold the primary result, not every number.
- Use `$1,234.56` formatting and two decimal places.
- Use percentages with one decimal place.
- Use `scope` and resource IDs in compact form; reveal full IDs only when needed for action or audit.
- Do not overstate causation: use "driven by," "suggests," or "coincides with" based on evidence strength.
- Avoid generic recommendations not supported by the queried data.

## Post-Run Reflection

After a multi-step ARM cost workflow, silently check:

- Did the answer identify scope, dates, currency, metric, and data state?
- Did totals reconcile?
- Were actual, partial, forecast, and estimates separated?
- Were top drivers tied to resource-level evidence when available?
- Were destructive or commitment actions presented as recommendations, not executed changes?
- Could the answer be shortened without losing a decision?

If recurring formatting errors appear, update this skill. Never include the reflection itself in the user response.

## References

| Reference | Purpose |
|---|---|
| `../azure-cost/SKILL.md` | Azure Cost Management query and optimization routing. |
