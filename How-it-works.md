# How it works

For developers who want to know what's in the template, or adapt it.

## The loop

1. **The author talks to Claude** in a Claude Code cloud session on their repository. `CLAUDE.md` tells Claude to talk to a non-programmer: plain language, no git jargon, never ask them to merge or run commands.
2. **Claude commits and pushes** to its session branch (`claude/...`).
3. **GitHub Actions** (`.github/workflows/build.yml`):
   - builds a debug APK on every push to any branch, with `versionCode` set to the run number;
   - republishes it as the rolling `test-build` prerelease, at the fixed link `releases/download/test-build/app.apk`.
4. **Claude watches the build** with `gh run watch`. On failure it reads the log (the `fix-build` skill) and fixes it. On success it hands over the link.
5. **New sessions catch up** by fetching the `test-build` tag and merging it, so work from earlier sessions carries over even though each session starts on a new branch.

## Pieces

- **`.github/workflows/start-link.yml`:** runs once in a new repository and replaces the README placeholder with start steps that name the repository, plus a pre-filled `claude.ai/code?repositories=…&prompt=…` link that works on computers. The first message names the repository, so `CLAUDE.md` can tell Claude to stop if it's in a different one. It does nothing in the template itself.

- **`app.properties`:** the app's `applicationId` and display name, read as UTF-8. The code namespace (`com.vibedev.app`) never changes, so source files never move.
- **`keystore/debug.keystore`:** committed on purpose, so every build has the same signer and updates install over the old version. The `start-app` skill replaces it with a key unique to the app, once, before the first build. It's only as private as the repository, which is one reason Private is the recommended default.
- **`CrashCatcher.kt`:** debug builds save uncaught exceptions and show them on the next launch with a "Copy for Claude" button.
- **`.claude/hooks/session-start.sh`:** in cloud sessions, installs the Android SDK if `dl.google.com` is reachable, so Claude can compile before pushing. Builds there use the preinstalled `gradle`, because `./gradlew` can't download Gradle through the session proxy. Without `dl.google.com` it does nothing, and Actions builds everything.
- **Skills** (`.claude/skills/`):
  - `start-app`: interviews the author, sets the identity, makes the key, replaces the README, ships a first version.
  - `fix-build`: reads the failed run and fixes common causes, stopping after three failed attempts.
  - `share-app`: send the link to friends, or prepare a Google Play listing.

## Versions

Claude Code cloud sessions ship Gradle 8.14.3, and the Gradle wrapper can't download a newer one there. So the template pins AGP 8.13 and AndroidX versions that still support it (core 1.18, Compose BOM 2026.06.01, lifecycle 2.10). Newer AndroidX releases need AGP 9 and Gradle 9. If you drop in-session builds, you can upgrade freely, since GitHub Actions has no such limit.

## Known limits

- GitHub's GraphQL API isn't available from cloud sessions, so `gh repo view` and similar commands fail there. The template's instructions use REST calls (`gh api repos/{owner}/{repo} ...`) instead.
- The Claude Android app ignores `claude.ai/code?repositories=…&prompt=…` and opens the last-used repository, so the start steps tell authors to choose the repository by hand.

- The Claude app's built-in browser can stall APK downloads, so the instructions say to use Chrome.
- Play Protect scans every new build, because each one is a file it hasn't seen.
- Template improvements don't reach repositories already made from it.
