# Stage 21 Custody Design: Bootstrap vs Activation

This note captures a design discussion around Stage 21, secret bootstrap, operator custody, and why a superficially "more secure" installer flow can still be the wrong product shape.

The immediate trigger was review of installer/bootstrap refactor work that tried to improve secret handling through shell-level techniques such as temporary files, environment shaping, and cleanup. That work surfaced a deeper question:

> What should Stage 21 actually be trying to achieve?

The answer is not just "reduce shell leakage." The real question is about **custody design**.

---

## 1. The real problem is not only shell hygiene

Some proposed Stage 21 improvements focused on:
- temporary files
- tighter permissions
- `shred`
- avoiding some command-line expansion patterns
- reducing inherited environment state

Those details matter.

But they are not the whole design.

Stage 21 is not merely a shell-hardening problem. It is a question of:
- who creates the secret-protection key
- where that key lives initially
- when the human takes custody responsibility
- whether installation should block on backup/export ceremony
- what state the system is in before custody is confirmed

So the real design surface is:

> bootstrap, activation, custody, and trust state

not only argv/env/file handling.

---

## 2. Debian/Ubuntu as a useful reference, but not a complete model

A useful comparison came from Debian/Ubuntu privilege design.

Modern Debian/Ubuntu defaults generally push toward:
- root authority exists
- direct root-password usage is minimized
- normal operation happens through limited users
- privilege escalation is explicit (`sudo`)

This is a good reference for UnifAI in one important sense:

- broad authority should exist
- but not be part of normal operating flow

However, Linux login design does **not** fully solve the UnifAI problem.

Why not?

Because Stage 21 is not only about privilege escalation. It is also about:
- machine secret ingestion
- inter-process secret transit
- runtime grant boundaries
- operator custody
- recovery responsibility

So the lesson is:

> borrow the privilege philosophy, but design a stricter secret-transit and custody model than ordinary shell-era Linux habits.

---

## 3. The tempting but flawed installer-first approach

One possible design is:
- generate key material during installation
- immediately ask the user to copy/export/store it somewhere safe
- delete temporary material
- continue install

This looks appealing because it seems to close the loop early.

But it creates a bad operator moment:
- installation is already long and cognitively expensive
- the user may rush through the key-backup step without understanding it
- recovery implications are easy to miss
- support and trust problems are created later

This becomes a design trap:
- too much security ceremony in the middle of setup
- too little actual assurance that the ceremony was done well

So burying custody in a long installer is not automatically good design.

---

## 4. The selected direction: Plan B

The chosen direction was **Plan B**:

- generate key material locally during Stage 21
- store it securely by default on the machine
- do **not** require full backup/export ceremony during install
- defer human backup/export confirmation to a later activation flow
- treat the system as not fully trusted / complete until that confirmation happens

This choice balances:
- better secret custody architecture
- lower installation burden
- more deliberate human ceremony later

Plan B is intentionally a split model:

### Bootstrap phase
- establish initial secure local state
- avoid fake claims of completed custody
- keep installation moving

### Activation phase
- explain what the key controls
- require deliberate backup/export or confirmation workflow
- make recovery responsibility explicit

This is a much healthier product shape than pretending the installer itself is the right place for the full custody ritual.

---

## 5. Why this matters for doctrine

This discussion is important because it reflects a deeper UnifAI principle:

> Correct security architecture is not the same as shoving all security ceremony into the earliest possible step.

A system can be more secure in principle and still have a worse operational design if it overloads the user at the wrong time.

So Stage 21 should be judged not only on:
- whether secrets touch argv
- whether env is minimized
- whether temp files are 0600

but also on:
- whether the human meaningfully takes custody
- whether recovery expectations are explicit
- whether trust state is honestly represented

---

## 6. Resulting issue split

To keep this design actionable, the work was split into three follow-up issues:

- local key generation during Stage 21 with deferred backup confirmation
- activation flow for key export and backup confirmation
- trust gating while backup/export confirmation remains incomplete

This split matters because it prevents Stage 21 from becoming one fuzzy mega-problem.

---

## 7. The key principle

The conclusion of this discussion can be stated simply:

> Stage 21 should establish secure local custody boundaries, but the human backup/export ceremony should happen in a deliberate activation flow, not as an easily-skipped side quest buried inside a long installer.

That is the design worth preserving.
