# Overhead Text Action

The Overhead Text action displays text above your player character for a configurable duration, visible to you and other players nearby.

> 📷 **Screenshot needed:** _The Overhead Text action panel showing the message field, display time spinner, and text color picker_

> 📷 **Screenshot needed:** _In-game example of overhead text displayed above a player character_

---

## Fields

### Message
The text to display. Supports [capture group](Capture-Groups) substitution with `$1`, `$2`, etc.

### Display Time (seconds)
How long the text stays visible before disappearing. Set to `0` to use the game's default overhead text duration.

---

## Coloring Overhead Text

You can color all or part of the overhead text using RuneLite color tags directly in the Message field:

```
<col=0066cc>Blue text</col>
<col=ff0000>Red text</col>
```

The format is `<col=RRGGBB>text</col>` where `RRGGBB` is a hex color code. You can use multiple color tags in a single message to color different words differently.

Example:
```
<col=00ff00>Farming</col> patch is ready!
```

---

## Notes

- Overhead text is visible to other players in your vicinity, not just yourself.
- Unlike the [Game Message](Game-Message-Notification) action, this does not write anything to the chat box.
- If you want an invisible notification for yourself only, use Game Message or a sound-based action instead.
