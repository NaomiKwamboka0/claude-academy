Lesson 5: Implementing a client

Link: https://academy.claude.com/courses/introduction-to-model-context-protocol/implementing-a-client

Usually a project builds a client or a server, not both. The course builds both to show how they fit.

- The client is my own wrapper class around the SDK's client session, so connections get cleaned up properly.
- Two core methods: list_tools() calls session.list_tools(), call_tool(name, input) calls session.call_tool().
- Test: uv run mcp_client.py prints the tool definitions. Then uv run main.py and ask for the contents of report.pdf.
