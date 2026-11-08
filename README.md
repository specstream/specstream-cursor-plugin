# SpecStream for Cursor

SpecStream is the live web data engine for teams and agents. This plugin connects Cursor to the SpecStream MCP server: Search API, Extract API and Deep Search, with a source URL for each value.

## Setup

1. Sign up at https://specstream.ai (new accounts get $10 of credit, no card) and create an API key.
2. Install the plugin from the Cursor Marketplace, or run `/add-plugin specstream`.
3. Set `SPECSTREAM_API_KEY` under Plugins, Configure.

## Contents

- `mcp.json`: the server at `https://api.specstream.ai/mcp`, key sent as a Bearer token.
- `rules/specstream.mdc` and `skills/specstream-web-data`: when to search, read pages or run Deep Search.

Docs: https://specstream.ai/docs/mcp/cursor. License: MIT.
