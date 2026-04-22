# Sandbox Removal Decision

## Problem Statement

The earlier Docker-based sandbox approach created the appearance of isolation, but it did not provide the kind of control UnifAI actually needs.

Why it was insufficient:

- Docker provided perceived isolation, not real governance control.
- It could separate processes, but it could not enforce constitutional authority.
- It did not own fuse authority, audit authority, or ledger authority.
- It could not decide whether an action was legitimate, only whether a process was technically contained.
- It created a false sense of safety by making packaging and isolation look like governance.

This matters because UnifAI is not trying to solve only process separation. It is trying to solve governed execution.

A container boundary can limit some blast radius, but it does not itself answer:

- who is allowed to do what,
- under what authority,
- with what audit trail,
- and with what kill or rollback path.

That is why the Docker sandbox was insufficient as a design center.

## Decision

Docker sandboxing has been removed from the runtime design.

The system now relies on governed enforcement through:

- **Supervisor** as the world-physics enforcement boundary
- **Neo** as audit and anomaly detection
- **Keyman** as secret and permission gatekeeping
- **Ledger and governance flow** as the authority structure for task state and legitimacy

This is a deliberate architectural decision.

The runtime model is no longer:

- constitution → Docker world

It is instead:

- world physics → constitution → governed runtime world

The important boundary is not “inside or outside a container.”
The important boundary is whether execution is inside or outside governed authority.

## Trade-offs

This decision has real costs.

### 1. No secondary containment layer

Removing Docker means there is no longer a default secondary process-containment layer between the governed runtime and the host execution surface.

That is a real reduction in defense-in-depth.

### 2. Increased reliance on Supervisor

The design now depends even more heavily on Supervisor as the single enforcement choke point.

That increases SPOF pressure.
If Supervisor is wrong, bypassed, or under-designed, there is less substrate-level cushioning underneath it.

### 3. Future isolation work still remains necessary

Removing Docker does **not** mean isolation stops mattering.
It means container-per-agent isolation was the wrong model.

The system will still need stronger scoped execution controls in the future, especially for risky task classes.

### 4. Less comfort theater

This decision removes a layer that looked reassuring in diagrams.
That is a benefit in honesty, but a cost in presentation.
The architecture now has to stand on its real enforcement story, not on container-shaped optics.

## Future Direction

Isolation is still part of the future, but not as one-agent-one-container.

The direction is:

- task-scoped isolation rather than agent-scoped isolation
- capability-scoped execution limits rather than general sandbox branding
- explicit enforcement paths tied to authority and audit, not packaging format

Possible future execution models include:

- VM-based isolation for higher-risk execution classes
- microVM-based isolation where lightweight but real machine boundaries are needed
- execution-scoped isolation units tied to task type, capability set, or sensitivity level

The key point is that future isolation should be attached to **task and capability boundaries**, not to the fiction that each named agent must have its own container or VM.

## Digital Department Model

A digital colleague in UnifAI is **not** a single agent.

It should be understood more like a **functional digital department**.

### Core idea

- one department ↔️ one digital system
- not one person ↔️ one process
- not one agent ↔️ one sandbox
- not one agent ↔️ one VM

A department-level digital system may internally contain multiple workers, helpers, and task-specific execution units.

Examples include:

- persistent coordinating actors
- temporary JohnDoe workers
- audit and control functions
- ledger-aware execution paths

### Shared governed environment

The department operates inside a **shared governed environment**.

That environment may share:

- internal data storage
- task state
- memory or ledger-linked context
- permission-controlled resources
- common tooling surfaces

The separation model is therefore not based on wrapping each agent in its own container.
It is based on governed access to shared resources.

### Governance structure

Inside this model:

- **Keyman** governs secret access and permission gating
- **Supervisor** governs execution authority and enforcement
- **Neo** governs audit, anomaly detection, and trace scrutiny

The department is therefore not held together by isolation wrappers.
It is held together by authority structure, permission boundaries, and auditability.

### Explicit clarification

#### Not the model

- one-agent-one-sandbox
- one-agent-one-container
- one-agent-one-VM

#### The actual model

- shared governed environment
- multiple internal workers under one functional system
- separation via permissions, authority, audit, and governance flow
- isolation applied later where justified by task/capability risk, not by agent naming

## Bottom Line

We are not deleting history.

The Docker sandbox existed and mattered as an earlier stage of thinking.
But it is no longer the right architectural center.

The current design direction is more honest:

- governance is not containment theater
- enforcement authority matters more than packaging style
- digital colleagues are governed departments, not isolated single-agent boxes
