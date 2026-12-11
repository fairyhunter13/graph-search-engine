---
okf_version: "0.3"
title: graph-search-engine knowledge
description: Decisions, constraints and runbooks that explain why graph-search-engine is built the way it is.
---

# Subdirectories

* [attesters](attesters/index.md) - Deterministic code that grades a measurement receipt. No model
  call, no network, safe to run consumer-side.
* [constraints](constraints/index.md) - Facts about the ground this repo stands on, which no
  decision here can change.
* [decisions](decisions/index.md) - Choices taken, with the alternative rejected and the evidence
  that would reverse them.
* [computations](computations/index.md) - The load-bearing numbers, each one a contract naming its
  executor, its receipt and its attester.
* [references](references/index.md) - Facts from outside this repo that no citation can reach,
  written down so a reader who cannot fetch them still has them.
* [policies](policies/index.md) - The rules this repo holds itself to.
* [skills](skills/index.md) - The run procedures an Attested Computation names in its executor.
* [defects](defects/index.md) - what went wrong here, what caused it, and what holds it now.
