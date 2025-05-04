
# DirectionMaster Plugin for Unreal Engine

**DirectionMaster** is a versatile Unreal Engine plugin designed to manage and visualize directional indicators in games. It provides a flexible system for displaying directions (e.g., arrows or UI widgets) that can point toward a target actor, a specific world location, or be controlled manually via input. The plugin supports smooth angle transitions, angle snapping to fixed directions, and customizable visual behavior, making it ideal for navigation systems, compasses, target trackers, or HUD elements.


***

## Features

1. **Multiple Direction Modes:**
    - Manual: Control direction using mouse, gamepad, or custom input.
    - Target: Point toward a specified actor (e.g., an enemy or objective).
    - Location: Point toward a fixed world location. 

2. **Smooth Direction Transitions:** Interpolates angles for fluid movement using configurable smoothing speed.

3. **Angle Snapping:** Snap angles to fixed directions (e.g., 4, 8, or 16 sides) with customizable offset.

4. **Camera-Based Calculations:** Option to calculate direction based on screen-space (beacon mode) or world-space (compass mode).

5. **Visibility Control:** Hide the indicator when the target is behind the camera.

6. **Blueprint-Friendly:** Exposes properties and functions for easy configuration in Unreal Editor.

7. **Customizable UI:** Integrates with a `UUserWidget` for flexible visual representation.

8. **Input Handling:** Supports dead zone thresholds for gamepad or mouse input.

***

## Installation

1. **Download the Plugin**:
    - Clone the repository or download the ZIP file from GitHub.
    - Place the `DirectionMaster` folder in your project's `Plugins` directory (e.g., `YourProject/Plugins/DirectionMaster`).
2. Enable the Plugin:
    - Open your project in Unreal Editor.
    - Go to **Edit** > **Plugins**.
    - Search for **DirectionMaster** and enable it.
    - Restart the editor if prompted.

***

## Usage

### Setting Up the Component









