# People Track OAuth redirect (Jekyll + GitHub Pages)

This Jekyll site is the **Authorized redirect URL** for the People Track app when using LinkedIn (HTTPS only).

## Deploy with GitHub CLI (automated)

From the **project root** (People-Track-I), run:

```bash
chmod +x scripts/deploy-oauth-pages.sh
./scripts/deploy-oauth-pages.sh [OWNER]
```

- **OWNER** (optional): GitHub username or org. Default: current user from `gh auth`.
- Prereqs: [Install GitHub CLI](https://cli.github.com) and run `gh auth login`.

The script will:

1. Create a new public repo `people-track-oauth` (or use existing).
2. Push this Jekyll site to it.
3. Enable GitHub Pages (Jekyll / legacy build from the root).

Then add the printed URL in **LinkedIn Developer Portal → Your app → Auth → Authorized redirect URLs**.

## Redirect URL

After deploy, the callback URL is:

`https://OWNER.github.io/people-track-oauth/linkedin-callback.html`

Put that exact URL in LinkedIn and (if OWNER is not sapanamicro) in the People Track app Config → Redirect URI.
