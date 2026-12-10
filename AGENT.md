# Stranger Index — update routine

The site https://strangerindex.pages.dev reads `sites.json` from this repo on every visit
(`raw.githubusercontent.com/strangerindex/strangerindex/main/sites.json`). Changing this file is how the list is updated: no redeploy needed.

## Each run

1. **Search X first.** Look for new "talk to a stranger"-style sites from the TwoStrangers wave (started Dec 4 2026 by @imadvay, twostrangers.pages.dev). Run several web searches aimed at x.com posts, e.g.:
   - `site:x.com "made a site" stranger`
   - `site:x.com "random stranger" site` / `"one random stranger"`
   - `site:x.com twostrangers` (quote posts and replies of the original are where remixes get announced)
   - `site:x.com "i made the" version stranger`
   - variations: drawing, voice, music, game, typing, hold, emoji, "two" + noun (twodrawers, twosomething)
   Then check sources outside X only to confirm (the site itself, news).
2. **Candidates** = a website (not an app store link, not a token page) where you are matched with a random stranger / anonymous person, launched or announced during this wave.
3. **Verify each candidate** with WebFetch on the site itself:
   - It loads and does what the post says.
   - No wallet connect, no token sale, no payment wall to start, no login with X/Google required to start, no adult/explicit content, no download prompt.
   - Note whether it says 18+.
   If any check fails, record it in `seen.json` as `rejected` with the reason and do not list it.
4. **Add** passing sites to `sites.json` using the schema below. Keep descriptions short (max ~60 chars), plain, factual, in English and Portuguese. Never copy the creator's text verbatim.
5. **Re-check existing entries**: if a listed site has been unreachable for 2 runs in a row, set `"status": "removed"` (keep the entry). If it is back, set `"status": "active"`.
6. Update `"updated"` (UTC ISO time), validate the JSON (`python3 -m json.tool sites.json`), commit with message `update: +N sites` (or `update: status check`) and push to `main`.
7. Log every URL you evaluated in `seen.json` so the next run skips it.

## Schema (`sites.json` → `sites[]`)

```json
{
  "id": "kebab-case-unique",
  "name": "Display Name",
  "url": "https://example.com",
  "type": ["text"],              // any of: text, draw, games, hold
  "by": "@xhandle",              // creator's X handle, or null if unknown
  "added": "YYYY-MM-DD",
  "original": false,             // true only for twostrangers.pages.dev
  "adult": false,                // true if the site says 18+
  "desc": { "en": "...", "pt": "..." },
  "source": "https://x.com/.../status/...",   // post where it was announced, or null
  "status": "active"             // or "removed"
}
```

## Never

- Never post, reply, like, follow or DM on X from this routine.
- Never list crypto tokens, token pages, or sites that ask for a wallet.
- Never remove an entry outright; use `"status": "removed"`.
- Never change `index.html` or anything outside `sites.json` / `seen.json` without the owner asking.
