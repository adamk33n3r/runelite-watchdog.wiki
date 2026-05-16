# Inventory Alert

The Inventory alert monitors the state of your inventory and fires based on slot count, specific items, or item quantity changes.

> 📷 **Screenshot needed:** _The Inventory alert panel in Full mode, showing the Fire on Change checkbox_

> 📷 **Screenshot needed:** _The Inventory alert panel in Item Count mode, showing the item name field, match type dropdown, comparator, and quantity field_

---

## Alert Types

Select the mode from the **Alert Type** dropdown. Each mode reveals different fields.

### Empty
Fires when your inventory contains 0 items (all 28 slots are free).

### Full
Fires when all 28 inventory slots are occupied.

### Slots
Fires when the number of occupied slots meets a comparator + threshold you specify.

Fields:
- **Comparator** — `==`, `!=`, `<`, `>`, `<=`, `>=`
- **Slot count** — the number of occupied slots to compare against

### Item Count
Fires when the total quantity of a specific item in your inventory meets a comparator + threshold.

Fields:
- **Item Name** — glob or regex pattern matched against item names
- **Match Type** — whether to count **Noted** stacks, **Un-noted** stacks, or **Both**
- **Comparator** — `==`, `!=`, `<`, `>`, `<=`, `>=`
- **Quantity** — the quantity to compare against

### Item Change
Fires when the quantity of a specific item changes by a signed amount in a single game tick.

Fields:
- **Item Name** — glob or regex pattern
- **Match Type** — Noted / Un-noted / Both
- **Comparator** — `==`, `!=`, `<`, `>`, `<=`, `>=`
- **Change amount** — positive = gained, negative = lost, `0` with `!=` = any change

---

## Fire on Change

Available on **Empty**, **Full**, and **Slots** modes.

- **Unchecked** (default) — fires every game tick while the condition remains true. This means it fires repeatedly as long as your inventory stays full, for example.
- **Checked** — fires only on the tick the condition first becomes true. It will not fire again until the condition becomes false and then true again.

For most use cases, you want this **checked** to avoid alert spam.

---

## Practical Examples

- **Inventory full while skilling**: Alert Type = Full, Fire on Change = checked. Fire a Game Message or Sound Effect to prompt a bank trip.
- **Out of food**: Alert Type = Item Count, Item Name = `Shark` (or your food of choice), comparator = `==`, quantity = `0`. Fire a Screen Flash.
- **Received a specific drop**: Alert Type = Item Change, Item Name = `Abyssal whip`, comparator = `>`, change = `0`. Fires when the item is added to your inventory.
- **Running low on supplies**: Alert Type = Slots, comparator = `<=`, slot count = `5`. Fires when fewer than 5 slots are occupied.
