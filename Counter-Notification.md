# Counter Action

The Counter action increments a persistent integer counter stored inside the alert. The count persists between sessions because it is saved as part of your alert configuration.

> 📷 **Screenshot needed:** _The Counter action panel showing the current count value and the reset button_

---

## Fields

This action has no configurable fields. Every time it fires, the counter increments by 1.

### Viewing the Count
The current count is displayed in the action panel header.

### Resetting the Count
Click the **Reset** button in the action panel to zero the counter manually.

---

## Notes

- The counter is stored per-action. If you have multiple Counter actions in the same alert, each maintains its own count.
- The count is saved with your alert profile, so it survives RuneLite restarts and reloading.
- This action is useful for tracking how many times an event has occurred over a session or across sessions (e.g. boss kill count, death count, potion dose count).
- For counter-based conditional logic — such as "only fire an alert after the counter reaches a certain value" — use the Counter node in the [Advanced Alert](Advanced-Alert) editor, which provides flow control based on the count.
