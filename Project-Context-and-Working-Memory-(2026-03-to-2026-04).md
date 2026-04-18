# Project Context and Working Memory (2026-03 to 2026-04)

This page captures the current working model, design direction, major PR decisions, and unresolved technical debt for UnifAI.

It is not meant to be a verbatim chat dump. It is a distilled project memory page so the thinking stays online and recoverable.

## 1. Core design model

A recurring design anchor for UnifAI has been the three-layer model:

1. **World physics**
   - the non-bypassable control layer
   - contains the secret safe so Oracle can call functions without exposing raw secrets
   - contains budget checks so Bill gates work before cost escapes
   - contains fuse / kill-switch capability
   - should stay human-readable and relatively small

2. **Constitution**
   - the general rules all agents in the world must follow
   - agents may propose changes, but the human architect retains final authority
   - human sovereignty is explicit because legal and real-world responsibility remains human

3. **Society / runtime layer**
   - where agent roles, workflows, and higher-order behavior emerge
   - should be governed by physics and constitution rather than replacing them

This architecture emphasis has remained stable: governance must be structural, not merely prompt-level.

## 2. Product direction as clarified in April 2026

On 2026-04-03 the product direction was clarified as follows:

- continue **Wilson / WebUI** work
- push toward a **Star Office-style UI** that visibly shows how agents are working
- keep **Wilson read-only**
- ground Wilson in **Supervisor / world-physics truth**, not inferred or decorative UI state

This matters because it keeps the presentation layer subordinate to the authoritative governance/runtime layer.

## 3. Architectural stance that keeps repeating

Several principles have been consistently reinforced:

- Governance correctness is higher priority than feature completeness.
- Forwarded claims are not authoritative without live verification.
- Spec / implementation drift is a real project risk.
- Wilson must remain read-only.
- Sensitive paths should be split into bounded tracks, not handled as one coarse blob.
- The system should move toward machine-checkable alignment between blueprint, implementation, and tests.

## 4. PR storyline through the recent governance arc

### PR17 and PR18

- PR17 was intentionally closed so local work could continue elsewhere.
- PR18 became the follow-up vehicle for the Wilson + Star Office direction.
- Reporting around this track should include full diff and review conversation, not just summary.

### PR32

PR32 was accepted as a meaningful governance step and merged.

Merged PR32:
- https://github.com/joustonhuang/unifai/pull/32

High-level theme:
- provider-aware fuel gauge
- OpenClaw governance chain
- CI fixes

### PR33

PR33 contained valuable intent but was not safe to merge directly.

Closed PR33:
- https://github.com/joustonhuang/unifai/pull/33

Two live blockers were identified during review:
- broken Bill Proxy token-accounting contract in `bill_proxy.py`
- unreachable SecretVault submodule pointer in `supervisor-secretvault`

The important lesson from PR33 was that partially correct governance work is still merge-blocking when the trust or accounting path is wrong.

### PR34

PR34 was created as the correct reconstruction path on top of PR32.

Merged PR34:
- https://github.com/joustonhuang/unifai/pull/34

PR34 principles:
- do **not** merge PR33 directly
- do **not** cherry-pick blindly
- re-implement only intended valid fixes
- preserve governance correctness even if scope shrinks

Key outcomes of PR34:
- corrected Bill Proxy provider registry and token accounting
- added Anthropic support
- enforced a more consistent extractor contract
- added warning-on-extraction-failure behavior
- fixed Keyman permissions and SecretVault bridge/pathing
- updated the `supervisor-secretvault` submodule pointer to a reachable valid commit
- aligned governance smoke expectations
- later hardened Keyman by rejecting boolean TTL values explicitly

## 5. What the recent work proved

Recent work around PR32 to PR34 established several practical truths:

- governance invariants must survive real provider-shaped responses, not only toy examples
- token accounting cannot silently degrade to zero on malformed usage payloads
- Keyman contract handling needs explicit semantics instead of permissive coercion
- submodule and supply-chain correctness are part of governance, not merely repo hygiene
- smoke tests are part of the architecture because they encode the living boundary between blueprint and runtime reality

