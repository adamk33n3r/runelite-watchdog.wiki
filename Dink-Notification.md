# Dink Action

The Dink action sends a custom notification to Discord via the [Dink plugin](https://github.com/pajlads/DinkPlugin). It requires Dink to be installed in RuneLite and configured with at least one Discord webhook URL.

> 📷 **Screenshot needed:** _The Dink action panel showing the message field, Include Screenshot checkbox, and the optional webhook URLs field_

---

## Prerequisites

1. Install the **Dink** plugin from the RuneLite Plugin Hub.
2. Configure Dink with your Discord webhook URL in its plugin settings.

---

## Fields

### Message
The notification text to send to Discord. Supports [capture group](Capture-Groups) substitution with `$1`, `$2`, etc.

### Include Screenshot
When checked, Dink attaches a screenshot of the game window to the Discord message.

### Webhook URLs *(optional)*
A semicolon-separated list of webhook URLs. If provided, these override Dink's globally configured webhook URLs for this specific notification. Leave blank to use Dink's default webhooks.

---

## Notes

- The alert's name is used as the notification title in Discord.
- If Dink is not installed or has no configured webhooks, this action silently fails.
- Dink handles rate limiting and delivery; Watchdog simply forwards the message to it.
- For standard tray-style notifications without Discord integration, use [Tray Notification](Tray-Notification) or [Notification Event](Notification-Event-Notification) instead.
