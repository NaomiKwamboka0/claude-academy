Lesson 9: Plugins

Link: https://academy.claude.com/courses/claude-code-in-action/plugins

A plugin is one installable unit: skills, subagents, hooks, MCP configs and more, with one version.

- Install in a session: /plugin install name@marketplace. For a team, add a private marketplace once: /plugin marketplace add org/repo. Browse in the Discover tab, manage in /plugin on the Installed tab.
- Read before installing. A plugin runs code with my privileges and its hooks fire on matching tool calls. Look at hooks/hooks.json, .mcp.json, bin/ and plugin.json. Listed is not trusted.
- Plugin hooks run alongside mine and don't replace them. A mod (code inside Claude Code) can stop my hook from running, so be extra careful.
- Skills, agents and commands are namespaced as /plugin-name:skill-name.
- To package my own: copy skills, agents and .mcp.json over, move the hooks object into hooks/hooks.json, change the script path to ${CLAUDE_PLUGIN_ROOT}/hooks/, test with claude --plugin-dir ./folder, then delete the originals so hooks don't run twice.
- plugin.json is optional. Name is the only required field. Version it.
- Cloud sessions don't load plugins I install myself, so keep a security hook in the repo.
