# Using a computer or an API key

The phone flow needs Claude Code cloud sessions, which come with Claude **Pro or Max**. You can use the same template from a computer instead, with either your subscription or an API key from the [Claude Console](https://platform.claude.com).

1. Create your repository from the template (steps 1–2 of [Setup in detail](Setup-in-detail)). It can be public or private.
2. Install [Claude Code](https://code.claude.com/docs/en/quickstart) and the GitHub CLI (`gh`), and sign in to both (`claude`, then `/login`; `gh auth login`).
3. Clone your repository, open a terminal in it, and run `claude`.
4. Describe your app. Claude follows the same instructions as in the cloud: it makes the change, pushes, waits for the GitHub Actions build, and gives you the download link.

If you have the Android SDK installed (for example from Android Studio), Claude can also build locally with `./gradlew assembleDebug`, and you can install with `adb install -r app/build/outputs/apk/debug/app-debug.apk`.

With an API key you pay per token. See [Costs and limits](Costs-and-limits) for a rough idea.
