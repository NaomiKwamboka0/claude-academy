Lesson 4: The agent loop explained

Link: https://academy.claude.com/courses/claude-platform-101/the-agent-loop-explained

- An agent is Claude in a loop: ask, run the tool it wants, send the result back, repeat.
- Keep looping only while the stop reason is tool_use. Anything else ends the loop.
- Without that last check, a cut-off reply can be resent and billed again and again.

For Roxan: Every loop Roxan runs needs a clear stop.
