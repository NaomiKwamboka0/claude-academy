Lesson 12: Validating skills for plugins

Link: https://academy.claude.com/courses/introduction-to-claude-cowork/validating-skills-for-plugins

A skill I build is a small product other people will use. I know how to work around its failures, a teammate doesn't: they phrase things differently, give different inputs, or hit an edge case just outside what it was designed for. An eval is just a try-out: a realistic request goes in, I look at what comes out, and I tell Claude what to fix. No code, only my judgment.

How it works (skill-creator, the built-in helper for making skills)
1. Skill-creator comes up with two or more realistic prompts someone might use.
2. For each it produces a pair of outputs: one using my skill, one answering the same prompt without it. The second is the comparison point, so I can see what difference the skill makes, not only whether the output is okay.
3. I review each pair in plain English on the review page and answer two questions: is the skill version the one I'd use (and what made it better), and if not, what is missing or off? Be specific. "The tone is too formal" or "it skipped the executive summary" helps, "this isn't quite right" doesn't.
4. Claude revises the skill from my feedback and I run the same prompts again to see if the change stuck.

Iterate: change one thing at a time so I can tell what moved the needle. It is a loop, not a one-time gate. Most skills are ready after one or two rounds. The bar for shipping is not perfect evals. It is that the cases I care about pass meaningfully better than the baseline, and that I've named the cases the skill doesn't handle yet. If the first pass already looks great, I'm done.

For Roxan (important)

Every skill Roxan makes should go through this before Naomi relies on it: two or three realistic prompts, with-skill against without-skill, one fix at a time. For the CV skill the realistic prompts are real jobs (Saab, Gates, Netflix). The baseline question is "is this better than what Claude would write with no skill", and the answer must be yes. Also write down the cases it does not handle, in the skill itself.
