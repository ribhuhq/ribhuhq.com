# ribhuhq.com

The public website of **Ribhu Labs** (*Ṛbhu*, the Rigvedic craftsmen, said REE-boo).

- **Stack:** plain HTML + one CSS file. No build, no JavaScript, no dependencies.
- **Hosting:** Cloudflare Pages, which auto-deploys from `main`. Pull requests get preview URLs.
- **Security:** strict CSP and security headers in [`_headers`](_headers).
- **Editing:** humans and AI agents both work through pull requests. Agents follow [AGENTS.md](AGENTS.md).

## Cloudflare Pages settings
| Setting | Value |
|---|---|
| Framework preset | None |
| Build command | *(empty)* |
| Build output directory | `/` |
| Production branch | `main` |
