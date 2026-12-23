# Zen Mod: Better CtrlTab Panel

Re-style and add customization options for the CtrlTab panel.

![screenshot](./better-ctrltab-panel.png)

[Source code at GitHub](https://github.com/psu/zen-mods)

## Turn on the panel first

The mod styles a panel that is off by default. Without it, Ctrl+Tab goes straight to the next tab and the mod seems to do nothing.

1. Open Zen's settings and turn on _Ctrl+Tab cycles through tabs in recently used order_. It is the same setting as `browser.ctrlTab.sortByRecentlyUsed` in `about:config`.
2. Have at least three tabs open. With two, Ctrl+Tab switches directly.
3. Hold Ctrl and press Tab.

## v3.1 - Changes

- Fixed Zen's grey panel showing behind the mod's panel, which hid the colors set in _Panel - Background_
- Fixed previews being wider than their item and getting cut off on smaller screens
- Fixed preference _Panel - Adjust Vertical Position_, which had no effect
- Removed the border around the favicon

## v2 - Changes

- Fixed missing preference _Item - Padding_
- Remove preference _Panel - Zoom_
- Added preference _Panel - Border Color_
- Added preference _Panel - Border Width_
- Added preference _Panel - Max-width_
- Added preference _Panel - Adjust Vertical Position_
- Added preference _Item Label - Color_
- Added preference _Item Label - Font Family_
- Added preference _Item Label - Font Weight_
- Added preference _Item Label - Width Overflow_
- Added preference _Item Favicon - Background_
- Update _Favicon - Outdent_ to moves along a diagonal across the preview, set to -150px to position it top-left (instead of Zen's default bottom-right)
