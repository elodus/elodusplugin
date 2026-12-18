# Elodus for Claude

Elodus (https://elod.us) is a shared workspace for a project's documents, slide decks, interactive apps, data models, business processes, work orders and research. This plugin connects Claude to your Elodus workspaces so Claude can read what is there and create or change things on your behalf, the same way the Elodus app for ChatGPT does.

## What it includes

- **The Elodus connector**, a remote MCP server at `https://elod.us/oauth-mcp`. You sign in to Elodus once (OAuth) and choose which workspaces Claude may use.
- **The `elodus-workspace` skill**, which teaches Claude how to work well in a workspace: start by checking what exists, pick the right tool for documents, decks, apps and data, pass references through instead of guessing, and handle approvals, locks and the Trash.

## What Claude can do in your name

The connector's tools can change things, not only read them. Within the workspaces you allow, and with your own Elodus permissions, Claude can:

- **Create and change** documents, slide decks, apps, data models, business processes, work orders, memories and research collections.
- **Delete** items in your workspace: documents, sections, apps and their stored data, tables, databases, folders, work orders, memories, saved searches and other items. Deleted items go to the workspace Trash and can be restored for 30 days. For items that hold content, the first delete call removes nothing and asks Claude to confirm with you first.
- **Send changes to services you have connected to Elodus**, only if you connected them yourself: commit files to your GitHub repositories, write files in your Overleaf projects, create, update, comment on, move and link Jira issues, and create, update and attach files to Confluence pages. These changes happen in those services under your own account.
- **Change visibility inside a workspace**: whether a memory is shown to AI assistants, who in the workspace can see a saved search, and whether an app's collected answers can be read by the app itself (for polls and shared lists).
- **Spend your Elodus AI credits**: Claude can turn AI on for an app, and each AI answer in that app is then paid from your AI credits, up to a daily limit. Claude can also create AI tools; those are paid from your credits too, but they start off and only you can turn them on, from your browser.

Claude can't share or publish anything outside your workspace: public links and sharing with other people are set by a person in Elodus. Claude can't pay or buy anything, change your plan or billing, or invite people or change their access. A workspace owner can also require a person to approve every change Claude makes before it takes effect, and can lock items so Claude can't change them.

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
