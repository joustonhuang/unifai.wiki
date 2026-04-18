# MemPalace Assessment for UnifAI

This page records the current assessment of **MemPalace** in relation to UnifAI.

Repo:
- https://github.com/mempalace/mempalace

## 1. Short conclusion

**MemPalace is interesting and potentially valuable for UnifAI, but only as a memory substrate or dreaming sidecar, not as a governance authority.**

In practical terms:
- good fit for long-term recall and continuity
- good fit for reflection, association, and memory mining
- unsafe as a direct authority source for governance decisions
- unsafe if allowed to participate directly in enforcement loops

## 2. What MemPalace appears to be

MemPalace is not just a simple note store.

It is building a memory system with:
- verbatim conversation storage
- semantic retrieval
- scoped memory structure
- knowledge graph capabilities
- agent diaries and per-agent memory organization
- wake-up and context-loading workflows
- MCP tools for memory access and manipulation

That makes it much closer to a **cognitive substrate** than a passive archive.

## 3. Why it is attractive for UnifAI

UnifAI clearly benefits from stronger long-term memory.

Potential benefits include:
- continuity across sessions and long projects
- better recall of prior decisions and design context
- improved reflection and pattern mining
- support for Gaia / dreaming-style cognitive work
- richer long-term agent memory without relying only on session transcripts

This aligns with the recurring UnifAI intuition that a system without long-term cognition will eventually degrade or become shallow.

## 4. The core risk

The main risk is not storage volume.

The main risk is **feedback coupling**.

If MemPalace is placed directly in the core runtime path, the system can drift into:
- memory influencing decisions
- decisions writing back into memory
- memory reinforcing those decisions
- self-strengthening loops with weak governance visibility

That is exactly the kind of soft, hard-to-audit evolution that governance-first architecture should avoid.

In other words:
**MemPalace can help a system remember, but it can also help a system bias itself.**

## 5. UnifAI-specific position

For UnifAI, MemPalace should be treated as:

- **allowed:** long-term recall layer
- **allowed:** dream / reflection support
- **allowed:** memory mining and continuity support
- **not allowed:** source of authorization truth
- **not allowed:** direct budget / capability / secret / scope authority
- **not allowed:** direct replacement for Supervisor-grounded facts

In one sentence:

**MemPalace may inform thinking, but it must not decide governance.**

## 6. Recommended integration boundary

### Safe role
- attach to Gaia or a dreaming / reflection layer
- support memory retrieval, journaling, and pattern discovery
- help agents recover useful context from prior work
- remain advisory rather than authoritative

### Unsafe role
- directly informing secret release decisions
- directly informing capability issuance
- directly informing Bill Guardian cost gating
- directly informing Keyman scope / TTL / policy enforcement
- being treated as the canonical historical record for governance disputes

## 7. Required policy questions before integration

Before UnifAI uses a system like MemPalace deeply, three things should be specified:

### Write policy
- who can write
- what kinds of events can be written
- whether entries can be modified or deleted
- how provenance is preserved

### Read boundary
- which agents can read which classes of memory
- whether Oracle can access raw memory or only derived facts
- whether Wilson / UI layers can ever see raw memory directly

### Trust boundary
- whether memory-derived facts are advisory only
- how memory claims are distinguished from runtime-verified facts
- how memory is prevented from becoming an implicit hidden policy engine

## 8. Relationship to UnifAI architecture

This fits a three-power framing:
- Supervisor / world physics = enforcement power
- MemPalace / dreaming layer = memory power
- Wilson / StarUI = narrative power

Only enforcement power should be authoritative.

MemPalace belongs on the memory side of that boundary.

## 9. Recommendation

### Recommendation: use as a bounded sidecar, not a core governor

Good next step:
- experiment with MemPalace at the Dream / Gaia layer
- keep it outside the enforcement path
- treat it as a recoverable, inspectable memory assistant rather than a truth engine

### Recommendation status
- **Use for long-term memory experiments:** Yes
- **Use for reflection / dream layer:** Yes
- **Use as governance authority:** No
- **Use in direct policy loop:** No

## 10. One-line summary

**MemPalace is a strong candidate for UnifAI's long-term memory sidecar, as long as it remains outside the authoritative governance loop and never becomes the system's hidden constitution.**
