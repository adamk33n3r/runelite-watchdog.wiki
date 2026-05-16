# Game Message Action

The Game Message action writes a colored message to your in-game chat box. It appears as a CONSOLE-type message attributed to "Watchdog" and is visible in the chat until it scrolls away.

> 📷 **Screenshot needed:** _The Game Message action panel showing the message field with a sample message using a $1 capture group placeholder_

---

## Fields

### Message
The text to send to the chat box. Supports [capture group](Capture-Groups) substitution with `$1`, `$2`, etc.

Example: `Your $1 is ready!` — if the triggering alert captured a crop name, `$1` is replaced with it.

---

## Notes

- The message appears only in your own client; other players cannot see it.
- The message is displayed in the game's highlight color (yellow-gold). You cannot change this color from the action panel.
- This is different from the [Overhead Text](Overhead-Notification) action, which displays text above your character, and from the [Notification Event](Notification-Event-Notification) action, which sends a message through RuneLite's notification system.
