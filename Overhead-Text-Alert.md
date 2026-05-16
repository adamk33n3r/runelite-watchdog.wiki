# Overhead Text Alert

The Overhead Text alert fires when text appears above an NPC or player. You can match on the text content, the name of the entity it appeared above, or both.

> 📷 **Screenshot needed:** _The Overhead Text alert panel showing the message pattern field, the NPC/player name filter field, and the regex toggle_

---

## Fields

### Message Pattern
A glob or regex pattern matched against the overhead text. The text is matched as raw characters — color tags such as `<col=ff0000>` are stripped before matching, so you do not need to include them in your pattern.

- Glob example: `*ready*` matches any overhead text containing the word "ready"
- Regex example: `^Jad$` matches only the exact text "Jad"

Leave this blank to match any overhead text from the named entity.

### NPC / Player Name
Optional. When filled in, the alert only fires when the overhead text appears above an entity whose name matches this value. Supports glob patterns by default; enable the regex toggle next to this field to use a regular expression instead.

Leave blank to match overhead text from any entity.

### Regex Toggle
Switches the **Message Pattern** (and NPC Name filter if filled in) from glob matching to full regular expression matching.

---

## Capture Groups

Capture groups work in both fields. Values captured from the **Message Pattern** are available as `$1`, `$2`, etc. in your actions. See [Capture Groups](Capture-Groups) for examples.

---

## Practical Examples

- **Jad prayer flips**: set Message Pattern to `*` and NPC Name to `TzTok-Jad` to catch any overhead prayer change on Jad. *(Note: Watchdog is suppressed in the Fight Caves — see [Banned Areas](Common-Settings#banned-areas).)*
- **NPC dialogue**: match a specific NPC's dialogue line by setting the NPC Name filter and a message pattern for the text you want to catch.
- **Player overhead chat**: leave NPC Name blank and use a pattern to catch any overhead message from any player, such as `*gz*` to detect congratulations.
