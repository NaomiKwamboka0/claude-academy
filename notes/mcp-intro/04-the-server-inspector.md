Lesson 4: The server inspector

Link: https://academy.claude.com/courses/introduction-to-model-context-protocol/the-server-inspector

A browser inspector tests a server without a full app.

- Run mcp dev mcp_server.py (needs uv and Node 22.19 or later). Without uv: npx @modelcontextprotocol/inspector mcp run mcp_server.py. It prints a local URL on 127.0.0.1:6274.
- Switch the server to Connected, then use the Tools, Prompts and Resources tabs.
- Server state stays between calls, so I can edit a document and then read it back to check.
