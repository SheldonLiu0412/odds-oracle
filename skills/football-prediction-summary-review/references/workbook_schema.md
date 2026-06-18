# Prediction Summary Workbook Schema

Use one row per reviewed prediction batch. A batch is usually a day, matchday, or explicitly grouped set of recommendations.

## Fields

- `record_time`: time this review row is written.
- `prediction_date`: date the prediction was made.
- `review_date`: date the prediction is reviewed.
- `competition`: competition name, such as `世界杯`.
- `scope`: concise match scope, such as `德国-库拉索；荷兰-日本；科特迪瓦-厄瓜多尔；瑞典-突尼斯`.
- `source_rows`: recommendation rows, chat turn, or source note used for the original predictions.
- `final_results`: final scores used for judging.
- `match_direction_record`: correct main match direction over total matches, such as `3/4`.
- `exact_score_record`: exact-score hits over total matches, such as `0/4`.
- `pick_record`: winning recommended picks over total picks, such as `3/8`.
- `mainline_record`: mainline or conservative picks record, such as `2/3`.
- `speculative_record`: high-odds, exact-score, or let-draw branch record, such as `0/3`.
- `total_stake`: total hypothetical stake for the reviewed plan.
- `total_return`: total return for the reviewed plan.
- `net_profit`: total_return minus total_stake.
- `roi`: net_profit divided by total_stake.
- `best_call`: strongest correct call.
- `worst_call`: clearest wrong call.
- `summary`: concise overall conclusion.
- `next_adjustment`: rule or weighting adjustment for future predictions.
- `sources`: final-score or review sources.
- `notes`: ambiguity, exclusions, and whether actual tickets differed from the plan.

## Counting Guidance

- A match direction can be correct even when the exact score is wrong.
- A branch pick is counted independently when the user could buy it separately.
- A two-leg parlay is counted as one pick for pick-record purposes and settled by its combined result.
- ROI should be based on the reviewed plan, not the user's actual tickets, unless the scope explicitly says it is actual-ticket ROI.
