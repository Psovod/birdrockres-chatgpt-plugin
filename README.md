# Birdrock marketplace

The Birdrock marketplace includes the mobile logo, records and setup skills, and the production MCP server. Codex desktop and ChatGPT web use the same Birdrock account and approve their connections separately.

## Codex desktop

1. In Codex, open **Plugins** and add `Psovod/birdrockres-chatgpt-plugin` as a GitHub marketplace. Open the marketplace and install **Birdrock**.
2. In Birdrock's plugin details, open the settings gear beside **Birdrock** under **MCP servers** and select **Authenticate**. You can also find the server under **Settings → MCP servers**.
3. Sign in on the Birdrock page and approve the connection. The browser returns authorization to Codex on a local callback.
4. Open a new Codex chat, select Birdrock, and try a property lookup. To revoke access, open Birdrock's **Connected apps**, select **Codex**, and choose **Revoke access**.

[Codex MCP setup](https://learn.chatgpt.com/docs/extend/mcp#configure-in-the-chatgpt-desktop-app)

## ChatGPT web workspace

1. Open [ChatGPT Admin Console](https://admin.openai.com) and select the intended workspace.
2. Go to **Plugins â†’ Add â†’ Import marketplace**.
3. Set **Source** to `https://github.com/Psovod/birdrockres-chatgpt-plugin`. Leave **Path** blank and select branch `main` so updates can follow it.
4. Authorize GitHub if ChatGPT prompts you. The public marketplace is available without a repository invitation.
5. Review the import and choose who can install Birdrock in that workspace.

[OpenAI marketplace import guide](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github)

### Connect live Birdrock tools

Each workspace can reuse its existing production Birdrock app. If it needs one, open **ChatGPT Plugins â†’ + â†’ Add custom MCP server**. Use `https://api.birdrockres.com/mcp`, choose **OAuth**, select **CIMD** if shown, and leave the client ID and secret blank. Create the app and make it available to the intended workspace roles.

Each user opens the registered app, selects **Connect**, and signs in to Birdrock to approve access. Try a property lookup in a new chat with the registered app selected. ChatGPT may label a marketplace plugin that declares an MCP server **Desktop only**. In web chats, use the registered workspace app for live tools.

[OpenAI custom MCP setup](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)

## Publish an update

- For skills, branding, or package settings, update `plugins/birdrock/`, keep the plugin name `birdrock`, and bump its version in `plugin.json`. Merge those changes to `main`. ChatGPT checks for marketplace updates daily. Admins can choose **Marketplaces â†’ Birdrock â†’ Sync now** for an immediate check.
- For server fixes, deploy Birdrock at the same MCP URL. Existing connections use the updated server. If tool definitions change, admins can refresh tool discovery where that option is available.

If a workspace already installed the ZIP and wants to retain that plugin's existing ID and settings, follow OpenAI's existing-plugin migration procedure with a marketplace entry for that workspace. This shared marketplace has no workspace-specific plugin ID.

[OpenAI sync and migration guide](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github#move-an-existing-plugin-to-github-management)
