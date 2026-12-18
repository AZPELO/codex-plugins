# Figma Console for Codex

The `figma-console` plugin from the `azpelo` marketplace connects Codex to your open Figma Desktop file through [Southleft’s Figma Console MCP](https://github.com/southleft/figma-console-mcp). Use it to check spacing and typography, find layers with no variable bindings, or edit components and Auto Layout settings.

## Install on Windows

You’ll need Git, a version of the Codex CLI that supports `codex plugin`, Node.js 20 or later with npm and npx, Figma Desktop, and access to the npm registry. You can inspect your selection and edit the open file without a Figma token.

Run these commands in PowerShell to add the marketplace from GitHub and install the plugin.

```powershell
codex plugin marketplace add azpelo/codex-plugins
codex plugin add figma-console@azpelo
```

If you already have a local copy of the repository, replace the first command with `codex plugin marketplace add .` and run it from the repository root. If `codex plugin marketplace list` already shows `azpelo`, run only the second command.

## Connect to a Figma file

1. Restart Codex and open a new chat. Codex starts the local MCP server, which prepares the Desktop Bridge files.
2. In Figma Desktop, go to **Plugins → Development → Import plugin from manifest…** and select the file below. You only need to import it once.

   ```text
   %USERPROFILE%\.figma-console-mcp\plugin\manifest.json
   ```

3. Open the Figma file you want to work on and select **Plugins → Development → Figma Desktop Bridge**. Keep the plugin window open while you work.
4. Select a frame and send this prompt to Codex to test the connection.

   > Run `figma_get_status` with `probe=true` to check the connection. Tell me the name of the open file, the selected frame’s name, and its dimensions. Don’t make any changes.

If the file name and frame dimensions match what you see in Figma, you’re ready to go. For example, ask Codex to check adjacent cards for inconsistent spacing and suggest fixes before making any changes.

## Set up a Figma token for the REST API

Some requests for version history, comments, and published libraries require a [Figma personal access token](https://help.figma.com/hc/en-us/articles/8085703771159-Manage-personal-access-tokens). Grant only the permissions you need.

1. Open the **installed plugin’s configuration file**. For version 1.0.0 with the default Codex installation path, run this command in PowerShell.

   ```powershell
   notepad "$env:USERPROFILE\.codex\plugins\cache\azpelo\figma-console\1.0.0\.mcp.json"
   ```

2. Under `mcpServers.figma_console.env.FIGMA_ACCESS_TOKEN`, replace `figd_YOUR_TOKEN` with your full token and save the file.
3. Restart Codex and ask it to retrieve the version history of a Figma file you can access.

> **Important**
> The configuration file stores your token in plain text and passes it to the MCP server through an environment variable. Never paste your token into a chat or a file tracked by Git. Reinstalling the plugin may reset the token. If you’ve set `CODEX_HOME`, look for `plugins\cache` under that directory.
