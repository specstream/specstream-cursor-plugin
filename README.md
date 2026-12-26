# SpecStream for Cursor

SpecStream is the live web data engine for teams and agents. This plugin connects Cursor to the SpecStream MCP server: Search API, Extract API and Deep Search, with a source URL for each value.

## Setup

1. Sign up at https://specstream.ai (new accounts get $2 of credit, no card) and create an API key.
2. Install the plugin from the Cursor Marketplace, or run `/add-plugin specstream`.
3. Set `SPECSTREAM_API_KEY` under Plugins, Configure.

## Contents

- `mcp.json`: the server at `https://api.specstream.ai/mcp`, key sent as a Bearer token.
- `rules/specstream.mdc` and `skills/specstream-web-data`: when to search, read pages or run Deep Search.

Docs: https://specstream.ai/docs/mcp/cursor. License: MIT.

## Related data and plans

* Side by side: [SerpApi alternative](https://specstream.ai/alternatives/serpapi), [Exa alternative](https://specstream.ai/alternatives/exa), [Tavily alternative](https://specstream.ai/alternatives/tavily), [Firecrawl alternative](https://specstream.ai/alternatives/firecrawl)
* Open samples with DOIs: [SpecStream tools](https://zenodo.org/records/23904369) and [Open Web Authority 100K](https://zenodo.org/records/24798026)
* API reference, quickstarts and the MCP server: [specstream.ai/docs](https://specstream.ai/docs)
* Every request ready to run in Postman: [SpecStream API collection](https://www.postman.com/specstream-9463290/specstream/collection/b1o0cmn/specstream-api)
* Ready datasets searched in plain words: [dataset finder](https://specstream.ai/tools/dataset-finder)
* Current offers: [specstream.ai/deals](https://specstream.ai/deals)
* Monthly plans: Starter $49, Growth $199 and Scale $499, each fee paid back as API credit; Enterprise from $2,500 a month. Every new account starts with $2 of credit, no card: [specstream.ai/pricing](https://specstream.ai/pricing)

## Live Web Data Store and Market Reports

SpecStream publishes 58.9M+ ready CSV datasets ($29, $49, $99, and $249 USD, free 5 row sample CSV on every page, no account required):

* [SpecStream Data Store](https://specstream.ai/data)
* [Verified Market Reports](https://specstream.ai/reports)
* [Companies Using Vercel](https://specstream.ai/data/companies-using/vercel)
* [Companies Using Lovable](https://specstream.ai/data/companies-using/lovable)
* [Companies Using OpenAI as a Subprocessor](https://specstream.ai/data/subprocessors/vendor/openai)
* [US Gyms and Fitness Centers](https://specstream.ai/data/businesses/gyms/united-states)
