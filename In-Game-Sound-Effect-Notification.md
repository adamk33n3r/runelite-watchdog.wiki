# In-Game Sound Effect Action

The In-Game Sound Effect action plays a built-in OSRS sound effect using its numeric sound ID. The sound is played at the volume you configure, layered on top of the game's existing audio.

> 📷 **Screenshot needed:** _The In-Game Sound Effect action panel showing the sound ID field with up/down arrows and the volume slider_

---

## Fields

### Sound ID
The numeric ID of the OSRS sound effect to play. You can browse IDs at the [OSRS Wiki sound effects list](https://oldschool.runescape.wiki/w/List_of_sound_effects) or use the up/down arrows next to the field to step through IDs and preview them.

### Volume
A value from `0` (silent) to `10` (maximum). This adjusts the playback level of this specific notification; it does not permanently change your game's sound settings.

---

## Notes

- The sound plays in your RuneLite client only; other players do not hear it.
- If you want to play a custom audio file you recorded or downloaded, use the [Custom Sound](Custom-Sound-Notification) action instead.
- Sound IDs can change between game updates.
