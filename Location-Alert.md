# Location Alert

The Location alert fires continuously while your character is within a set distance of a specific world coordinate. Unlike event-based alerts that fire once when something happens, this alert polls every game tick and fires as long as you remain in range.

> 📷 **Screenshot needed:** _The Location alert panel showing the X/Y/Plane coordinate fields, the Set to Current button, the Distance spinner, and the Cardinal Only and Repeat checkboxes_

---

## Fields

### X, Y, Plane
The target world coordinate (tile). All three values together uniquely identify a tile on any floor of the game world.

- **Plane** is 0 for ground level, 1 for one floor up, etc.

### Set to Current
Click this button to automatically fill the X, Y, and Plane fields with your character's current in-game position. This is the easiest way to set a location.

To find coordinates without using this button, open the RuneLite world map or enable the "Tile Location" option in RuneLite's developer tools (if available on your client).

### Distance
How many tiles away from the target coordinate to trigger the alert. The comparator to the left of the field defaults to `<=`, meaning "fire when within N tiles."

### Cardinal Only
When checked, the alert only fires when you are directly north, south, east, or west of the target tile — not diagonally. This is useful for alerts that should only activate when you are lined up in one of the four cardinal directions.

### Repeat
- **Checked** (default) — the alert fires on every game tick that the distance condition is met.
- **Unchecked** — the alert fires only once per "entry" into range. It resets after you leave range and re-enter.

For most uses, **uncheck Repeat** and pair with [Debounce Time](Common-Settings#debounce-time) to avoid spam.

---

## Practical Examples

- **Approaching a boss instance entrance**: set the coordinate to the lobby tile and Distance to `<= 5`. Fire a Game Message reminder to check your inventory.
- **Farm patch proximity**: set the coordinate to your nearest farming patch and fire a TTS reminder to check the patch.
- **Area warning**: alert when you wander into a dangerous zone by setting a coordinate near its border.

---

## Notes

- The Location alert is a *continuous* alert — it evaluates on every client tick while you are logged in. Use the **Repeat** setting and [Debounce Time](Common-Settings#debounce-time) together to control how often it actually fires.
- For multi-floor areas, make sure the **Plane** value matches the floor your target is on.
