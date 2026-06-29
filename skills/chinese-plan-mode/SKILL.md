---
name: chinese-plan-mode
description: Use when Codex is in Plan Mode and needs to produce a final proposed_plan. Ensure the final proposed_plan body is written in Chinese while preserving code identifiers, file paths, commands, API names, configuration keys, and quoted error text in their original form.
---

# Chinese Plan Mode

Use this skill only for Plan Mode finalization. It controls the language of the final `<proposed_plan>` block; it does not force every intermediate message or technical artifact into Chinese.

## Final Plan Language

- Write the title, section headings, explanations, test plan, and assumptions inside the final `<proposed_plan>` block in Chinese.
- Keep code identifiers, file paths, commands, API names, configuration keys, package names, and exact error text in their original language.
- If the user explicitly asks for an English final plan, follow the user's latest request.
- If the user writes in Chinese, prefer Chinese for any clarifying questions or short planning updates, but only the final `<proposed_plan>` is mandatory.

## Plan Shape

- Keep the required `<proposed_plan>` opening and closing tags exactly as written.
- Use concise Markdown inside the block.
- Include the usual implementation-ready sections: summary, key changes, test plan, and assumptions.
- Do not translate literal tags such as `<proposed_plan>`, filenames such as `SKILL.md`, or command examples.
