## Keyboard Shortcuts
**Toggle add-on:** will toggle the display of image data on all pages like the browser toolbar button. This is a command/extension shortcut, to edit go to `about:addons > click the gear icon (in the top right) > Manage Extension Shortcuts`

**Quick show / hide:** will also toggle the display of image data, but only when held down. So if the state before pressing this shortcut is off, it will then be on while the key combination is held down and then off when released. To disable this shortcut, focus the text field and press Escape.

## Data Display
**Minimum Resolution:** Images, on the page, smaller than either the minimum width or height will not get or show image data. So if the minimum is 0x40, 18x20 will be blocked, but 18x42 will be shown.

## Custom CSS
* [Learn CSS](https://developer.mozilla.org/en-US/docs/Learn/CSS/First_steps)
* [CSS presets](https://github.com/aridacity/imageData/blob/master/presets.css)

Positioning can be fine tuned with CSS position properties (e.g. `bottom: 10px; right: 10px;`).
The follow cursor and tool tip position modes can be constrained to follow a single axis of the cursor:
* To follow just the horizontal movement use `top:` or `bottom:`
* To follow just the vertical movement use `left:` or `right:`

### [Transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/transition)

When image data is shown or hidden, the visibility and opacity css properties are set; allowing for smooth transitions. The initial fade in won't work unless the Display delay option is set above 0.

Example 800 millisecond fade in and out

`transition: visibility 0.8s, opacity 0.8s ease;`

Example 500 millisecond fade in and no fade out

`transition: visibility 0s, opacity 0.5s ease;`