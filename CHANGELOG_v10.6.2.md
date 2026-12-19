# V10.6.2 — Browserbase CDP connection lifecycle fix

- Fixed premature termination of keep-alive Browserbase sessions.
- Removed browser.close() from per-request CDP operations. The remote session remains available between Vercel invocations.
- Local Playwright driver is stopped after each request; the remote session is released only by Stop Session or startup failure cleanup.
- Added one connection retry and clearer expired-session/CDP diagnostics.
- Preserved URL navigation, visible TikTok link collection, scroll-and-collect, and live-view iframe workflow.

Live Browserbase testing still requires the user's API key and project.
