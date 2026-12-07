Lesson 11: MCP in Claude Code

Link: https://academy.claude.com/courses/claude-code-101/mcp

The Model Context Protocol is an open standard that lets Claude Code connect to external tools and data. A lot of context lives outside the codebase: databases, productivity apps, public repos. Examples: a Linear server for issues, a docs server like Context7 for up-to-date dependency documentation.

Adding servers: claude mcp add. Two types: HTTP servers (remote, hosted by the provider) and stdio servers (local processes on my machine). Inside a session, /mcp shows what's connected, the status, and lets me disable servers.

Scope
- Local: this project only, just me.
- User: all my projects.
- Project: a .mcp.json file checked into version control, so everyone on the codebase gets the same servers.

Context cost: each connected server puts its tool names and instructions in the context even when unused. Run /mcp and switch off what I'm not using. If a tool has a CLI equivalent (gh for GitHub, aws for AWS) the CLI is lighter, because it doesn't add a listing per tool. Tool search is on by default, so full tool definitions stay out of the context until needed. A skill that explains how to use a server's tools well pairs nicely with it.

For Roxan

Same lesson as before: connectors cost context. Roxan should only use the ones the task needs, and prefer a CLI like gh when one exists. The GitHub login token in this session is broken, so for repo work the attached-repo route is what worked.
