Lesson 4: Your first prompt

Link: https://academy.claude.com/courses/claude-code-101/your-first-prompt

Shift + Tab cycles the permission modes: manual, accept edits, auto, and Plan Mode. None is right or wrong, it depends on how much oversight I want.

Plan Mode reads files and runs shell commands to study the codebase and research my idea, without editing source files. It asks clarifying questions and returns a detailed plan it can then carry out. Good for multi-step features and for a safe code review.

The lesson's example: open the project root, run claude, press Shift + Tab until the status bar shows plan mode, and ask for a dark mode toggle in the header with a contrast colour that fits the existing light theme. Review the plan, accept it, and Claude works through it, checking in depending on the mode.

Try it (to do on a project I know well)
Run claude, switch to plan mode, ask for one small change I'd make anyway, and before accepting check whether the plan names the files I expected. If not, say what it missed and read the new plan.

Rule: be as descriptive as possible. Use Plan Mode so Claude digs into the details before any code is written.

My result: (to fill in)
