# Alert Group

Alert Groups are folders that organize your alerts into a hierarchy. They have no trigger or actions of their own — they exist purely to help you manage large collections of alerts.

> 📷 **Screenshot needed:** _The alert list panel showing an Alert Group in collapsed form, and the same group expanded with several child alerts visible inside it_

---

## Creating a Group

Click the **+** icon in the Watchdog panel toolbar and select **Alert Group**. A new group appears in the alert list with a default name. Click the name to rename it.

---

## Adding Alerts to a Group

- **Drag and drop**: drag any existing alert onto a group to move it inside.
- **Create inside**: with a group expanded, click the **+** icon to create a new alert directly inside the group.
- **Nesting**: groups can contain other groups, allowing you to build a multi-level hierarchy.

---

## Group Enable / Disable

Each Alert Group has its own enabled toggle. Disabling a group suppresses all alerts inside it without changing each alert's individual enabled state. Re-enabling the group restores all alerts to their previous individual states.

This is useful for creating "profiles" — for example, a Slayer group and a Farming group that you switch between.

---

## Notes

- Dragging alerts between groups and the root level is supported.
- The group's collapse/expand state is saved between sessions.
- Alert Groups do not participate in [debounce](Common-Settings#debounce-time), [alert mode](Common-Settings#alert-mode), or [random notifications](Common-Settings#random-notifications) — those settings belong to individual alerts inside the group.
