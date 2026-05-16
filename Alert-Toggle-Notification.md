# Alert Toggle Action

The Alert Toggle action enables, disables, or toggles the enabled state of one or more other alerts.

> 📷 **Screenshot needed:** _The Alert Toggle action panel showing the pattern field and mode dropdown_

---

## Fields

### Pattern
A glob or regex pattern matched against alert names. All alerts whose names match will be toggled.

- Glob example: `Slayer*` matches all alerts whose names start with "Slayer"
- Glob example: `*` matches every alert
- Regex: enable the regex toggle next to the field to use regular expressions for more precise targeting

### Mode
What to do with matching alerts:

| Mode | Effect |
|---|---|
| **Enable** | Turns matching alerts on |
| **Disable** | Turns matching alerts off |
| **Toggle** | Flips the enabled state of each matching alert |

---

## Practical Examples

- **Self-disable after first fire**: add an Alert Toggle action to the alert itself (matching its own name) with Mode = Disable. The alert fires once and then disables itself. Re-enable it manually when needed.
- **Profile switching**: a hotkey-triggered alert with one Toggle action that enables a "Slayer" group and another that disables a "Skilling" group — effectively switching between profiles.
- **Conditional activation**: a game-state alert (entering a boss area) enables a set of boss-specific alerts; leaving the area disables them.

---

## Notes

- Alert Toggle acts on alerts by their **name**, not type or ID. Keep alert names unique if you need precise targeting.
- Toggling an [Alert Group](Alert-Group) also affects all alerts inside it.
- Toggling an alert that is inside a disabled group will change its individual state, but it will remain suppressed by the group until the group is re-enabled.
