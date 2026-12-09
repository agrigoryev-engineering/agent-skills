# Diagnostic reference

Supporting reference for mandatory retrospective audits. It is not a separate activation gate. When explicitly supplied as part of applying Epistemic Guard to an ongoing task, execute the main skill audit immediately.

| Failure class | Discriminating check |
|---|---|
| Premise | Test a critical factual claim against direct evidence |
| Constraint | Identify conflicting mandatory requirements and whether both can hold |
| Context | Compare inherited claims with original records, versions and current state |
| Strategy | Compare materially different approaches under the same supported task model |
| Verification | Check whether the test actually measures the authorized acceptance criterion |
| Capability | Verify tool availability, permissions and environment before assuming impossibility |

## Example: false causal premise
An agent attributes a memory leak to Redis. A controlled test reproduces the same leak without Redis. Check isolation and measurement validity; if the evidence refutes the claim that Redis is necessary for the leak, REBASE that claim and suspend dependent optimizations. Do not infer that Redis cannot contribute to a different leak. Preserve unrelated verified fixes.

## Counterexample: difficult but solvable
A long-running search has not produced a solution but is eliminating distinct candidate hypotheses according to a bounded plan. CONTINUE if the plan remains justified. Duration alone is not a loop.

## Counterexample: transient failure
A documented transient network error permits a bounded retry. Record why conditions may change; do not treat a retry as a new strategy or retry indefinitely.

## Reporting example
Decision: REBASE. Evidence: isolated reproduction without the suspected dependency. Affected premise: dependency is necessary for the defect. Suspended: dependency-specific optimization. Preserved: verified reproduction test. Next: inspect process lifecycle. Resume: new causal hypothesis supported by a discriminating observation.

## Retrospective evidence ledger
| Step / source | Observation available then | Decision / premise | Outcome | Dependency |
|---|---|---|---|---|
| Reference or unknown | Direct evidence or missing | Observed or inferred | Verified or unknown | Affected later steps |

Do not confuse earliest visible divergence with earliest actual divergence. Record both trajectory cause and underlying task cause, with separate evidence and uncertainty. A counterfactual is a causal hypothesis, not proof. If no divergence is established, report that finding and choose a justified decision.

## v0.1.2 causal extension
The main SKILL.md is sufficient for invocation. Use error-lineage.md and recovery.md only for additional detail. Distinguish actual reuse of erroneous outputs from hypothetical downstream risk. Check metric validity and missed detection opportunities without hindsight. The eight-block output contract in SKILL.md supersedes older report templates.
