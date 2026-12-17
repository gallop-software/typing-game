# Deploy

How to put your game online. It is the reference, for you and for your AI assistant. In Gallop, connect your host in the Publish view and ask the AI to follow this page.

## Put your own address in

The demo's address is written into the page for search engines. Replace `https://typing-game.gallop.software` with your own address in `index.html`, `public/robots.txt` and `public/sitemap.xml`, or Google will credit your game to the demo.

## Deploy to Cloudflare Workers

Typing Game builds to plain static files, which Cloudflare Workers serves directly through its [static assets](https://developers.cloudflare.com/workers/static-assets/) support — no adapter, no server runtime, no environment variables to manage. See it live: **[typing-game-cloudflare.gallop.software](https://typing-game-cloudflare.gallop.software)** — the same template, deployed exactly the way this section describes.

**Step 1 — Connect Cloudflare in the Publish view** (`Cmd+6`). Once saved, the editor puts your Cloudflare credentials (`CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`) into the terminal environment and makes them available to the AI chat. Wrangler reads those variables automatically, which means **nobody has to run `npx wrangler login`, and no token is ever pasted into a file.**

**Step 2 — Paste this prompt into the AI chat:**

```
Deploy this game to Cloudflare Workers. My Cloudflare account is already
connected, so CLOUDFLARE_API_TOKEN and CLOUDFLARE_ACCOUNT_ID are in the
terminal environment — do not run `wrangler login`.

Please:
1. Ask me what to name the Worker, then set that name in wrangler.jsonc
2. Run `npm run cf:deploy` to build and create the Worker
3. Tell me the live URL when it's done
```

First deploy takes a couple of minutes; everything after that is seconds.

**Step 3 — Follow-up prompts** for anything after the first deploy:

```
Deploy my latest changes to Cloudflare
```

```
Rename my Cloudflare Worker to my-typing-game and redeploy
```

```
Run the Cloudflare preview locally so I can test the production build
```

**If a prompt fails,** paste the error back into the chat. The most common cause is a Cloudflare account that isn't connected yet, so wrangler has no credentials — the AI can diagnose that from the error text.

Congratulations! Your game is now live to the world. Share your new URL and start growing your audience. Ready for a custom domain? Add it under the Worker's **Settings → Domains & Routes**, or see [Cloudflare's custom domain guide](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/).

### Reference: How the Cloudflare Deployment Works

Everything below is **reference material for your AI assistant** — what files Cloudflare needs, which ones get created, and what has to change when you rename things. You don't need to read or run any of it yourself; the prompts above cover the whole process. It's here so the AI has accurate ground truth, and so you have something to point at if a deploy goes wrong.

#### The Files Involved

Typing Game ships Cloudflare-ready. **If you forked or generated this repo, every config file already exists — you do not create any of them.**

| File             | What it does for Cloudflare                                                                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `wrangler.jsonc` | The Worker manifest. Names the Worker and points at `dist/`, the folder `npm run build` produces. Wrangler reads it on every command. |
| `package.json`   | Holds the `cf:*` scripts plus `wrangler` as a devDependency.                                                                          |

Generated paths — `dist/` (the build output) and `.wrangler/` (wrangler's local state) — are already gitignored. `dist/` does not exist until you build, which is why `cf:deploy` and `cf:preview` always build first.

#### The Deployment Sequence

This is what the AI runs on your behalf:

```bash
npm run cf:deploy    # build + deploy — creates the Worker on first run
```

No `wrangler login` step is needed: connecting Cloudflare in the editor already put `CLOUDFLARE_API_TOKEN` in the environment, and wrangler picks it up automatically. If your account can't be inferred from the token, `CLOUDFLARE_ACCOUNT_ID` covers it — the editor sets that too. Wrangler ships as a dev dependency, so `npx` runs the local copy and there is nothing to install globally.

Because this is a purely static build, there are no secrets to push and no runtime environment to configure. Deploying is the whole story.

#### Renaming the Worker

`wrangler.jsonc` ships with the Worker named `typing-game`. Change the `name` field to rename it — that value must equal the Worker's actual name in your Cloudflare dashboard, or a later deploy will create a second Worker instead of updating the first.

#### Client-Side Routing

`wrangler.jsonc` sets `"not_found_handling": "single-page-application"`, so any URL that doesn't match a built file serves `index.html`. That's what keeps deep links working if you add client-side routes later. Leave it in place unless you intentionally want 404s.

#### Git-Connected Builds

If you connect the repo in the Cloudflare dashboard instead of deploying from your machine:

- **Build command:** `npm run build`
- **Deploy command:** `npx wrangler deploy`

Custom domains live under the Worker's **Settings → Domains & Routes**.

#### Quick Reference

| Command              | What it does                                                                   |
| -------------------- | ------------------------------------------------------------------------------ |
| `npm run cf:build`   | Type-check and bundle to `dist/`                                               |
| `npm run cf:preview` | Build and run the real Workers runtime locally                                 |
| `npm run cf:deploy`  | Build and deploy to Cloudflare                                                 |
| `npm run cf:upload`  | Build and upload a new Worker version without making it live (staged rollouts) |
