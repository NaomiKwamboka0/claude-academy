Lesson 3: Installing Claude Code

Link: https://academy.claude.com/courses/claude-code-101/installing-claude-code

Needs a Pro, Max, Ultra, Team or Enterprise plan, a Claude Console account, or access through a supported cloud provider such as Amazon Bedrock. The free plan doesn't include Claude Code.

Ways to install
- Terminal on macOS, Linux or WSL: curl -fsSL https://claude.ai/install.sh | bash. Homebrew (brew install --cask claude-code) works but doesn't auto-update.
- Windows PowerShell: irm https://claude.ai/install.ps1 | iex. CMD and winget (Anthropic.ClaudeCode) also work. winget doesn't auto-update either.
- After install, run claude in my project folder. If the command isn't found, open a new terminal. Setup asks for a theme and sign-in (account or API key). Claude can reach the folder I start it in and everything below it.
- VS Code: install the Anthropic extension with the blue check, restart if needed, then Command Palette, "Claude Code Open in New Tab".
- JetBrains: install Claude Code in the terminal first, then the plugin from the JetBrains Marketplace, restart the IDE.
- Desktop app: includes Claude Code, so no terminal install is needed. Open the Code tab. It lets me pick a folder, set permissions and use a cloud environment.
- Web: claude.ai/code, GitHub repositories only.

Which one: the terminal gets features first. IDEs feel nearly the same. Desktop is good for letting Claude run in the background. Web is good for working on a GitHub repo remotely.

Security habit: the curl | bash line runs a script from the internet. It comes from claude.ai, the official source. Check the address before running any install line like it.
