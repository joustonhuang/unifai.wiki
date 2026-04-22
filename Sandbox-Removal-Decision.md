# Sandbox Removal Decision

## Core Principle — Governance over Isolation

UnifAI does not depend on sandbox, containers, or nested virtualization for safety.

Isolation is assumed to be provided by the infrastructure layer, for example an OpenStack VM boundary.

Within UnifAI, safety is enforced through:

- **Supervisor** as final enforcement authority, including fuse / kill
- **Keyman** as capability and secret control
- **Neo** as parallel audit and anomaly detection
- **Ledger system** as traceability and state tracking

This is the core model.

Safety comes from control, authority, and auditability, not from wrapping each agent in a sandbox.

## Digital Department Model

A digital colleague is not a single agent.

It represents a functional department composed of multiple agents working in a shared runtime.

### Characteristics

- shared internal environment, not per-agent sandboxing
- permission-controlled access to data and tools
- separation through governance, not containers

### Roles within the department

- **Wilson**: intake and human interface
- **Oracle**: structuring and planning
- **Gaia**: orchestration and task dispatch
- **JohnDoe**: execution workers
- **Keyman**: secret and capability gatekeeper
- **Neo**: audit layer
- **Bill**: resource signal
- **Supervisor**: final enforcement authority

This means one digital system can contain multiple internal actors while still operating inside one governed environment.

The architecture is therefore not:

- one-agent-one-sandbox
- one-agent-one-container
- one-agent-one-VM

It is instead:

- one functional department operating in a shared governed runtime
- multiple agents with permission-controlled access
- separation enforced by governance, roles, and authority

## Why Sandbox is Not Used

Sandbox-based approaches were intentionally not adopted because:

- they provide isolation at the system level, not at the decision level
- they do not prevent misuse of tools or data
- they create false assumptions about safety

UnifAI instead enforces:

- capability-level control
- auditability
- immediate termination through fuse authority

That is the actual safety model.

## Design Decision

UnifAI does not rely on container-based or per-agent isolation as its control model.

The active control structure is:

- Supervisor for enforcement
- Keyman for permission and secret gating
- Neo for audit scrutiny
- Ledger flow for state, traceability, and legitimacy

The system is governance-first.

Control comes from authority, not containment.
