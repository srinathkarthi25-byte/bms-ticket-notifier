# BookMyShow Telegram Ticket Notifier

Monitors BookMyShow movie booking status and sends Telegram alerts when a watched date opens, new showtimes appear, or a sold-out category becomes available.

This fork is configured for:
- Avengers: Doomsday — Coimbatore — 25 December 2026
- Dune: Part Three — Coimbatore — 25 December 2026
- Theatre filter: Broadway Cinemas

## Telegram setup

In your GitHub repository, open **Settings → Secrets and variables → Actions → Secrets** and add:

| Secret | Value |
|--------|-------|
| `TELEGRAM_BOT_TOKEN` | Your bot token from @BotFather |
| `TELEGRAM_CHAT_ID` | Your Telegram chat ID |

Never put your bot token directly in source code or share it publicly.

## Run the checker

1. Open the repository's **Actions** tab.
2. Select **BMS Ticket Checker**.
3. Click **Run workflow** and confirm.
4. Open the run to see whether both movie checks completed successfully.

The workflow is scheduled to check every 5 minutes. GitHub Actions scheduled runs can be delayed, so this is not an instant real-time guarantee.

## How it works

The workflow checks each movie separately, filters results for Broadway, and stores separate state files so the two movies do not overwrite each other's history. Telegram alerts are sent when a change is detected.

The first successful run establishes the baseline; alerts are sent for changes detected on later runs.
