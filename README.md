# Branch Web Ministry (site + Seeker Assistant)

- `index.html`: the full site, unchanged from the live version, plus an **Ask AI** page.
- `server.js`: serves the site and `/api/seeker`, which calls Gemini on the server (the key is never in the browser).
- `package.json`: dependencies and the start command.

## Put it on GitHub (phone or computer)
1. On github.com, create a **new repository** named `branch-web-ministry` (private is fine).
2. Choose **Add file > Upload files** and upload `index.html`, `server.js`, `package.json`, `.gitignore`, and `README.md`.
3. Commit.

## Open it in Google AI Studio
1. In AI Studio, go to **Build** and use **Add files (+) > Import from GitHub**. Choose the repository.
2. Ask Gemini in the chat: "Run this app as it is. It is a Node server that serves index.html and an /api/seeker route. Do not rewrite the site."
3. Your Gemini key is stored as a server-side secret (GEMINI_API_KEY). Optionally set GEMINI_MODEL in Secrets if the default model is unavailable.
4. Test the ten cases in the test-cases document.
