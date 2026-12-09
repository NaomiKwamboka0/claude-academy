Lesson 3: Verification skills

Link: https://academy.claude.com/courses/claude-code-in-action/verification-skills

The first skill to build is one that checks Claude's own work, so checking doesn't depend on me remembering to ask.

- The skill's description makes it fire when a change is finished. It runs the tests, reads the diff, checks no test was weakened to pass, and reports pass or fail with evidence.
- Done means the gates were run and observed, not that the code looks right.
- If I've typed the same multi-step instruction twice, it should be a skill.
- A skill folder can hold more than SKILL.md: a reference.md for depth (read only when needed) and scripts like check.sh (run, not loaded into context). Keep SKILL.md lean.
- Where rules go: always-on conventions in CLAUDE.md, procedures for one kind of task in a skill, rules Claude must not skip in a hook.
- Put it in .claude/skills in the project so the whole team gets it.

For Roxan: a CV check skill (one page, soft skills, project links) is the same idea.
