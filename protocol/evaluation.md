# Evaluation protocol — faithful summary

This summarizes existing rules; it introduces no new labels or SQL/Plan judgments.

## SQL evaluation

**Business EX** is primary. It checks contract compliance beyond final-output agreement, including source roles, eligible populations and intermediate aggregation grains. Automated comparisons apply approved representations, multiplicity and output-component obligations. Exact numerical representation normalization is allowed; there is no global epsilon. NULL, text NULL, zero and empty relations differ. Legitimate variants require contract/evidence support.

**Strict EX** is supporting. Its frozen field is `Strict_AQIR_status`, comparing typed, ordered outputs with the approved reference. It is not asserted to be every source benchmark's official metric. Output agreement alone does not establish all business semantics or equivalence on arbitrary databases.

Unresolved semantic risks or presentation ambiguities trigger model-assisted adjudication. Packets mask model, configuration and Plan labels while retaining task/contract, candidate SQL/typed outputs, approved reference and relevant evidence. SQL style may still reveal identity. Sol (`gpt-6.2-sol`, medium effort) handles routine review; Astra (`gpt-6.2-astra`, high effort) handles complex/critical ambiguities. Identical SQL/database/evaluation identities may share a judgment. Automatic and adjudicated records remain archived; this release exports final statuses only. This is not independent human Gold validation or a claim of manual review of every SQL.

PASS contributes 1 to full-denominator EX. Semantic failure, delivery/format/execution failure and uncalled SQL due to C1 dependency failure contribute 0, without uniformly classifying technical failures as semantic errors. The formal final table has no unresolved statuses. `generation_status` records delivery, not Business/Strict success. C1 `PLAN_FORMAT_FAILURE` and SQL `NOT_EXECUTED_UPSTREAM_PLAN_FAILURE` remain distinct. No failed or unexecuted task is dropped.

## Plan assessment

The ten business dimensions are population; fact/result grain; measures/scale; denominator/reference; direction/correspondence; time roles; eligibility/filters; required output components; analytical dependencies; and unsupported assumptions. States are CORRECT/PRESENT, OMITTED, INCORRECT and UNDETERMINED. The ten AP schema fields are not the ten scoring dimensions. High conceptual ratings do not certify physical SQL realization.

| View code | Scope and interpretation |
|---|---|
| ORIGINAL_FIXED_2880 | Original effective ratings for 288 fixed P0/P1 plans, 2,880 dimension cells |
| TARGETED_MECHANISM_SENSITIVITY | Same plans; targeted diagnostic re-examination of extrema/ties, physical bindings/semantic roles, shared obligations and rank-threshold conversion; other original judgments retained |
| UNIFORM_FRESH_REVIEW | Fresh-context masked review of 288 fixed plus 413 delivered C1 plans, 7,010 cells; the released summary selects P0/P1 only |

Plans and SQL outcomes are unchanged across these views. Unresolved/missing dimensions enter lower/upper bounds rather than being imputed as observed errors. Quality bounds concern dimension cells; full-correct-rate bounds concern plans. Missing plans remain in full-denominator uncertainty bounds. The release copies existing bounds, excluding individual cells, rationales and C1 quality summaries.

## Frozen statistical methods

Within each fixed model, the analysis uses paired risk differences, paired counts and two-sided exact McNemar/binomial tests on discordant pairs. Six Business primary tests share one Holm family; twelve competitive tests share another. Strict has separate supporting families. Alpha is .05. Descriptive contrasts and subgroup summaries add no significance tests; nonsignificance does not establish equivalence.

Recorded 95% percentile intervals use 10,000 case-bootstrap draws, seed 20261124, stratified by source × primary pattern (12 strata), preserving stratum sizes and keeping each task's models/configurations together. Unstratified intervals are also recorded. Cross-model summaries average the three fixed models within tasks before case resampling; binary win/loss and McNemar fields do not apply to these averages. Models are fixed and intervals condition on sample composition. This release runs no bootstrap, hypothesis test or new statistical analysis.