## 6. Open technical debt was promoted to first-class issues

Unresolved but still-valid debt was intentionally moved into GitHub Issues so it remains visible and actionable.

Issues:
- https://github.com/joustonhuang/unifai/issues/35
- https://github.com/joustonhuang/unifai/issues/36
- https://github.com/joustonhuang/unifai/issues/37
- https://github.com/joustonhuang/unifai/issues/38
- https://github.com/joustonhuang/unifai/issues/39
- https://github.com/joustonhuang/unifai/issues/40
- https://github.com/joustonhuang/unifai/issues/41
- https://github.com/joustonhuang/unifai/issues/42
- https://github.com/joustonhuang/unifai/issues/43
- https://github.com/joustonhuang/unifai/issues/44
- https://github.com/joustonhuang/unifai/issues/45
- https://github.com/joustonhuang/unifai/issues/46
- https://github.com/joustonhuang/unifai/issues/47
- https://github.com/joustonhuang/unifai/issues/48
- https://github.com/joustonhuang/unifai/issues/49
- https://github.com/joustonhuang/unifai/issues/50

Themes represented there include:
- Bill Guardian escalation policy
- provider usage contract versioning
- usage trust model
- provenance sealing across Oracle → Keyman → Supervisor
- immutable invariants vs runtime toggles
- Keyman layer separation
- explicit scope semantics
- unified TTL semantics
- adversarial governance testing
- stronger execution isolation
- Wilson read-only boundary
- ledger state model
- Gaia lifecycle / reclaim behavior
- SecretVault supply-chain hardening
- installer / secret bootstrap hardening
- machine-check alignment of docs and runtime

## 7. Current architectural pressure points

The work so far suggests these areas remain especially important:

### Bill Guardian
- usage extraction contracts must be versioned and explicit
- trust boundaries around provider-supplied usage payloads remain underdefined
- escalation behavior when accounting becomes unreliable still needs formal policy

### Keyman / SecretVault
- validation, normalization, and policy logic should be separated more clearly
- scope semantics should be explicit rather than alias-driven
- TTL semantics should be unified across contract, implementation, and tests
- provenance should be stronger than structural shape alone

### Wilson / WebUI
- Wilson should remain a read-only derived-signal layer
- visible UI should be grounded in Supervisor truth, not made authoritative itself
- the Star Office direction is productively ambitious, but it must not blur the control boundary

### Runtime isolation
- asyncio lifecycle control is not the same thing as strong isolation
- higher-risk tools likely need stronger execution boundaries over time

## 8. Relationship to OpenClaw

A consistent conclusion from the OpenClaw integration research has been:

- OpenClaw already provides meaningful choke points
- plugin-only integration is useful but insufficient for true governance enforcement
- the best strategy is minimal invasive grafting at real points of power
- UnifAI should act as a governance exoskeleton, not a wholesale fork or prompt-only wrapper

The recurring implementation model is to control:
- where capability enters
- where effects leave

not to micromanage the entire middle of cognition.

## 9. Working norms that emerged from the project

A few project norms were learned the hard way:

- Never substitute summary for live repo verification.
- Do not rescue a flawed PR by wishful merging.
- When correctness is uncertain, reduce scope and keep the invariant.
- Preserve attribution when reconstructing valid work from a broken PR.
- Split work into bounded tracks when a branch mixes UI, governance, trust, and runtime concerns.

## 10. Near-term direction

The near-term direction appears to be:

- continue the Wilson + Star Office UI line carefully
- keep Wilson read-only
- harden governance invariants and machine-check alignment
- treat the issue set as the active debt map rather than hidden background concern
- continue dogfooding through bounded, testable slices instead of one giant leap

## 11. One-sentence summary

UnifAI is converging toward a governance-first agent world where world physics stays authoritative, UI stays derived, and every meaningful capability boundary becomes explicit, testable, and difficult to bypass.
