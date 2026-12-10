# Experiment protocol — faithful summary

This is a summary, not an original frozen Prompt. The two `prompts/` files are unchanged original core instructions, not complete per-task requests. Task-bound payloads are withheld.

## Inputs and configurations

BC is the shared business context, including task, schema information and explicit business requirements. A Procedure is a reusable specification for BREAKDOWN, COMPARE, RANK or TREND. A Procedure Instance (PI) binds a Procedure to a task. An Analytical Plan (AP) is a query-specific ten-field conceptual specification. PI/AP schemas are under `knowledge/schemas/`.

| Configuration | Plan formation | SQL-stage inputs besides common instruction/response schema |
|---|---|---|
| C0 | None | BC |
| C1 | Downstream SQL model authors AP from BC in a separate call | BC + its admitted AP |
| C2 | Fixed external author generates P0 from BC | BC + fixed P0 |
| C3 | No AP authoring stage | BC + PI |
| C4* | Same fixed external author generates P1 from BC + PI | BC + fixed P1; **no PI at SQL generation** |

P0/P1 each have 144 assets reused across all three SQL models. BC constraints apply to C3 SQL generation and P1 authoring. Explicit business requirements are authoritative over conflicting assistance. Reference SQL and execution scores are not provided to generation. C2–C1 includes author and formation-route differences.

## Recorded downstream requests

| Result code | Provider / requested model | Request parameters | Both SQL/C1 output caps | C1 API response format |
|---|---|---|---|---|
| deepseek | DeepSeek / `deepseek-flash` | `temperature=0`, `thinking.type=disabled` | `max_tokens=16384` | `json_object` |
| glm52 | SiliconFlow / `zai-org/GLM-5.2` | `temperature=0`, `enable_thinking=false` | `max_tokens=16384` | `json_schema` with AP schema |
| minimax | MiniMax / `MiniMax-M3` | `temperature=0`, `thinking.type=disabled` | `max_completion_tokens=16384` | Omitted |

SQL API response_format is omitted for all three; component requirements appear in the instruction and undergo local admission checks. Requests set `stream=false`. Neither seed nor top_p was sent. Omission does not establish defaults; requested controls do not prove provider internals. Immutable backend snapshots were not confirmed.

SQL has one content attempt. C1 admits the first schema-valid AP with at most two additional format attempts. Each format opportunity allows at most three transport attempts for retryable HTTP 408/429/500/502/503/504 or confirmed safe pre-send failures, with 2/4-second backoff. Unknown send outcomes require suspension. Format retries supply no semantic score, execution feedback or previous hidden reasoning. Failed C1 AP delivery prevents SQL dispatch; there is no direct-generation fallback and the full denominator is retained.

External P0/P1 authoring uses `gpt-6.2-astra`, high reasoning effort, independent temporary contexts and no tools, memories or inherited conversation. The first schema-valid response is admitted, with at most two additional format attempts; there is no semantic best-of selection. Temperature, separate thinking switch and output-token ceiling are unconfirmed in the consulted interface. The downstream 16,384 cap does not apply to this author or to review models by inference.

## Core instructions and assembly

The two original files are `prompts/common_plan_authoring_instruction.txt` and `prompts/sql_instruction.txt`. The frozen C1 renderer appends this literal sentence after a newline to the Plan instruction:

> Return a JSON object conforming exactly to the supplied Plan Schema. Only the supplied business knowledge is available.

Its user object has `common_input` and `plan_schema`. For a Plan format retry only, the instruction appends:

> Technical format retry only. Prior attempt did not yield a valid JSON/Schema object. Return one object satisfying the supplied schema.

The SQL user object has `common_input` and `response_schema`; C1/C2/C4* add `analytical_plan`, while C3 adds `analytical_annotation`. The core files omit per-task objects and are not complete archived HTTP requests. No replacement payloads or rewritten purportedly original Prompts are supplied.

The frozen scope is 144 tasks: 74 BIRD, 52 TPC-DS, 18 TPC-H; 34 BREAKDOWN, 60 COMPARE, 44 RANK, 6 TREND. The matrix contains 144 × 3 × 5 SQL tasks and 144 × 3 C1 AP tasks. Single-generation outcomes are not promised to regenerate identically.
