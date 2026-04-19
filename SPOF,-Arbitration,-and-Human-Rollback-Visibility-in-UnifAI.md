# SPOF, Arbitration, and Human Rollback Visibility in UnifAI

This note captures a set of design clarifications that emerged from discussion about how UnifAI should remain governable as it grows more operationally real.

The main themes are:
- why Supervisor is intentionally a SPOF
- how multi-agent conflict should be arbitrated
- why rollback is not complete unless the human is told

---

## 1. Why Supervisor is intentionally a SPOF

A natural challenge was raised:

> If Supervisor is the control layer, does making it a SPOF create a bottleneck?

The current answer is: **yes, and that is intentional.**

The reason is not convenience. The reason is that governance without a real kill path is fake.

UnifAI assumes:
- agent productivity can become very high
- uncontrolled capability is dangerous
- plugin / skill / prompt-injection style compromise is real
- emergency stop must remain possible even when the rest of the system is confused, compromised, or internally conflicted

That leads to a deliberate tradeoff:

- efficiency may be reduced
- throughput may be constrained
- but a real kill switch remains possible

The governing doctrine is:

> If a dangerous system cannot be stopped by a single authoritative world-physics mechanism, then the stop mechanism is not real enough.

This is why Supervisor is not merely an orchestrator. It is intended to be the smallest possible world-physics authority that still has meaningful power.

---

## 2. Why the bottleneck is acceptable

The argument for keeping Supervisor small is not only safety-first ideology.

It is also operational:
- much agent work does not require extremely high-frequency interaction if the workflow stays CLI/file/ledger-oriented
- Python-based control logic can still parallelize where necessary
- the larger danger is not under-utilization, but inability to halt runaway behavior

In this model, some central friction is acceptable because it preserves the possibility of decisive intervention.

That is an explicit choice of safety over raw throughput.

---

## 3. Arbitration is not a single vote, but a governed path

Another important challenge was raised:

> When multiple agents disagree, what is the arbitration or priority mechanism?

The emerging answer is not a single consensus vote.

Instead, arbitration happens through role-specific responsibilities and ledger effects.

### Oracle
- handles higher-order reasoning
- continuously selects top-priority tasks from Uncleared / Cleared into Agile Ledgers
- bears responsibility for decomposition quality and prioritization quality

### Gaia
- dispatches work
- operationalizes execution planning
- turns structured plans into worker assignments

### Neo
- detects loop, stalk, persistence, and conflict signatures
- identifies wasteful or pathological multi-agent behavior
- writes findings into logs rather than acting as sovereign execution authority

### Supervisor
- makes the final decision when the severity threshold is crossed
- may trigger rollback, fuse, or agent termination

This means arbitration is not merely a matter of discussion among agents.
It becomes visible as:
- ledger stall
- loop behavior
- token burn
- anomaly findings
- governed escalation

In other words:

> conflict is settled not by rhetoric, but by what the governance path does next.

---

## 4. Rollback as a real governance primitive

A very important clarification emerged here:

If a task becomes invalid, unstable, or too expensive to continue, then governance must be able to do more than record failure.

It must be able to:
- stop continuation
- send the task back
- preserve the audit trail
- force replanning

The current intended rollback pattern is:

1. Oracle / Gaia planning or execution produces conflict, stall, or waste
2. Neo detects the pattern and emits a governed finding
3. Supervisor evaluates severity
4. If threshold is crossed, the affected task is rolled back
5. Cleared Ledger or Agile Ledger work returns to the Uncleared Ledger
6. Oracle / Gaia must take responsibility for re-processing from that state

This makes rollback part of governance, not just postmortem analysis.

---

## 5. The new Wilson insight: rollback must be visible to the human

The most important design refinement from this round was:

> Wilson should notify the human when a task is returned from Cleared Ledger back to Uncleared Ledger.

This matters because rollback can otherwise be internally valid but externally invisible.

Inside the machine, the state may already be consistent:
- ledgers updated
- logs written
- Neo satisfied
- Supervisor decision recorded

But if the human never sees that a previously-cleared task was sent back for reconsideration, then part of governance remains hidden where it most matters.

That means the loop is not yet complete.

A better doctrine is:

> Rollback is not complete until it is both machine-valid and human-visible.

This shifts Wilson from being merely a passive display layer toward being the governed human visibility surface for meaningful task-state reversals.

Wilson still remains:
- read-only in authority terms
- non-executive
- non-sovereign

But Wilson must surface the fact that governance intervened.

---

## 6. Why this matters for long-term system health

As systems become more capable, a hidden rollback is dangerous.

Without human-visible rollback:
- operators think work is still progressing normally
- failure loops become harder to reason about
- task churn is easy to miss
- governance becomes internally consistent but externally opaque

That weakens trust.

Human-visible rollback restores:
- operator awareness
- task continuity understanding
- blame / responsibility tracing
- the practical meaning of governance

---

## 7. Operational truth: weak Oracle increases internal burn

A related operational lesson surfaced in discussion:

Oracle quality is not cosmetic.

Because Oracle selects top tasks and shapes decomposition quality, a weak Oracle can create:
- poor task breakdown
- bad prioritization
- more rollback
- more token waste
- more ledger churn
- more internal self-interference

This means UnifAI does not merely need a governance frame. It also needs sufficient reasoning quality at the orchestration layer, or the whole system becomes expensive internal friction.

Hard tasks may therefore justify special higher-tier LLM access for selected workers through governed paths.

---

## 8. Doctrine statements

This discussion suggests several doctrine-level statements worth preserving:

### A. On Supervisor
> The kill switch must remain real, even at the cost of central bottlenecks.

### B. On arbitration
> Multi-agent conflict is resolved through governed ledger effects and Supervisor-backed escalation, not informal consensus.

### C. On rollback
> Rollback is a governance primitive, not merely a debugging artifact.

### D. On Wilson
> A rollback is not complete until the human can see it.

---

## 9. One-line conclusion

**UnifAI becomes more coherent when Supervisor remains the intentional stop authority, conflicts resolve through governed rollback paths, and Wilson makes those rollbacks visible to the human world.**
