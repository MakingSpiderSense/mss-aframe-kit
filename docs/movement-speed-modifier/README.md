# movement-speed-modifier

## Overview

The `movement-speed-modifier` component applies a reusable speed multiplier to movement in A-Frame scenes. It is compatible with both the standard `movement-controls` component from the [aframe-extras](https://github.com/c-frame/aframe-extras/blob/master/src/controls/README.md) library and the `arm-swing-movement` component from this library.

It features built-in support for multiple activation methods, including VR controller thumbstick clicks, keyboard shortcuts (Shift+W), and touch input for mobile devices. Additionally, it provides visual feedback through camera-attached "speed lines" and optional sound effects when the boost is active.

_Tested with A-Frame 1.7.0_

## Basic Usage

Add the `movement-speed-modifier` component to your player entity (the same entity that has `movement-controls` or `arm-swing-movement`).

```html
<a-entity id="rig"
    movement-controls="speed: 0.15;"
    movement-speed-modifier="multiplier: 2; boostSound: #sprintSound">
    <a-entity camera position="0 1.6 0" look-controls></a-entity>

    <!-- Left Controller (required for VR thumbstick boost) -->
    <a-entity oculus-touch-controls="hand: left"></a-entity>
    <a-entity oculus-touch-controls="hand: right"></a-entity>
</a-entity>

<a-sound id="sprintSound" src="url(sprint.mp3)"></a-sound>
```

## Properties

| Parameter | Type | Description | Default | Options |
| --------- | ---- | ----------- | ------- | ------- |
| enabled | Boolean | Determines if the component is active. | `true` | `true`, `false` |
| multiplier | Number | Multiplier to apply to base speed when boost is active. | `1.5` | Any positive number |
| joystickEnabled | Boolean | If true, left joystick click toggles the multiplier while held forward. | `true` | `true`, `false` |
| keyboardEnabled | Boolean | If true, holding Left Shift + W enables the boost. | `true` | `true`, `false` |
| leftController | Selector | Selector for the left hand controller for VR input. | `[oculus-touch-controls*="hand: left"], ...` | Any CSS selector |
| linesEnabled | Boolean | Show animated speed lines while the boost is active. | `true` | `true`, `false` |
| lineColor | Color | Color of the speed lines. | `#ffffff` | Any color string |
| lineCount | Number | Number of speed line entities to create. | `16` | |
| lineOpacity | Number | Opacity of the speed lines. | `0.1` | `0` to `1` |
| lineDistance | Number | Distance (meters) in front of the camera for speed lines. | `0.5` | |
| linePatternInterval | Number | Time (ms) between random speed line pattern changes. | `100` | |
| boostSound | Selector | Optional entity with a `sound` component to play when boosting. | `""` | Any CSS selector |

## Behavior & Features

- **Multi-Input Support:**
    - **VR:** Click the left thumbstick while pushing forward to sprint. The boost stays active as long as the stick is held forward.
    - **Desktop:** Hold **Left Shift** and **W** to sprint.
    - **Mobile:** A single touch on the screen (moving forward) will trigger the speed line effect if enabled.
- **Component Synergy:**
    - **`movement-controls`:** Automatically detects and modifies the `speed` property. It also compensates for the built-in 2x keyboard sprint multiplier in `movement-controls` to ensure your specified `multiplier` is accurate.
    - **`arm-swing-movement`:** Automatically detects and modifies the `speedFactor` property.
- **Speed Lines:** Generates a "lampshade" cone of randomized line segments attached to the camera, creating a sense of rapid forward motion.
- **Audio Feedback:** Triggers a sound via the `boostSound` selector the moment a boost is initiated.

## Methods

### `setManualBoost(active)`

Allows external components or scripts to manually activate or deactivate the speed multiplier.

```javascript
// Example: Trigger boost from another component
el.components['movement-speed-modifier'].setManualBoost(true);
```

## Additional Notes

- **Initial Speeds:** The component caches the base speed values of movement components upon initialization. Any changes to base speeds should be made before this component initializes or requires a manual re-cache if modified dynamically.
- **Compatibility:** While designed for `movement-controls` and `arm-swing-movement`, it can be extended or adapted for other custom movement systems by modifying the `cacheBaseSpeeds` and `applySpeedMultiplier` functions.

## Limitations

- **Left Controller Only:** VR thumbstick activation is hardcoded to the left controller.
- **Forward Only:** The boost (and speed lines) are primarily designed for forward movement. Speed lines will not show if moving backward or sidestepping without forward input.

---

Feel free to reach out to me at [Making Spider Sense](https://makingspidersense.com/contact/) for any questions!
