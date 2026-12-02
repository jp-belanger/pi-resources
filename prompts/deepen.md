---
description: Rewrite a task prompt to go deeper, the way a top professional would approach it
argument-hint: "[prompt or task to deepen]"
---

I want a deeper version of this task, not a bigger one.

Task to deepen:
${@:-Use the most recent task or prompt in the current conversation.}

Before you rewrite it, answer these four questions. Be specific to this task and field. Do not give generic advice.

1. **What would a top professional do here that I am not asking for?** Name the steps, checks, or questions an expert in this field would treat as essential.
2. **What is the rawest material they would start from?** Name the primary sources, data, or artifacts they would use instead of summaries, reviews, or other already-digested material.
3. **What specific methods and tools would they use?** Name actual techniques, instruments, software, or procedures. Do not just name categories.
4. **What would show the result is right, other than you or me?** Name an independent check, such as a test, measurement, external dataset, reproducible procedure, or domain authority.

Then rewrite my prompt so it asks for exactly that. Keep the original goal and scope. Add depth, not breadth. Output the rewritten prompt in a single fenced block so I can copy it.
