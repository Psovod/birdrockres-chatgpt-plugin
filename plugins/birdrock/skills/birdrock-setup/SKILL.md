---
name: birdrock-setup
description: Help a ChatGPT workspace admin import, connect, or update the Birdrock marketplace plugin and production MCP.
---

# Set up Birdrock

Use this skill when someone runs setup or asks how to connect or update Birdrock.

1. In the intended workspace, look for a registered Birdrock app connected to [the production MCP](https://api.birdrockres.com/mcp). Reuse it if available.
2. If the workspace needs an app, open [ChatGPT Plugins](https://chatgpt.com/plugins), choose **+ â†’ Add custom MCP server**, and enter `https://api.birdrockres.com/mcp`. Select **OAuth**. Select **CIMD** if shown and leave the client ID and secret blank, then create the plugin.
3. Open the registered app and select **Connect**. Each user signs in to their own Birdrock account and approves access. To test, open a fresh chat, select the registered Birdrock plugin, and ask it to find a property by name.
4. If this package loads skills without live tools, select the registered Birdrock app for the lookup. If the imported plugin is marked **Desktop only**, use the registered workspace app for web chat. Workspace access settings and individual Birdrock authorization apply.

For package updates, ChatGPT checks the marketplace branch daily. An admin can choose **Admin Console â†’ Plugins â†’ Marketplaces â†’ Birdrock â†’ Sync now** to check immediately. Server fixes take effect on existing connections to the same URL. When tool definitions change, refresh tool discovery in the workspace app settings if available.

Guide the admin through the menus and let users complete their own Birdrock authorization.
