This is just my current setup. Feel free to reproduce it and if you find problems or improvements, let me know!

# Tools

- [Ghidra](https://github.com/NationalSecurityAgency/ghidra)
  - [GhidrAssistMCP](https://github.com/symgraph/GhidrAssistMCP) extension
- [OpenCode](https://opencode.ai/download)
- [Github Copilot Pro Subscription](https://docs.github.com/en/copilot/get-started/plans) $10/month (1st month free)

# Setup

1. Create a folder where you will configure all the repositories for the AI Agent to read and work on
2. Clone these repositories inside the folder. Depending on what you want to achieve, you may want to include other repositories related to the project.
   - https://github.com/Prof-Butts/xwa_ddraw_d3d11
   - https://github.com/JeremyAnsel/xwa_ddraw_d3d11
   - https://github.com/JeremyAnsel/xwa_hooks
   - https://github.com/JeremyAnsel/xwa_TgSmush
   - https://github.com/JeremyAnsel/JeremyAnsel.Xwa.Dat

3. Install/extract Ghidra and open it
   - Import the `XWINGALLIANCE.gzf´ database and save the project into a folder inside the top folder together with the git repositories.
   - Install the GhidrAssistMCP extension and enable it, both globally and in the XWINGALLIANCE project.

4. Copy the [AGENTS.md](https://gist.github.com/morallo/b4619a05aec586a7650fbabf68253131#file-agents-md) file into the top project folder.
5. Copy [opencode.json](https://gist.github.com/morallo/b4619a05aec586a7650fbabf68253131#file-opencode-json) file into the top project folder.
6. Install OpenCode Desktop (or you can use OpenCode CLI, but I find it easier with the GUI)
7. (Optional) Configure your Github Copilot or other AI model [API Keys in OpenCode](https://opencode.ai/docs/providers/#credentials).
7. Create a new Project in OpenCode pointing to the project folder.
8. Create a new Session with a free model and ask it to confirm that it has access to the Ghidra MCP server.
9. ...
10. ~~Profit~~! Prompt AI to make XWAU (even more) **AWESOME**