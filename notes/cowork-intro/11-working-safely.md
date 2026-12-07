Lesson 11: Best practices for working safely (page slug: permissions-usage-choosing-your-model)

Link: https://academy.claude.com/courses/introduction-to-claude-cowork/permissions-usage-choosing-your-model

The floor: Claude always asks before deleting, and in the default mode before sending or sharing. These are the habits I add.

Set up so mistakes can't reach what matters
- Use a dedicated working folder, never Documents, Downloads or Desktop. Move or copy in what's needed.
- Back up anything irreplaceable somewhere Cowork can't reach (cloud backup, another folder, a disconnected drive).
- Test new workflows on copies first. A Friday scheduled task runs the first time against a copy.

Write prompts that leave no room for the wrong action
- Be specific about destructive verbs. "Cut the section" could mean remove from view or delete from the file. Say "remove the section from the draft, but keep the file", or "add a new appendix, don't rewrite the existing sections".
- Name the bounds: "only the 3 most recently updated files", "only contracts that closed in Q3", "don't message anyone, draft only".
- Use scheduled tasks for drafts at first, not sends.

Three checks while it runs
1. Read the plan once (progress tab). Right steps, right order, right sources?
2. Watch for unexpected patterns: files or sites I didn't mention, or scope creeping. Stop it if something feels off.
3. Approve confirmations deliberately. Stay in "Ask before acting" for anything that sends, posts or shares, and actually read the prompt. Most mistakes come from clicking through a confirmation that wasn't quite the action I meant.

When Cowork is not the right tool: regulated workflows needing an audit trail (Cowork activity isn't in audit logs or data exports, though the Compliance API returns Cowork session transcripts for Claude Enterprise), anything I wouldn't trust a quick colleague to do unsupervised (sending a legal document to a counterparty, posting a public announcement, pushing a customer-facing change: Claude prepares, I ship), and highly sensitive personal data outside what IT has approved.

Further reading named in the lesson: "Use Claude Cowork safely".

Reflection questions
1. Which folder would I point Claude at, and is anything inside it unreachable-worthy or irreplaceable?
2. Is there a destructive verb in my prompt that needs to be more specific?
My answers: (to fill in)

For Roxan

Her rules should say: draft first, never send, post, submit or share for Naomi without her yes, name the bounds in every prompt, and use a copy for first runs. The application portals are exactly the "Claude prepares, you ship" case.
