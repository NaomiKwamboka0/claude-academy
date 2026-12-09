Lesson 7: GitHub Actions and Code Review

Link: https://academy.claude.com/courses/claude-code-in-action/github-actions-and-code-review

- Code Review posts findings on pull requests, with nothing to host. Needs a Team or Enterprise plan and an organization Owner to set it up. It only comments. It never approves, blocks or pushes fixes.
- Run /code-review in my terminal to check a diff before I push. --fix applies the findings.
- The GitHub Action (anthropics/claude-code-action@v1) runs any job I'd write a workflow for. A repo admin sets it up with /install-github-app, which saves the API key as a repo secret.
- With no prompt it waits for @claude in a comment. With a prompt it runs when the event fires, including on a schedule.
- Limit each run with claude_args: --max-turns (cap the loop), --allowedTools (start read-only), --permission-mode dontAsk (deny anything unlisted).
- Other sign-ins: a subscription token, Bedrock, Vertex, Foundry.

I'm on neither plan for Code Review, so the Action is the one to try.
