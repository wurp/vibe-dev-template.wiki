# Costs and limits

## Money

- **Claude:** you need Pro or Max. Building an app uses your plan's normal usage; there's no separate charge for the cloud session.
  - For a sense of scale, one measured run on Claude Sonnet 5.5 (a plant-watering app: a first version plus four changes) used tokens worth about **$0.80** at API list prices. The first version was most of it, at about $0.53; each change after that was $0.05–0.12. That's one run, not an average.
  - Opus 5.5 costs about twice as much per token as Sonnet 5.5.
- **GitHub:** free. Builds run on GitHub Actions, which is free and unlimited for public repositories. Private repositories get 2,000 free minutes a month; each build takes 1–5 minutes.

## Time

- **First version:** a few minutes, after Claude's questions.
- **Each change:** usually 2–5 minutes, including the GitHub build.
- **Installing:** under a minute, plus Play Protect's scan.

## What it's good for

- Small personal apps that keep their data on the phone: trackers, timers, lists, simple games, reminders.
- Sharing with friends by sending the same link.

## What it isn't

- **Not a Play Store pipeline.** Publishing on Google Play needs your own developer account ($25, ID check, and a 12-tester closed test for new personal accounts). Claude can help with the listing (ask it to share the app), but it's a bigger job.
- **No servers or accounts by default.** Apps that sync between phones need an online service, which Claude will explain before building.
- **Some permissions are blocked when sideloaded.** Google Play Protect may block apps that read SMS or use accessibility services when they're installed from a link.
- **Library versions are held back.** Claude's cloud sessions have an older build tool (Gradle 8.14.3), so the template pins Android libraries from mid-2026. They work fine, but they aren't the newest.
