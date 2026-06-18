---
name: football-prediction-summary-review
description: Review and record the overall performance of football prediction batches, including match-direction accuracy, exact-score accuracy, pick hit rate, stake-weighted profit/loss, ROI, strategy lessons, and next-adjustment notes. Use when the user asks to evaluate yesterday's predictions, summarize prediction accuracy, compare recommendations against final scores, record overall prediction review, or maintain a separate prediction-performance table rather than an actual betting ticket ledger.
---

# Football Prediction Summary Review

## Overview

Use this skill to review a batch of predictions as a forecasting product. It answers: "How good was the prediction plan overall?" rather than "How did one ticket settle?"

Do not use this skill for individual bet-ticket extraction or settlement. Use `football-betting-review` for actual placed tickets and settlement ledger entries.

## Workflow

1. Identify the prediction batch:
   - prediction date
   - review date
   - competition and match scope
   - recommendation rows or chat summary being reviewed
2. Gather final results from reliable current sources when results are not provided.
3. Compare predictions with outcomes:
   - match-direction hit rate, such as correct winner/underdog-cover/main script
   - exact-score hit rate
   - recommended-pick hit rate
   - high-odds or scoreline branch hit rate
4. Calculate stake-weighted performance when suggested stakes or a hypothetical staking plan is available:
   - total stake
   - total return
   - net profit/loss
   - ROI
5. Write one row to the prediction summary workbook using the table tool.
6. Summarize the lesson in chat: what worked, what failed, and what should change next time.

## Table Contract

Write overall prediction reviews to:

`outputs/football_betting/足球预测总复盘表.xlsx`

Use the repository tool for writes:

```bash
node scripts/football_tables_tool.mjs append --table prediction_summary --records-json '[{...}]'
```

Do not write directly to the workbook.

## Record Shape

Follow the schema in `references/workbook_schema.md`.

At minimum, record:

- `prediction_date`
- `review_date`
- `scope`
- `match_direction_record`
- `exact_score_record`
- `pick_record`
- `total_stake`
- `total_return`
- `net_profit`
- `roi`
- `summary`
- `next_adjustment`

If the review is only qualitative, set stake fields to blank and still record the accuracy fields and lesson.

## Review Rules

- Treat actual placed-ticket profit separately from hypothetical plan profit.
- Count a split recommendation honestly. Example: "让平/让负双选" against a draw with the favorite -1 counts one winning branch and one losing branch.
- Separate mainline picks from speculative high-odds branches.
- Use `0/N` rather than vague phrases when a metric has a clear denominator.
- If final scores are not verified, say so and do not write the row until verified.
