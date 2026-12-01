# graphify
- **graphify** (`~/.claude/skills/graphify/SKILL.md`) - any input to knowledge graph. Trigger: `/graphify`
When the user types `/graphify`, use the installed graphify skill or instructions before doing anything else.


## Coding workflow (skills)

When the user asks to implement, write, code, fix, edit, change, or update code  
(including short phrases like "fix it", "code it","recode it"),  
**always** do the following:

1. Invoke the `/programming` skill and follow it exactly to write/change the code.
2. After the code change is done, invoke the `/explain-code` skill and follow it exactly to explain what was written or changed.

Do this even if the request is short or casual. Prefer these two skills over writing code yourself without them.

If the user explicitly asks for a review, a full pipeline, or says "full code" or "review it", use `/full-code` instead (or also run `/code-review-pipeline`).

Only skip the skills when the user clearly says not to use them or only wants an explanation without changes.
