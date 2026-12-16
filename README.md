# Elodus for Claude

Elodus (https://elod.us) is a shared workspace for a project's documents, slide decks, interactive apps, data models, business processes, work orders and research. This plugin connects Claude to your Elodus workspaces so Claude can read what is there and create or change things on your behalf, the same way the Elodus app for ChatGPT does.

## What it includes

- **The Elodus connector**, a remote MCP server at `https://elod.us/oauth-mcp`. You sign in to Elodus once (OAuth) and choose which workspaces Claude may use.
- **The `elodus-workspace` skill**, which teaches Claude how to work well in a workspace: start by checking what exists, pick the right tool for documents, decks, apps and data, pass references through instead of guessing, and handle approvals, locks and the Trash.

## What it sends and where

The plugin runs nothing on your computer. Claude calls the Elodus server at `elod.us` only when you ask it to work in Elodus, and only with the workspaces you allowed at sign-in. Requests carry the content Claude reads or writes in those workspaces. Elodus doesn't read your Claude chat history or files. Some workspaces queue Claude's changes for a person to approve. Deleted items go to the workspace Trash and can be restored for 30 days.

## Getting started

1. Create a free account at https://elod.us.
2. Install this plugin, then connect Elodus when Claude asks you to sign in.
3. Ask Claude something like "In my Elodus workspace, draft a project brief and a five-slide deck from it."

## Support and policies

- Help and contact: https://elod.us
- Privacy policy: https://elod.us/privacy
- Terms: https://elod.us/terms

## License

The plugin files in this repository are released under the MIT License. The Elodus service itself is provided under the Elodus terms.
