# Specification Abandonment Analysis

## Refined research question

**How do explicit discontinuation indicators and inactivity combined with incomplete content behave as retrospective screening rules for potentially abandoned specifications?**

## Why the question changed

Sprint 1 asked what predicts abandonment, persistent placeholders, or incomplete tasks. An unchecked task can remain in a specification after implementation, and a specification may stop changing because its work is complete or has moved elsewhere. The available records provided too few verified abandonment outcomes and too little evidence about when those outcomes occurred to support prediction. The refined study examines which specifications the rules select for review, how that selection changes with the inactivity threshold, and how repository evidence helps explain individual decisions.

## Unit of analysis and scope

Each observation is one specification artifact identified by `file_url_sha16`. The study covers 28,583 specifications from 415 repositories in the broad-census portion of the SpecMine v1.1 curated 500-repository sample, pinned to revision `9fbb61541046cb2fb770fa944192a3fc0b64a9b1`. The analysis links specification metadata, content features, and commit history from `spec_files.parquet`, `spec_content_features.parquet`, and `spec_file_commits.parquet`. Acquisition details and field definitions appear in `DATA_ACQUISITION.md` and `DATA_DICTIONARY.md`.

## Screening rules

| Rule | Evidence used to select a candidate |
| --- | --- |
| Explicit-status baseline | The specification’s top-level YAML status records `abandoned`, `cancelled`, `canceled`, or `discontinued`. |
| Broader screening rule | Includes explicit-status candidates and also considers specifications that meet the inactivity threshold and contain either an unchecked task or an unfilled placeholder. The screening process accounts for available evidence of completion, supersession, or conflicting status. |

Inactivity is the elapsed time from the last observed specification commit to the recorded history-collection timestamp. This differs from the Sprint 1 history span, which measures the interval between the first and last observed commits. TODO counts were part of the exploratory analysis. The broader rule uses unchecked tasks or unfilled placeholders for its incomplete-content criterion.

## Evaluation and interpretation

The 90-day configuration is the reference. The sensitivity analysis varies the inactivity threshold while holding the specifications, remaining screening criteria, and previously recorded manual review decisions fixed.

| Inactivity threshold | Explicit-status candidates | Broader-rule candidates |
| --- | ---: | ---: |
| 30 days | 12 | 1,784 |
| 60 days | 12 | 1,128 |
| 90 days | 12 | 742 |
| 180 days | 12 | 128 |

The initial review sample contained 15 flagged and 15 unflagged specifications. Four cases were randomly selected from each group, yielding eight manual reviews. Six cases showed evidence of completion and two remained unclear. None of the eight had confirmed abandonment. The sensitivity analysis reused these decisions to examine how changing the threshold affected individual flags.

Shorter inactivity thresholds produced larger review queues. Completed cases help explain how unfinished documentation can persist after implementation. The eight reviewed cases provide insufficient evidence to rank thresholds by detection accuracy. The candidate counts describe screening behavior within this curated sample and cannot establish the prevalence of abandonment in open-source projects.
