Lesson 8: Defining prompts

Link: https://academy.claude.com/courses/introduction-to-model-context-protocol/defining-prompts

Prompts are tested, ready-made instructions a server offers, usually better than what a user would write.

- @mcp.prompt(name, description) on a function that returns a list of messages (base.UserMessage). Example: a /format command that tells Claude to rewrite a document in markdown using the edit tool.
- Benefits: consistent results, domain knowledge built in, reusable across clients, fixed in one place.
- Check the exact messages in the inspector before users rely on them.
