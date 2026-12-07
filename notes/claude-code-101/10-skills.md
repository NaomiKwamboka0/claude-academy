Lesson 10: Skills in Claude Code

Link: https://academy.claude.com/courses/claude-code-101/skills

A skill is a Markdown file (SKILL.md, plus optional scripts and resources) that teaches Claude something once, and Claude applies it automatically when it fits. If I explain the same thing again and again (coding standards, how I want PR feedback structured, my commit message format), that is a skill waiting to be written.

The description is how Claude decides. It compares my request to every available skill description and activates the ones that match. Only the name and description load at first, so a skill doesn't fill the context. The full body loads when it is needed.

Where they live
- Personal skills: ~/.claude/skills, they follow me across all projects (my commit style, my documentation format, how I like code explained).
- Project skills: .claude/skills in the repo root. Anyone who clones the repo gets them (team standards, brand guidelines, fonts, colours).

Skills vs CLAUDE.md: CLAUDE.md loads into every conversation (rules that always apply, like TypeScript strict mode). Skills load on demand and are task specific (a PR review checklist doesn't need to sit in context while debugging).

Correction from the course: the video says slash commands run only when typed. Custom commands have been merged into skills now. I can type /name to run a skill, and Claude can run it too when it recognises the situation. To stop Claude running one by itself, add disable-model-invocation: true to its frontmatter.

Deeper course: Introduction to agent skills (on my list).

For Roxan

Two things to act on. First, the description is the whole trigger, so each of Naomi's skill descriptions should say plainly what it does and when to use it, with her real trigger words. Second, rules that apply to everything go in CLAUDE.md and rules for one job go in a skill. Her skills already follow this split: personal-humanizer, keep-calendar-updated, skycastle-slack-feed.
