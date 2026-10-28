# Setup in detail

You need an Android phone, a **Claude Pro or Max** plan, and a free **GitHub** account. Setup takes about 15 minutes, once.

## 1. Create a GitHub account

Sign up at [github.com/signup](https://github.com/signup). You don't need to learn GitHub. It stores your app's code and builds it.

## 2. Copy the template

Do this in a web browser. The Claude app can't do it.

1. Open [github.com/wurp/vibe-dev-template](https://github.com/wurp/vibe-dev-template).
2. Tap **Use this template → Create a new repository**.
3. Name it after your app, for example `plant-diary`.
4. Choose who can see it:
   - **Private (recommended):** only you can see the code and download the app. The download link works in Chrome while you're signed in to GitHub, which you probably already are if you created your account on the phone.
   - **Public:** anyone can see the code, and anyone you send the link to can install the app. Choose this if you want to share with friends. You can switch later under **Settings → General → Change visibility**.

   Either way, never give Claude passwords or keys for the app.
5. Tap **Create repository**.

## 3. Let Claude use the repository

Claude works on your code in the cloud, so it needs access to the repository.

- **If you've never used Claude Code on the web:** go to [claude.ai/code](https://claude.ai/code), sign in, and connect GitHub when it asks.
- **Give Claude access to the new repository:**
  - If the Claude GitHub App isn't installed yet: [github.com/apps/claude/installations/new](https://github.com/apps/claude/installations/new).
  - If it is: [github.com/settings/installations](https://github.com/settings/installations) → **Configure** next to Claude.
  - Choose **Only select repositories** and add the new one. (You can pick **All repositories**, but then Claude can reach everything you have.)
- GitHub may show one or two permission screens, during setup or the first time Claude pushes. Approve them.

## 4. Start your app

1. In the Claude app, open **Code** and tap **New session**.
2. Above the message box you'll see a repository name (whichever you used last). Tap it and pick your new repository.
3. Describe what you want in a sentence or two. You don't need technical words. For example: "I keep forgetting to water my plants. Make me something to help."

You can also open `https://claude.ai/code?repositories=YOUR-GITHUB-NAME/YOUR-REPO` to start a session on the right repository.

Claude asks a couple of questions, such as what to call the app, then builds a first version. That takes a few minutes. It saves the work to GitHub, waits for GitHub to build the app, and gives you a link.

## 5. Install it

1. Long-press the link Claude gives you, choose **Copy link**, and paste it into **Chrome**. Opening it inside the Claude app can stall at 100%. For a private repository, Chrome must be signed in to GitHub.
2. If Chrome warns that the file could be harmful, tap **Download anyway**.
3. Tap the finished download.
4. The first time only:
   - Android asks you to allow installs from Chrome. Allow it.
   - Google Play Protect asks you to confirm an app from an unknown developer. Confirm. It asks once per app.
5. Play Protect scans each new version before installing. Wait for it.

Bookmark the link in Chrome. It always gives you the newest version.

## After that

Tell Claude what to change, in plain words. When it says the new version is ready, open the same link and install over the old version. Your data stays.

You can start a new session any time. Claude picks up the latest version of your app automatically.

## Optional: faster checks

By default, Claude can't build the app inside its cloud session, because the Android tools come from `dl.google.com`, which cloud sessions block. GitHub builds it instead, which takes 1–3 minutes per change. If you allow that one site, Claude can check each change before sending it, and catches mistakes sooner:

1. At [claude.ai/code](https://claude.ai/code), open the environment selector under the message box and edit your environment.
2. Set **Network access** to **Custom**, keep "include defaults" checked, and add `dl.google.com`.

Everything works without this.
