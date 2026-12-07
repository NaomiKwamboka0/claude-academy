Lesson 8: Connecting your tools

Link: https://academy.claude.com/courses/claude-101/connecting-your-tools

Connectors let Claude reach the tools where my work lives, so I can ask about the real spreadsheet or email thread instead of pasting a copy. Claude can search and read them and, where the connector allows, take actions. They run on the Model Context Protocol (MCP), described as USB-C for AI: one standard way to plug into many apps.

Two kinds
- Web connectors for cloud services (Google Drive, Gmail, Slack, Notion, Asana, Linear, Stripe, and more).
- Desktop extensions that run on my computer through the Claude Desktop app, for local files, browser control and native apps.

Rule of thumb: local files and tools use a desktop extension, internet services use a web connector. The directory lists connectors, not apps, so Jira and Confluence both sit under Atlassian. If a tool has no entry I can add a custom connector.

Setting up a web connector: find it in the directory, connect, sign in on the service's page, check the permissions Claude asks for, then test with "Can you access my [tool]?". On Team and Enterprise an Owner has to add it first. Desktop extensions: Settings, search Extensions, Install.

Security: permissions are scoped and I can switch each one off. Claude sees only what I can see. I can disconnect any time. Only install connectors from trusted sources, same as skills.

Reflection questions

1. Which daily tool would be most valuable to connect?
2. Which tasks make me copy and paste that a connector could do?
3. Where would combining several connected sources save me the most time?

My answers: (to fill in)

For Roxan

Already connected here: Google Drive, Indeed, memory, and the browser. Google Calendar and Slack are what the calendar and SkyCastle skills depend on, so those two are worth checking.
