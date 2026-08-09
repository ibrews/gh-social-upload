# gh-social-upload

Upload an arbitrary PNG/JPG as a GitHub repository's **Social preview** image — the OpenGraph card shown when the repo URL is shared on Twitter, Slack, Discord, LinkedIn, etc.

GitHub [has no public API for this](https://github.com/orgs/community/discussions/172072). The web UI in `Settings → Social preview` is the only way. This tool drives that UI for you with Playwright using a saved browser session, so you can wire it into your repo-publishing automation.

## Why this exists

If you ship a lot of public repos and design your own social cards (instead of letting GitHub auto-generate one from the README), the manual drag-drop step at `github.com/OWNER/REPO/settings → Social preview` adds up. This tool gives you a one-liner:

```sh
gh social-upload --image social.png
```

It auto-detects the repo from your current working directory's `gh repo view`, so inside any repo working tree, no `--repo` flag is needed.

## Install

### As a `gh` CLI extension (recommended)

```sh
gh extension install ibrews/gh-social-upload
cd ~/.local/share/gh/extensions/gh-social-upload
npm install
npx playwright install chromium
```

Now invoke as `gh social-upload …` from anywhere.

### As an npm package

```sh
npm install -g gh-social-upload
npx playwright install chromium
```

Invoke as `gh-social-upload …`.

## First-run auth

GitHub's social-preview UI requires a logged-in browser session. Run once:

```sh
gh social-upload init-auth
```

A Chromium window opens; log in to GitHub (2FA included). The session is saved to `$XDG_STATE_HOME/gh-social-upload/auth/github.json` (defaults to `~/.local/state/gh-social-upload/auth/github.json`) and reused on subsequent runs until GitHub expires it (typically several weeks).

## Things to Try

1. **Install + authenticate** (one-time, ~30 sec):
   ```sh
   gh extension install ibrews/gh-social-upload
   cd ~/.local/share/gh/extensions/gh-social-upload && npm install && npx playwright install chromium
   gh social-upload init-auth
   ```

2. **Upload a card to the repo of the directory you're in** (the common case):
   ```sh
   cd ~/Developer/my-repo
   gh social-upload --image social.png
   ```
   `--repo` is inferred from `gh repo view`. Takes ~5 seconds.

3. **Upload to an explicit repo** (when scripting across many repos):
   ```sh
   gh social-upload --repo ibrews/my-repo --image ~/cards/my-repo.png
   ```

4. **Re-auth when the session expires** (you'll see a "redirected to /login" error):
   ```sh
   gh social-upload init-auth
   ```

5. **Debug with a visible browser** to watch the upload happen:
   ```sh
   gh social-upload --image social.png --headless false
   ```

## How it works

GitHub's repo Settings page renders a `Social preview` section with a hidden `input#repo-image-file-input` file input. This tool:

1. Loads your saved Playwright `storageState` (cookies + localStorage).
2. Navigates to `/OWNER/REPO/settings`.
3. Locates the `Social preview` section, expands the edit menu if there's an existing image.
4. Calls `setInputFiles()` on the file input.
5. Watches both the `/upload/policies/repository-images` network response and the `input.js-repository-image-id` value to confirm the upload landed.
6. Prints the new image id.

No GitHub PAT is needed — auth is via the same browser session you already trust to manage your repos.

## Constraints

- **Image must be PNG, JPG, or GIF, under 1 MB.** GitHub will reject larger files.
- **Recommended size: 1280×640** for sharp display across platforms. 1200×630 also works (Twitter card standard).
- **You must have admin rights on the target repo.**
- **Session expires periodically.** Re-run `init-auth` when you see a login redirect.

## Credits

The Playwright upload flow — selectors, network-signal detection, add-vs-replace mode handling — was adapted from [AnswerDotAI/gh-social-preview](https://github.com/AnswerDotAI/gh-social-preview) (ISC, Jeremy Howard). That tool generates a README screenshot and uploads it; this tool drops the screenshot step and accepts an arbitrary `--image` path so you can ship your own designed card.

## License

[MIT](LICENSE). See `LICENSE` for the AnswerDotAI attribution notice.

## Support

If you like seeing this kind of thing get built and shared, [donations are always welcome](https://www.alexcoulombepresents.com/support) — they buy hardware, render time, and the freedom to keep giving most of this away.
