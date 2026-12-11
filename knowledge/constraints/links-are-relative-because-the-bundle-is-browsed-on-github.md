---
type: Constraint
resource: /index.md
title: Links here are relative, because the spec and the reference agent disagree
description: "OKF section 6.1 recommends a link that begins with a slash, and the upstream authoring prompt forbids one because it breaks GitHub rendering. Both are right about their own concern, and this bundle lives in a git repo."
tags: [okf, links, github]
generated: { by: claude/opus-5, at: 2026-08-27T06:15:16Z }
sources:
  - id: okf-spec
    resource: https://github.com/open-knowledge-format/open-knowledge-format/blob/0b87c52c6ef999286c745e19998fdfcd03d5dbee/SPEC.md
    title: "https://github.com/open-knowledge-format/open-knowledge-format/blob/0b87c52c6ef999286c745e19998fdfcd03d5dbee/SPEC.md"
---

# Two upstream rules, pointing opposite ways

Section 6.1 calls a bundle-relative link the recommended form, because it survives a file
move.[^okf-spec] The reference authoring prompt says the opposite in bold: never start a link with a
slash, because that breaks GitHub rendering.

# This bundle follows the prompt

A bundle in a git repo is read on GitHub, so a link that renders as a 404 is worse than a link that
a file move can break. The reason is written down here because the spec text is what a reader finds
first, and the deviation otherwise reads as a mistake.

`T-40` asserts it: no line in any bundle file carries a link opening at the root.

[^okf-spec]: the OKF 0.2 spec, section 6.1, against the reference agent prompt in the same repo.
