This repo is about agentic workflows for time series problems:
1. A01: From a forecasting notebook to an agentic workflow


   Pattern:  Sequential workflow / prompt chaining.  
   
   Build a fixed sequence: inspect data → propose candidates → backtest → forecast → explain. Introduce reusable numerical tools and structured outputs between stages. Compare a conventional Python pipeline with an LLM-assisted workflow, measuring forecast consistency, report correctness, and execution overhead.  


2. A02: One forecasting request, several possible problems
   
   
   Pattern: Routing.  

   Introduce established demand, intermittent demand, short histories, and new products. Route each case to an appropriate candidate workflow using measured properties and available metadata. Compare agent routing with explicit rules, including cases where information is missing or ambiguous.  

3. A03: Let the agent choose its next diagnostic

   Pattern: Single-agent tool loop / ReAct-style agent. 

   A local Ollama model chooses diagnostics on three monthly retail series, with six request attempts, five tool attempts and zero retries. Compare every first attempt with a matched fixed checklist; retain unsupported reasons and measured inference overhead.

4. A04: Plan the forecasting experiment before executing it

   Pattern: Plan-and-execute.

   A local Ollama model (`qwen3.5:9b-q8_0`) writes an upfront experiment contract and dependency ledger across ten daily store demand series, while Python handles fitting, scoring, and a Ljung–Box residual monitor. When the initial trend check fails, Python pauses blocked downstream steps, retains completed artifacts, and triggers one bounded revision adding `bsm` and `sarimax`. Compare the repaired plan against `seasonal_naive`, the unrevised counterfactual, and a fixed log-BSM comparator on 90-day forecasts, retaining unresolved diagnostics, explanation-audit results, and measured runtime.

5. A05: Several specialists investigate the same forecast

   Pattern: Fan-out / fan-in.

   Three isolated branches of a local Ollama model (`qwen3.5:9b-q8_0`) investigate the same ten daily retail item series in parallel, each bounded to a distinct candidate menu: statistical (`snaive`, `weekday_mean`), trained neural (`DirectLinear`, `DirectGRU`), and pretrained foundation models (`Chronos-2`, `Chronos-Bolt-small`). Python enforces JSON action contracts, waits at a deterministic barrier, and selects or averages eligible 14-day forecasts by three-fold validation MASE. Compare winner selection and an equal-weight branch ensemble against `snaive`, retaining unattempted methods, explanation-audit results, and measured local queueing overhead.

6. A06: Give the forecasting workflow a reviewer

   Pattern: Evaluator-optimizer.

   A local Ollama model (`qwen3.5:9b-q8_0`) alternates between reviewer and analyst roles in a bounded two-revision pre-execution loop across four seeded defect cases and one clean control (`shuffled`, `overlap`, `uncertainty`, `comparison`, `clean`). Deterministic Python checks split chronology, target overlap, and an independent numerical gate alongside a separate canonical `weekly_naive` vs `ridge` conformal forecast on 1,826 daily demand rows. Evaluate gate detection, loop termination (`duplicate`, `request_failed`, `revision_exhausted`), clean-control false alarms, and proposition-level audit support separately from final forecast coverage.

7. A07: Give a forecast portfolio a supervisor

   Pattern: Orchestrator-workers.

   A local Ollama model (`qwen3.5:9b-q8_0`) acts as a bounded portfolio supervisor over ten stores across three states, dispatching scoped worker instances to test `recent_mean`, `weekly_naive`, or `croston` against a `weekday_mean` routine incumbent across three weekly seven-day origins. Python enforces schema contracts, adopts candidates only on strict four-fold validation MAE improvement, and reconciles store forecasts and rolling conformal intervals bottom-up to state and total levels. Compare the supervisor against the routine baseline and an exhaustive full pipeline across accuracy, coherence, observation-use rate, explanation audits, and measured runtime.

8. A08: The forecast has shipped: now something changes

   Pattern: Event-driven stateful monitoring.

   A local Ollama model (`qwen3.5:9b-q8_0`) runs inside a checkpointed, wake-limited monitoring loop over three controlled 48-hour NYC taxi demand streams (`case_A` spike, `case_B` sustained shift, `case_C` late shift) against an already-shipping weekday-hour median baseline and a calibrated 99% conformal residual threshold. Deterministic Python handles SHA-256 checkpoints, fixed evidence packs, action contract validation (`wait`, `close`, `insufficient`, `propose`), and an external human-review gate before any baseline offset applies. Measure alert and recommendation delays, notification burden across grouping policies, contract rejections, and factual audit support.
