# Screen Marker Action

The Screen Marker action draws a rectangle on a 2D region of the game screen. Unlike the [Object Marker](Object-Marker-Notification), a screen marker is anchored to screen coordinates and does not move when the camera rotates.

> 📷 **Screenshot needed:** _The Screen Marker action panel showing the border/fill color pickers, thickness field, Draw button, display time, sticky checkbox, and ID field_

> 📷 **Screenshot needed:** _In-game example of a labeled screen marker drawn over a UI element such as the prayer orb_

---

## Fields

### Border Color
The color of the rectangle's outline.

### Fill Color
The color of the rectangle's interior. Set the alpha channel to transparent (or fully transparent) for an outline-only marker.

### Border Thickness
The thickness of the outline in pixels.

### Draw (button)
Click **Draw** to enter drawing mode. Click and drag on the game screen to define the rectangle's position and size. The marker is positioned based on the screen region you draw.

### Display Time (seconds)
How long the marker stays visible. Set to `0` for no automatic timeout (marker stays until dismissed or RuneLite is restarted).

### Sticky
When checked, the marker persists across sessions and must be explicitly dismissed with a [Dismiss Screen Marker](Dismiss-Notifications) action targeting its ID.

### ID
A text identifier used by [Dismiss Screen Marker](Dismiss-Notifications) to remove this marker. Required for programmatic dismissal.

---

## Screen Marker vs Object Marker

| | Screen Marker | Object Marker |
|---|---|---|
| **Anchored to** | 2D screen position | 3D world tile or object |
| **Moves with camera** | No | Yes |
| **Best for** | UI elements, fixed HUD overlays | In-world objects, tiles |

Use Screen Marker when you want to highlight a part of the UI (prayer orb, health orb, an inventory slot). Use [Object Marker](Object-Marker-Notification) when you want to highlight something in the game world that moves as the camera moves.

---

## Integration with RuneLite Screen Markers Plugin

Screen markers created by Watchdog are visible through RuneLite's built-in Screen Markers overlay system. They will appear in the Screen Markers plugin list but are managed by Watchdog.
