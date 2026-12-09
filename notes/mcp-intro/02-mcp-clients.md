Lesson 2: MCP clients

Link: https://academy.claude.com/courses/introduction-to-model-context-protocol/mcp-clients

The client is the bridge between my app and the MCP servers.

- Transport agnostic: usually stdin/stdout on one machine, but also HTTP or WebSockets.
- Main messages: ListToolsRequest and ListToolsResult (what tools do you have), CallToolRequest and CallToolResult (run this tool with these arguments).
- Flow for a question: my server asks the client for tools, sends the question plus tools to Claude, Claude picks a tool, the client calls it on the MCP server, the result goes back to Claude, Claude answers.
