# Bonus Task — Uptime Monitor for demo.realworld.show

## What It Does

This n8n workflow monitors `https://demo.realworld.show` every 5 minutes. If the site goes down, it immediately sends a 🚨 alert to a Discord channel with the failure reason and timestamp. If the site is up, it does nothing (no point spamming the channel every 5 minutes saying "still up").

## How It Works

1. **Schedule Trigger** — fires every 5 minutes
2. **HTTP Request** — sends a GET request to the demo site (10-second timeout, Continue On Fail enabled)
3. **Health Check (Code node)** — analyzes the HTTP response:
   - If the request got a response from the server (any response, even an error page) → site is **UP**
   - If the request hit a network error (`ECONNREFUSED`, `ETIMEDOUT`, `ENOTFOUND`, etc.) → site is **DOWN**
4. **IF Node** — routes based on the health check result
5. **Discord Alert** — only fires on the "down" path

## Why Only Network Errors = "Down"

The demo site returns HTML (it's an Angular SPA). A normal uptime monitor would check for HTTP 200, but since this particular site has a broken API proxy (documented in Task 1), we focus on reachability. If the server process is running and responding to TCP connections, the site is "up" from an infrastructure standpoint. If the connection is refused or times out, the server is genuinely down.

## Error Handling

- **Continue On Fail** — enabled on the HTTP Request node so a dead site doesn't crash the workflow
- **Error Trigger** — catches any unexpected workflow errors (code bugs, n8n issues) and sends a ⚠️ alert to Discord
- The monitor itself is resilient: even if one check fails weirdly, the next check runs 5 minutes later regardless

## Testing

To verify the alert works, change the URL in the "Ping Website" node to a non-existent domain (e.g., `https://thisdomaindoesnotexist12345.com`), execute the workflow, and confirm the Discord alert fires. Then change the URL back.
