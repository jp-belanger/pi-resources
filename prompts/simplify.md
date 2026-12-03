---
description: Simplify a diff so it results in net less code
argument-hint: "[git range, files, or guidance]"
---

Do a pass through the uncommitted changes (`git diff HEAD`) and apply simplifications that result in a net reduction in code. If the guidance below names a different range or files, use that instead.

Additional guidance: ${@:-None.}

Only touch code added or changed by the diff. Behavior must stay the same.

Look for:

- Over-defensive validation: checks already guaranteed earlier, or failures that would already produce an acceptable error downstream.
- Over-generalized functions, and small helpers used only once that read better inlined.
- Tests that are redundant or not valuable enough to maintain.
- Dead code, and comments that restate the code.

Apply the changes, then run the relevant checks and tests. Summarize each change with its location, why it is safe, and the approximate lines saved.

There may be none. If so, say so; do not invent changes.
