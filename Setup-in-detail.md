# Setup in detail

## First time only

You need:

- An Android phone.
- A **Claude Pro or Max** plan. Claude Code in the cloud isn't on the Free plan.
- A free **GitHub** account: [github.com/signup](https://github.com/signup). It stores your app's code and builds it.

Then connect GitHub to Claude once: go to [claude.ai/code](https://claude.ai/code), sign in, and connect GitHub when asked.

GitHub may also ask you to install **Claude** on your GitHub account. That's a GitHub web page, not a phone app: GitHub calls these integrations "GitHub Apps". It controls which repositories Claude can work on. Choose **Only select repositories** (you'll add each app's repository in step 2 below), or **All repositories** (then you can skip step 2 from now on, but Claude can reach everything you have).

## Each new app

### 1. Create the app's repository

Tap **[Create your app's repository](https://github.com/new?template_owner=wurp&template_name=vibe-dev-template&owner=@me&visibility=private)**. It opens GitHub's "new repository" form with the template already chosen.

- **Name:** something short, like `plant-diary`.
- **Description (optional):** what the app should do, for example "Reminds me when each of my houseplants needs water." Claude starts from it.
- **Private or public:** it's set to **Private**, so only you can see the code, and the download link works in Chrome while you're signed in to GitHub. Choose **Public** if you want to send the link to friends; anyone can then see the code. You can switch later under **Settings → General → Change visibility**. Either way, never give Claude passwords or keys for the app.

Tap **Create repository**.

### 2. Give Claude access to it

Tap **[Give Claude access](https://github.com/apps/claude/installations/new)**. It opens a GitHub web page; there's nothing to install on your phone. Choose your account, and under **Repository access** add the new repository. Save.

Skip this if you gave Claude access to all your repositories. If you skip it by mistake, the repository won't appear in the Claude app's list, or Claude will ask for access when it starts.

### 3. Start building in the Claude app

1. Tap **[Open Claude Code](https://claude.ai/code?prompt=Start%20my%20new%20app%20from%20this%20repository%27s%20description.)**, or open **Code** → **New session** in the Claude app.
2. **Tap the repository name above the message box and choose your new repository.** Claude opens on whichever repository you used last, so always check this.
3. Send this (the copy button copies it), or describe the app in a sentence or two. You don't need technical words.

   ```
   Start my new app from this repository's description.
   ```

Claude asks a couple of questions, such as what to call the app, then builds a first version. That takes a few minutes. Claude waits for GitHub to build the app, then gives you a download link.

If you're in the wrong repository by mistake, Claude notices that the repository already has an app and tells you to switch.

### 4. Install it

1. Long-press the link Claude gives you, choose **Copy link**, and paste it into **Chrome**. Opening it inside the Claude app can stall at 100%. For a private repository, Chrome must be signed in to GitHub.
2. If Chrome warns that the file could be harmful, tap **Download anyway**, then tap the finished download.
3. The first time only:
   - Android asks you to allow installs from Chrome. Allow it.
   - Google Play Protect asks you to confirm an app from an unknown developer. Confirm. It asks once per app.
4. Play Protect scans each new version before installing. Wait for it.

Bookmark the link in Chrome. It always gives you the newest version.

## After that

Tell Claude what to change, in plain words. When it says the new version is ready, open the same link and install over the old version. Your data stays.

To come back later, open your earlier session in the Claude app, or start a new session and choose the repository above the message box. Claude picks up the latest version of your app automatically.
