Lesson 6: Refine Claude's work through memory and instructions (page slug: refine-claudes-learning-through-feedback)

Link: https://academy.claude.com/courses/introduction-to-claude-tag/refine-claudes-learning-through-feedback

Two places for things that should last beyond one thread
- Memory: notes Claude keeps about the channel and my work. I change it by telling Claude in a message. Use it for things picked up as it works: corrections, preferences, who owns what. Loosely held, good for trying a rule out.
- Channel instructions: rules a person types into the channel's settings page (Configure, under any Claude reply). Claude reads them at the start of every thread. Use for the channel's purpose, tone, when to reply, what never to do. If a note and an instruction disagree, Claude follows the instruction.

Instructions are guidance Claude follows closely, not a hard lock. For anything that must never happen, use a setting or an access control, not a sentence.

Memory in practice
- Add: "@Claude remember for this channel: ..."
- Show: "@Claude what do you remember about this channel?"
- Correct: "remember for this channel: [corrected version]"
- Remove stale: "@Claude that's outdated, forget the entry about [topic]"
- Scope: channel notes apply in that channel only. In a DM, notes stay with that DM. Workspace notes apply everywhere, are saved only from a public channel, and only for things everyone should know, like a company-wide naming rule. Owners can view, edit and delete notes in Claude Tag's admin settings.
- Notes go stale as the organisation changes, so review them now and then.

Instructions: example for a bug triage channel: purpose, when to start a thread (an error ID appears), what to do (look it up, link the dashboard, propose an owner), when to stay quiet (unless tagged), length (under six lines, link to logs), where to file (the tracker with a label), and a hard rule (investigation is read-only, never touch production). Changes apply to new threads, so test in a fresh one. Anyone in the channel with a Claude account at the organisation can usually edit, unless an admin locks it.

Rule of thumb: try a rule out in memory. When it has settled and must hold every time, promote it to instructions.

When results aren't what I expected
- Thin or generic replies: Claude lacks the tools my work lives in. Ask the channel manager to connect them (my own connectors can cover my requests).
- Answers things it should leave alone: unclear role. Give it a job in the instructions.
- Same correction keeps coming up: say "remember for this channel".
- Doesn't respond: not turned on for this channel.

Try it (hands on, 5 minutes): ask what it remembers, work on a regular task and notice where its approach doesn't match how my team thinks, name the missed principle ("we always check what we shipped before recommending something new"), save it with "remember for this channel", then give similar work in a new thread. Done when I've added a note and seen the next answers shift.

Key takeaway: say it in the channel, and promote what must hold every time into instructions.

My result: (to fill in)

For Roxan (this is the closest match so far)

Roxan's setup has the same two layers. Naomi's saved preferences are the memory layer: learned, easy to change. A hook or CLAUDE.md rule is the instruction layer: it holds every time. The rule from this lesson applies directly: try a preference out first, and promote it to a hook or CLAUDE.md only when it has proven it must never be missed (for example "no Claude co-author lines"). Anything that truly must never happen belongs in a block (a PreToolUse hook), not a sentence. Also schedule a review so stale notes get removed.
