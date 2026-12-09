Lesson 3: Defining tools with MCP

Link: https://academy.claude.com/courses/introduction-to-model-context-protocol/defining-tools-with-mcp

The Python SDK builds the tool schema from a decorator and type hints, so no hand-written JSON schema.

- Server: FastMCP("DocumentMCP"). Tools use @mcp.tool(name, description) and Field(description=...) on each argument.
- Example server has read_doc_contents and edit_document over an in-memory dictionary of documents.
- Raise ValueError for a missing document. Errors work like normal Python exceptions.
- Install "mcp[cli]<2". Version 2 renamed FastMCP to MCPServer, so the import fails.
