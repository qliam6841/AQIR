# AQIR research artifacts — local release candidate

Companion candidate for *Beyond Correct Plans: An Empirical Study of Explicit Analytical Knowledge in Text-to-SQL*, by Liang Qiao.

Research analysis version: **AQIR-U4-20261126.1**, accepted under **AQIR-Experiment-Final-20261126.1**. Formal results use **AQIR-U3-Closure-20261126.1**. The intended repository is `qliam6841/AQIR`; this candidate has not been published. Researcher approval and component licensing remain pending. No license grant is implied.

## Scope

The study has 144 analytical tasks, three SQL-generation models and five configurations: 2,160 SQL logical tasks and 432 C1 plan logical tasks. P0 and P1 each contain 144 fixed plans shared across the three downstream models, not 864 independently authored plans.

This compact transparency package supports inspection of knowledge representations, protocols, complete formal outcome tables and selected case pointers. It is not a complete benchmark, software system or development archive, and does not promise deterministic reproduction of single-generation LLM outcomes.

| Directory | Included content |
|---|---|
| `knowledge/` | Four-pattern Procedure Library and PI/AP JSON Schemas, unchanged |
| `protocol/` | Labeled protocol summaries and two unchanged original core Prompt files |
| `results/` | All 2,160 SQL states, all 432 C1 delivery states, 320 existing statistical records and 48 P0/P1 quality-summary records |
| `cases/` | Pointers for tpcds::q030, bird::119 and bird::179; detailed evidence remains in the paper Supplement |

The 144 task-bound PI objects and 144 P0/144 P1 plans are withheld pending third-party and model-output rights review. No task text, complete BC, reference SQL, databases, generated SQL, raw model responses, individual evaluation rationales or database rows are bundled. Generic schemas describe the representation, not the withheld task contents. The Procedure Library preserves its `model_visible_core`/`author_only` distinction; it was not supplied wholesale to every configuration.

## Reading the results

`case_id`, `model` and `condition` identify SQL logical tasks. `primary_mode` is the frozen primary analytical pattern. `Business_Semantic_status` means Business EX; `Strict_AQIR_status` means Strict EX. Generation delivery and evaluation status are distinct. All failures and unexecuted tasks remain present. See [experiment settings](protocol/experiment.md) and [evaluation rules](protocol/evaluation.md).

`statistical_results.csv` combines existing tables using `record_type`: 80 `paired_contrast`, 30 `overall_EX`, and 210 `subgroup_EX` records. Retained numbers and strings are unchanged. Blank cells mean fields not supplied by that record type or not reported in the source; they are not zeros. `paired_risk_difference`, confidence bounds, sensitivity effects and `EX` are proportions. Multiply by 100 only for percentage/percentage-point display. Paired effects follow `left` minus `right`; test families retain their frozen meaning. Subgroup results are descriptive, without subgroup significance tests. `FIXED_THREE_MODEL_CASE_AVERAGE` denotes a descriptive case-cluster summary, not an independent 432-task test. Auxiliary sensitivity tables beyond these three source tables are outside this compact export.

`plan_quality_summary.csv` preserves all P0/P1 rows from three quality views, including ALL, benchmark and primary-pattern groups. These overlapping groups must not be added together. Cell counts and plan counts differ; quality and full-correct-rate bounds are proportions. Targeted and uniform re-reviews are diagnostic scoring views, not new SQL experiments or replacement plans. C1 quality rows and individual scoring cells are outside this first-release whitelist.

## Provenance and reproducibility limits

Structured exports only project fields or concatenate frozen CSV rows: no relabeling or recalculation. Generic JSON and core Prompt files are byte-identical copies. The sibling local review receipt `AQIR_Release_Manifest.csv`, outside this repository directory, records source paths/SHA256, matching freeze indexes, output SHA256 and transformations.

For independently licensed source access, consult [BIRD](https://bird-bench.github.io/), [TPC-H](https://www.tpc.org/tpch/) and [TPC-DS](https://www.tpc.org/tpcds/). The study used TPC-H specification revision 3.0.1 and TPC-DS v2.10.0. Current downloads are not asserted to match historical study inputs byte for byte. Database preparation and lawful model access are outside this package. Outcome tables and documented methods support inspection and limited statistical reproduction; no runnable end-to-end scripts or promise of identical LLM regeneration are supplied.

See [third-party notices](THIRD_PARTY_NOTICES.md). No publication DOI or journal acceptance is claimed.
