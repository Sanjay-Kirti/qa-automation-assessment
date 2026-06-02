# QA & Debug Report — Conduit (RealWorld Demo)

**App URL:** https://demo.realworld.show  
**Tested by:** Sanjay Kirti  
**Date:** June 2, 2026  
**Browser:** Google Chrome (latest), Desktop  

---

## Overview

I went through the main flows of the Conduit app — browsing articles, signing up, logging in, interacting with posts — and documented the issues I ran into. The app loads and looks fine at first glance, but once you start actually using it, things break pretty quickly.

---

## Bug Report

| # | Title / Summary | Steps to Reproduce | Expected vs Actual | Severity | Suspected Cause |
|---|---|---|---|---|---|
| 1 | **API endpoints return the app's HTML page instead of JSON data** | 1. Open the browser and go to `https://demo.realworld.show`. 2. Open DevTools (F12) → Network tab. 3. Watch the XHR/Fetch requests going out. 4. Or just paste `https://demo.realworld.show/api/tags` directly in the browser. | **Expected:** You'd get back a JSON response like `{"tags": ["reactjs", "angularjs", ...]}`. **Actual:** You get back the full HTML page (the same one you see when you visit the homepage). It's the Angular app's `index.html` being served for API routes. | Critical | The web server is set up to send `index.html` for every route — including `/api/*` paths. There's no reverse proxy rule forwarding API calls to the actual backend. |
| 2 | **Signing up does nothing — no error, no success, nothing** | 1. Go to `/register`. 2. Type in a username, email, and password. 3. Click "Sign up". 4. Wait and watch what happens. | **Expected:** Either you get registered and redirected to the home page as a logged-in user, or you see a clear error like "that email is already taken." **Actual:** Nothing happens. The button doesn't change, there's no spinner, no redirect, no error message. If you check the console, you'll see a parsing error because the app got HTML back instead of JSON (ties into Bug #1). | Critical | Two things going wrong at once: the API proxy is broken (Bug #1), so the POST request fails, and the app doesn't have proper error handling to show the user what went wrong. |
| 3 | **You can submit the login form with completely empty fields** | 1. Go to `/login`. 2. Don't type anything — leave both email and password blank. 3. Click "Sign in". | **Expected:** The form should stop you — show something like "Email is required" and not send a request at all. **Actual:** It sends the request anyway with empty strings. No validation messages, no red borders, nothing telling you the fields are required. It just fires off a bad request. | High | The form doesn't use any validation — no HTML `required` attributes, no Angular validators. The submit function just grabs whatever's in the fields and sends it. |
| 4 | **"Your Feed" tab is completely blank with no explanation** | 1. Log in with a fresh account that doesn't follow anyone. 2. Go to the home page. 3. Click the "Your Feed" tab. | **Expected:** Some kind of message like "You're not following anyone yet — explore some profiles to get started!" or at least "No articles to show." **Actual:** Just a blank white area. No text, no suggestion, nothing. You'd think the page is broken or still loading. | Medium | When the API returns zero articles, the code just renders an empty list. There's no check like "if there are no articles, show a helpful message." |
| 5 | **Browser tab always says "Conduit" no matter what page you're on** | 1. Go to the home page — check the browser tab. 2. Go to `/login` — check again. 3. Open an article — still the same. 4. Go to someone's profile — same. | **Expected:** The title should change based on where you are — like "Sign In — Conduit" or "How to Build Something — Conduit." This helps with bookmarks, history, SEO, and screen readers. **Actual:** It always just says "Conduit." Every page, same title. | Medium | The app never updates the page title. Angular has a built-in `Title` service for this, but it's not being used anywhere. The title is hardcoded in `index.html` and never touched again. |

---

## Root-Cause Analysis — Bug #1 (API returning HTML)

This one is the big one because it breaks almost everything else in the app.

Here's what's going on: the Conduit app is built with Angular and uses server-side rendering (SSR). The frontend and backend are supposed to be two separate things — the Angular app handles the UI, and a separate API server handles the data (users, articles, tags, etc.). They talk to each other through API calls to `/api/...` endpoints.

The way this is supposed to work is that the web server (usually something like Nginx) has rules that say: "if the request starts with `/api/`, send it to the backend server. For everything else, serve the Angular app." That way, when the browser asks for `/api/tags`, it gets JSON data back, and when someone visits `/login`, they get the HTML page.

What's happening right now is that the server doesn't have that rule. It's treating `/api/` the same as any other route — just serving the Angular `index.html` for everything. So when the Angular app tries to call the API from the browser, it gets HTML back instead of JSON, and the JSON parser chokes on it with something like `SyntaxError: Unexpected token '<'`.

The reason the homepage *seems* to work is because of SSR. When you first load the page, the server renders it and bakes the initial data right into the HTML. So you see articles and tags on the first load. But the moment you try to do anything that requires a fresh API call — logging in, signing up, favoriting, posting — it breaks because those calls go to the broken `/api/` route.

The fix is straightforward: add a proxy rule on the server. In Nginx, for example, you'd add something like `location /api/ { proxy_pass http://localhost:3000; }` before the catch-all rule. That way API requests get forwarded to the backend, and everything else still serves the Angular app. If they're using the Angular dev server, they need a `proxy.conf.json` file that maps `/api` to the backend address.
