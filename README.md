# Data release for the manuscript

**Manuscript:** *Railway Station Route Rescheduling under Disruptions: Bayesian Filtering and Preallocation-Guided Logic-Based Benders Decomposition*

This package contains the input data, generated disruption scenarios, and derived data used to produce the tables and figures in the submitted English manuscript. It does **not** contain source code, virtual environments, LaTeX files, logs, or unrelated development and calibration outputs.

## Contents

- `source_data/timetables/`: the 103 unique timetable files needed by the paper's formal evaluation and recorded training data.
  - 27 timetables are used in the formal evaluation.
  - 85 timetables are referenced by the training-label file: 9 in-case timetables and 76 other timetables.
  - The 9 in-case training timetables overlap with the 27 formal timetables, so 103 unique files are included.
- `source_data/training_labels.json`: the 510 training states used by the resource-ranking component, together with the recorded source-timetable paths and hashes.
- `source_data/timetable_manifest.csv`: the role of each released timetable (`formal_evaluation`, `training`, or both).
- `events/main_comparison_seed_2001_2005/`: 270 disruption scenarios for the main algorithm comparison. The information-condition and decision-budget analyses reuse the relevant 60 files from this directory.
- `events/independent_confirmation_seed_4001_4005/`: 270 independent disruption scenarios for confirmation analysis.
- `derived/figure_data/`: bottom-level workbooks for the route-plan, algorithm-comparison, closure-duration, station-layout, and single-decision-quality plots, together with decision-budget data.
- `derived/table_data/selected_routes.xlsx`: route data for the selected-train table.
- `derived/table_data/tables.md`: frozen summary values for the manuscript tables.
- `experiment_configs/`: frozen configurations for the main comparison, information conditions, decision budget, independent confirmation, and single-decision quality analyses.
- `experiment_summaries/`: frozen aggregate summaries for the main comparison, information conditions, decision budget, and independent confirmation analyses.
- `LICENSE`: attribution and license information for the benchmark source data.

## Data mapping

| Manuscript content | Released data |
|---|---|
| Route plan and selected route/decision tables | `derived/figure_data/route_plan_data.xlsx`; `derived/table_data/selected_routes.xlsx` |
| Algorithm comparison | `derived/figure_data/algorithm_comparison_data.xlsx`; `experiment_summaries/main_comparison.json` |
| Information-condition results | `experiment_summaries/information_conditions.json` |
| Closure-duration comparison | `derived/figure_data/closure_duration_comparison_data.xlsx`; `experiment_summaries/independent_confirmation.json` |
| Station layout | `derived/figure_data/station_layout_data.xlsx` |
| Decision-budget analysis | `derived/figure_data/decision_budget_data.xlsx`; `experiment_summaries/decision_budget.json` |
| Single-decision solution quality | `derived/figure_data/single_decision_quality_data.xlsx`; `experiment_configs/single_decision_quality.json` |
| Frozen table summaries | `derived/table_data/tables.md` |

The `source` worksheet in each figure workbook records the experiment, replay count, configuration hash, pairing rule, and interval calculation used for the reported values.

## Random seeds and analysis scope

- Main algorithm comparison: event seeds 2001--2005 and search seeds 101 and 211 on 27 timetables.
- Information-condition and decision-budget analyses: event seeds 2001--2005 and search seed 101 on their specified timetable subsets.
- Independent confirmation analysis: event seeds 4001--4005 and search seed 101 on 27 timetables.
- Single-decision solution quality: 200 decision states sampled from the decision-budget reference condition with sample seed 20261128; budgets 2, 5, and 10 s.

## Source-data provenance

The timetable benchmark is the CP 2025 in-station train-dispatching benchmark. The files are redistributed under the attribution and license information in `LICENSE`. The released disruption scenarios and workbooks are derived from these timetable inputs and the frozen analysis configurations in this package.

## Scope and limitations

This is a data release, not a software release. Reproducing the numerical results from the raw scenarios requires the custom implementation and solver environment used in the study. The package is intended to make the reported inputs, scenarios, table values, figure values, and provenance auditable.
