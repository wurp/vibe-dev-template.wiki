# Troubleshooting

## Setting up

- **The "Start building with Claude" link never appeared.** Open your repository's **Actions** tab and look at "Add start link." If it failed or didn't run, start without the link (see [Setup in detail](Setup-in-detail#2-start-building)).
- **The link opened the Claude app on a different repository.** The Claude app keeps the repository you used last. Tap the name above the message box and pick the right one. If you already asked for something in the wrong repository, Claude should notice and ask; tell it you meant the other app.
- **My repository isn't in the list in the Claude app.** Claude doesn't have access to it yet. Add it to the Claude GitHub App: [github.com/settings/installations](https://github.com/settings/installations) → **Configure** next to Claude → add the repository.
- **Claude asks me to approve GitHub permissions.** That's expected the first time. Approve them.

## Installing

- **The download sits at 100% and never finishes.** You opened the link inside the Claude app. Long-press the link, copy it, and paste it into Chrome.
- **The link shows "Not Found" (404).**
  - The first build may not be finished. Wait a few minutes, or ask Claude "is the new version ready?"
  - If the repository is private, the link only works when Chrome is signed in to GitHub. Sign in at github.com in Chrome and try again.
- **Play Protect says "Unsafe app blocked" or asks for a scan.** It does this for apps it hasn't seen before, which is every app you build. Choose **More details → Install anyway**, or let it scan. It scans every new version.
- **"App not installed" when updating.** The new version was signed with a different key than the old one. Tell Claude. Don't uninstall unless Claude says to, because uninstalling deletes the app's data.
- **I installed the update but nothing changed.** You probably downloaded before the new build finished. Wait a minute and open the link again.

## Using the app

- **The app crashed.** Open it again. It shows "The app crashed last time" with a **Copy for Claude** button. Tap it and paste into your Claude chat.
- **Something doesn't work the way I wanted.** Tell Claude what you expected and what happened, in plain words. A screenshot helps.

## Claude and GitHub

- **Claude says it can't build the app in its session.** That's normal. GitHub builds it. See [Faster checks](Faster-checks).
- **My repository's `main` branch doesn't have my app.** Each Claude session saves its work on its own branch (`claude/...`). That's fine: the download link always has the latest version, and new sessions pick it up automatically.
- **Claude says I've hit a usage limit.** Cloud sessions share your Claude plan's limits. Wait for the reset time it shows, then say "please continue."

## Template updates

Repositories made from the template don't get later improvements to the template. To pick one up, ask Claude to compare your repository with the latest [vibe-dev-template](https://github.com/wurp/vibe-dev-template) and bring over changes to `CLAUDE.md`, `.claude/` and `.github/`. It should never touch `app.properties` or `keystore/`.
