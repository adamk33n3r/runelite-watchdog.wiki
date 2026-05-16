# Alerts

An alert watches for a specific in-game event and fires one or more [actions](Actions) when it is detected. Choose the alert type that matches the event you want to monitor.

> 📷 **Screenshot needed:** _The + dropdown menu in the Watchdog panel showing all available alert types in their categories_

---

## Alert Types

| Alert | What it watches | Dedicated page |
|---|---|---|
| [Game Message](Game-Message-Alert) | System/server messages in the chat box | [Game Message Alert](Game-Message-Alert) |
| [Player Chat Message](Player-Chat-Message-Alert) | Messages from other players | [Player Chat Message Alert](Player-Chat-Message-Alert) |
| [Overhead Text](Overhead-Text-Alert) | Text displayed above NPCs or players | [Overhead Text Alert](Overhead-Text-Alert) |
| [Stat Changed](Stat-Changed-Alert) | Skill level changes (boosts, drains, absolute thresholds) | [Stat Changed Alert](Stat-Changed-Alert) |
| [XP Drop](XP-Drop-Alert) | Receiving XP in a chosen skill | [XP Drop Alert](XP-Drop-Alert) |
| [Sound Fired](Sound-Fired-Alert) | A specific in-game sound effect plays | [Sound Fired Alert](Sound-Fired-Alert) |
| [Spawned Object](Spawned-Alert) | An object, NPC, item, or player spawns or despawns | [Spawned Alert](Spawned-Alert) |
| [Inventory](Inventory-Alert) | Inventory becomes full/empty, slot count, or item quantity | [Inventory Alert](Inventory-Alert) |
| [Location](Location-Alert) | Player is within range of a world coordinate | [Location Alert](Location-Alert) |
| [Notification Fired](Notification-Fired-Alert) | Any RuneLite plugin fires a system notification | [Notification Fired Alert](Notification-Fired-Alert) |
| [Alert Group](Alert-Group) | Organizes other alerts into a folder (not a trigger itself) | [Alert Group](Alert-Group) |
| [Advanced Alert](Advanced-Alert) | Visual node-graph editor for complex multi-trigger logic | [Advanced Alert](Advanced-Alert) |

---

## Common Settings

All alerts share settings for naming, debounce, alert mode, and random actions. See [Common Settings](Common-Settings) for details.

## Pattern Matching

Game Message, Player Chat Message, Overhead Text, Notification Fired, Spawned, and Inventory alerts all support glob patterns (using `*` wildcards and `{}` capture groups) or regular expressions. See [Capture Groups](Capture-Groups) for how to use matched values in your actions.
