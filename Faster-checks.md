# Faster checks

By default, Claude can't build your app inside its cloud session, because the Android tools come from `dl.google.com`, which cloud sessions block. GitHub builds it instead, which takes 1–3 minutes per change. That works fine.

If you allow that one site, Claude can check each change before sending it, and catches mistakes sooner:

1. At [claude.ai/code](https://claude.ai/code), open the environment selector under the message box and edit your environment.
2. Set **Network access** to **Custom**, keep "include defaults" checked, and add `dl.google.com`.
