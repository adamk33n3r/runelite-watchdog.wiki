# Common Settings

Every alert and every action shares a set of common settings. This page documents them so individual alert and action pages can stay focused on what makes each one unique.

---

## Alert Settings

These appear at the top of every alert panel.

> 📷 **Screenshot needed:** _Top of an alert panel showing the name field, enabled toggle, debounce time, alert mode dropdown, and random notifications toggle_

### Name
A label for the alert shown in the alert list. Use something descriptive so you can identify it at a glance.

### Enabled
Toggle the alert on or off without deleting it. Disabled alerts never fire. If an [Alert Group](Alert-Group) containing this alert is disabled, the group's toggle takes precedence regardless of this setting.

### Debounce Time
The minimum number of milliseconds that must pass between consecutive firings of this alert. Use this to prevent a rapidly-repeating event from flooding you with notifications.

- `0` (default) — no limit, fires every time the condition is met
- `5000` — fires at most once every 5 seconds

### Debounce Reset Time
Only applies when Debounce Time is greater than 0.

- **Checked** — the debounce timer resets after every trigger attempt, even blocked ones. The alert fires once you stop triggering it for the full debounce duration.
- **Unchecked** (default) — the debounce timer resets only after a successful fire. The alert fires once and then is locked out for the debounce duration regardless of further triggers.

### Alert Mode
Controls how multiple actions are handled each time the alert fires.

- **Multi** (default) — all enabled actions run every time the alert fires.
- **Single** — only the first enabled action in the list runs. Useful for action lists where you want only one response at a time.

### Random Notifications
When enabled, exactly one action is chosen at random from the enabled actions list each time the alert fires, instead of running all of them. Useful for creating variety (e.g. different sound effects picked randomly).

---

## Action Settings

These appear on every action within an alert.

> 📷 **Screenshot needed:** _Bottom of an action panel showing the enabled toggle, Fire When Focused checkbox, Fire When AFK checkbox, AFK threshold field, and Delay field_

### Enabled
Toggle this specific action on or off. Disabled actions are skipped when the alert fires. Useful for temporarily silencing one action without removing it.

### Fire When Focused
- **Checked** (default) — the action fires regardless of whether the RuneLite window has focus.
- **Unchecked** — the action only fires when RuneLite does **not** have focus (i.e. you are looking at something else). Useful for audio or tray alerts you only want to see when tabbed out.

### Fire When AFK
- **Checked** — the action only fires after you have been idle for at least the configured number of seconds.
- **Unchecked** (default) — the action fires regardless of your AFK status.

### Fire When AFK For (seconds)
The idle threshold in seconds used by **Fire When AFK**. Only relevant when Fire When AFK is checked.

### Delay (ms)
Wait this many milliseconds after the alert triggers before firing this specific action. Set different delays on consecutive actions to sequence them (e.g. play a sound at 0 ms, then flash the screen at 2000 ms).

---

## Banned Areas

Watchdog automatically suppresses all alert firing in certain competitive PvM areas where external assistance tools are prohibited:

- Inferno and Fight Caves (TzHaar)
- Chambers of Xeric (CoX)
- Theatre of Blood (ToB)
- Tombs of Amascut (ToA)
- Nightmare / Phosani's Nightmare
- Alchemical Hydra
- Vardorvis, The Leviathan, The Whisperer, Duke Sucellus
- Vorkath
- Colosseum
- Kalphite Queen area
- Yama, Delve boss

If your alerts are not firing and you are in or near one of these locations, this is why. No action is needed — alerts resume automatically when you leave the area.
