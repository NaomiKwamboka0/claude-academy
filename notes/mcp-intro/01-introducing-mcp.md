Lesson 1: Introducing MCP

Link: https://academy.claude.com/courses/introduction-to-model-context-protocol/introducing-mcp

MCP is a communication layer that gives Claude context and tools without me writing all the integration code. An MCP client (my app) connects to MCP servers, which hold tools, prompts and resources and front an outside service.

- Without MCP I would write and maintain every GitHub tool schema and function myself. With it, a GitHub MCP server already has them.
- Anyone can write a server. Service providers often publish an official one.
- MCP is not the same as tool use. MCP supplies ready-made tool definitions and code. Tool use is how Claude calls tools. The difference is who did the work.
