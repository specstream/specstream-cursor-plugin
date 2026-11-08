---
name: specstream-web-data
description: Live web search, page extraction and structured data from SpecStream. Use when a task needs current information, a URL read, or every match for a description (companies, grants, tenders, papers, packages, people and more) with sources.
---

# SpecStream web data

SpecStream is the live web data engine for teams and agents.

## Which tool

- One question with a current answer: `search_web` with `{"q": "<the question in everyday words>"}`. Quoted phrases are searched as phrases.
- Pages to read, from a search or given by the user: `read_pages` with `{"urls": ["<url>", ...]}`, up to 20 at a time.
- A list of everything that matches a description, or facts for a list the user has: Deep Search. Run `compile` with the request, then `quote_capacity_work`, and show the user the quote. After they approve the maximum, run `authorize_capacity_work`, follow `get_find`, and read results with `list_find_rows`.

## Rules

- Every value comes with a source URL and read time. Quote them in the answer.
- Never ask the user for a key in chat. The plugin reads `SPECSTREAM_API_KEY`.
- Deep Search spends money. A balance is never permission: wait for the user's approval of the quoted maximum.

Prices: Search API $5 per 1,000 searches, Extract API $0.80 per 1,000 pages. Docs: https://specstream.ai/docs/mcp/cursor
