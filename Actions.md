# Actions

Actions are what Watchdog does when an alert fires. Each alert can have multiple actions that run in order (or randomly, if [Random Notifications](Common-Settings#random-notifications) is enabled). Actions can be added, reordered, and individually enabled or disabled.

> 📷 **Screenshot needed:** _The action + dropdown showing all action types grouped into Text, Audio, Visual, and Advanced categories_

All actions share a common set of settings for focus/AFK behaviour and firing delays. See [Common Settings](Common-Settings) for details.

---

## Text

Send messages or annotations that display as text.

| Action | What it does |
|---|---|
| [Game Message](Game-Message-Notification) | Writes a colored message into your chat box |
| [Overhead Text](Overhead-Notification) | Displays text above your player character |
| [Tray Notification](Tray-Notification) | Sends an OS desktop notification to the system tray |
| [Plugin Message](Plugin-Message-Notification) | Sends a message event to another RuneLite plugin (advanced) |
| [Notification Event](Notification-Event-Notification) | Fires a RuneLite `NotificationFired` event, which other plugins can react to |

---

## Audio

Play sounds or synthesized speech.

| Action | What it does |
|---|---|
| [In-Game Sound Effect](In-Game-Sound-Effect-Notification) | Plays a built-in OSRS sound by its numeric ID |
| [Custom Sound](Custom-Sound-Notification) | Plays a local `.wav` or `.mp3` audio file |
| [Text to Speech](Text-To-Speech-Notification) | Synthesizes spoken audio via Eleven Labs or a legacy TTS service |

---

## Visual

Show overlays, markers, or flashes on the screen.

| Action | What it does |
|---|---|
| [Screen Flash](Screen-Flash-Notification) | Flashes the game screen a custom color |
| [Overlay](Overlay-Notification) | Displays a text banner on screen, optionally with a countdown or image |
| [Popup](Popup-Notification) | Shows a popup notification styled like a collection log entry |
| [Screen Marker](Screen-Marker-Notification) | Draws a rectangle marker on a 2D screen region |
| [Object Marker](Object-Marker-Notification) | Highlights a world object or tile in the 3D game view |
| [Dismiss Overlay](Dismiss-Notifications) | Dismisses a sticky Overlay, Screen Marker, or Object Marker by ID |

---

## Advanced

Automate plugin behaviour, track counts, or integrate with other tools.

| Action | What it does |
|---|---|
| [Counter](Counter-Notification) | Increments a persistent counter stored in the alert |
| [Alert Toggle](Alert-Toggle-Notification) | Enables, disables, or toggles another alert |
| [Plugin Toggle](Plugin-Toggle-Notification) | Enables, disables, or toggles a RuneLite plugin |
| [Request Focus](Request-Focus-Notification) | Brings the RuneLite window to the foreground |
| [Dink](Dink-Notification) | Sends a Discord webhook notification via the Dink plugin |
| [Shortest Path](Shortest-Path-Notification) | Sets or clears a route in the Shortest Path plugin |
| [Plugin Message](Plugin-Message-Notification) | Sends a typed message to another plugin's event listener |
