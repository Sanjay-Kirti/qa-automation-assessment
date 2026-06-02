# Task 2 — n8n Workflow: HackerNews Top Stories Digest

## What This Workflow Does

Every hour, this workflow grabs the top trending stories from HackerNews, picks the top 5 by score, formats them into a digest, and posts it to a Discord channel. If the #1 story has a score above 500, it sends a "🔥 Hot Alert" instead of a regular digest.

## APIs Used

**HackerNews API** (https://github.com/HackerNews/API) — two endpoints:

1. `GET /v0/topstories.json` — returns an array of the top ~500 story IDs, ranked by trending score. This is the initial data fetch.
2. `GET /v0/item/{id}.json` — returns full details for a single story (title, score, author, URL, etc.). This is the enrichment step — we call it once for each of our top 5 stories.

**Why HackerNews?** It's completely free, requires no API key or authentication, has reliable uptime, and the two-step ID → details pattern gives us a natural first-call + enrichment structure.

**Discord Webhook** — used as the output/notification channel. Just a POST with a JSON body containing the message.

## How the Transformation Works

The raw HackerNews API gives us ~500 story IDs with no details. The workflow:

1. **Slices** the first 5 IDs from the array (Code node)
2. **Enriches** each ID by fetching its full details from the item endpoint (HTTP Request runs once per item — n8n handles the looping automatically)
3. **Sorts** the 5 stories by score, highest first (Code node)
4. **Formats** them into a numbered digest with title, score, and link

## Conditional Branching

The IF node checks the top story's score:
- **Score > 500** → routes to the "Hot Alert" path (🔥 emoji, urgent tone)
- **Score ≤ 500** → routes to the "Normal Digest" path (📰 emoji, casual tone)

Both paths send to the same Discord channel, just with different formatting so the team can glance at their phone and know if something's blowing up.

## Error Handling

Two layers — no silent crashes:

1. **Continue On Fail** — enabled on all HTTP Request nodes. If HackerNews or Discord is temporarily down, the node doesn't kill the workflow. It passes the error forward so downstream nodes can handle it gracefully.

2. **Error Trigger + Alert** — a separate Error Trigger node catches any unhandled exception (like a Code node crash or an unexpected API response shape). When triggered, it sends a ⚠️ alert to the same Discord channel with the error details, so we always know something broke.

## Credentials

- HackerNews API requires no authentication — no credentials needed
- Discord webhook URL is configured directly in the HTTP Request nodes within n8n (not hardcoded in source code). In a production setup, this would be stored as an n8n environment variable
