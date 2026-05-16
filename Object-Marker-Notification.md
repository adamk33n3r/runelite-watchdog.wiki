# Object Marker Action

The Object Marker action highlights a world object or tile in the 3D game view. Unlike the [Screen Marker](Screen-Marker-Notification), it is anchored to a world coordinate and moves with the camera as you rotate and zoom.

> 📷 **Screenshot needed:** _The Object Marker action panel showing the highlight mode checkboxes (Hull, Outline, Clickbox, Tile), border/fill color pickers, border width, and display time_

> 📷 **Screenshot needed:** _In-game example of an object marker highlighting a bank chest with a colored hull overlay_

---

## Fields

### Highlight Modes
Choose one or more rendering styles for the highlight. Multiple modes can be active at once.

| Mode | What it draws |
|---|---|
| **Hull** | A filled shape traced around the object's geometry |
| **Outline** | An outline drawn around the object's edges (using the outline feather value for softness) |
| **Clickbox** | A highlight on the object's clickable hitbox |
| **Tile** | A highlight on the ground tile(s) the object occupies |

### Border Color
The color of the outline or border of the highlight.

### Fill Color
The interior color of the hull or tile highlight. Set alpha to transparent for outline-only.

### Border Width
The thickness of the outline, in pixels.

### Outline Feather
Controls the softness/blur of the outline effect. Higher values produce a softer, glowing edge. Only used when **Outline** mode is active.

### Display Time (seconds)
How long the marker is displayed before disappearing automatically. Set to `0` for no timeout.

### Sticky
When checked, the marker persists until explicitly dismissed with a [Dismiss Object Marker](Dismiss-Notifications) action targeting its ID.

### ID
A text identifier used by [Dismiss Object Marker](Dismiss-Notifications) for programmatic dismissal.

---

## Setting the Target Object or Tile

Use the in-panel picker to select the target: click the pick button and then click on an object or tile in the game world. The selected world coordinate is saved in the action.

---

## Screen Marker vs Object Marker

| | Screen Marker | Object Marker |
|---|---|---|
| **Anchored to** | 2D screen position | 3D world tile or object |
| **Moves with camera** | No | Yes |
| **Best for** | UI elements, fixed HUD overlays | In-world objects, tiles |

---

## Dismiss Pattern

Use a sticky Object Marker to persistently highlight an important tile (e.g. a trap to avoid, a safe tile), and dismiss it with a [Dismiss Object Marker](Dismiss-Notifications) action when the condition clears.
