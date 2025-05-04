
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

4. **Visibility Control:** Hide the indicator when the target is behind the camera.

5. **Blueprint-Friendly:** Exposes properties and functions for easy configuration in Unreal Editor.

6. **Customizable UI:** Integrates with a `UUserWidget` for flexible visual representation.

7. **Input Handling:** Supports dead zone thresholds for gamepad or mouse input.

***

## Installation

1. **Download the Plugin**:
    - Download plugin on Fab
2. Enable the Plugin:
    - Open your project in Unreal Editor.
    - Go to **Edit** > **Plugins**.
    - Search for **DirectionMaster** and enable it.
    - Restart the editor if prompted.

***

## Usage

### Setting Up the Component

### Add the Component:
- In the Unreal Editor, open an actor Blueprint (e.g., a player character or HUD manager).
- Add the `DirectionMasterComponent` to the actor via the Components panel.
![image](https://github.com/user-attachments/assets/deddbffe-7984-4ee8-bc20-3cfaf6189498)

### Assign a Widget:
- Create a Blueprint class derived from `DirectionIndicatorWidget`.
![image](https://github.com/user-attachments/assets/a61b1b4e-e74d-4f9c-b748-5afe2e988964)
![image](https://github.com/user-attachments/assets/8b4aa838-7e16-496c-ade2-b30662de51e0)

- Add your Arrow Image to Widget
![image](https://github.com/user-attachments/assets/4c3fb690-ad62-4492-8033-5ec29d6368bf)

- In the `DirectionMasterComponent`, set the `Direction Widget` property to an instance of your widget Blueprint.
![image](https://github.com/user-attachments/assets/c1f0b71a-e3f1-426e-993b-c8543e0193e1)

- Implement the `UpdateDirection`, `StopUpdatingDirection`, and `ResumeUpdatingDirection` functions in the widget Blueprint to define its visual behavior (e.g., rotate an arrow image).
![image](https://github.com/user-attachments/assets/bfe2c2de-53f1-4597-bc95-ac39e0cbd840)
![image](https://github.com/user-attachments/assets/82a7658e-428e-4216-88f5-197995308b99)

### Configure Settings:
- In the `DirectionMasterComponent`, adjust the `Settings` struct to configure the direction mode, snapping, smoothing, and visual options (see Configuration Options ([#configuration-options](https://github.com/Dragomirson/DirectionMasterPlugin_Demo/wiki/DirectionMaster-WIki#configuration-options))).

![image](https://github.com/user-attachments/assets/864e8570-5393-4a2f-98fd-132dfd2e2f80)


## Configuring Direction Modes

The plugin supports three direction modes, set via the `Direction Mode` property:

* **Manual**:
    - Direction is controlled by user input (e.g., mouse or gamepad).
    - Use the `UpdateDirectionFromInput` function to pass input values (e.g., from a Blueprint tick event).
    - Configure `Input Settings` for sensitivity and dead zone.
* **Target**:
    - Points toward a specified `Target Actor` (e.g., an enemy or objective).
    - Set the `Target Actor` property in the component.
* **Location**:
    - Points toward a fixed Target Location in the world.
    - Set the Target Location property.
    - Supports vertical (pitch) calculations for 3D direction indicators.

## Customizing the Widget

* Create a Blueprint class inheriting from `DirectionIndicatorWidget`.
* Implement the following functions in the Blueprint:
    - `UpdateDirection`: Update the widget's appearance based on the provided angle (e.g., rotate an arrow image).
    - `StopUpdatingDirection`: Handle pausing updates (e.g., freeze the arrow).
    - `ResumeUpdatingDirection`: Resume updates (e.g., animate the arrow back to active).
* Example: Rotate a UI image based on the `Angle` parameter using a `Set Render Transform Angle` node.

## Blueprint Integration

* **Add to HUD**:
    - Add the `DirectionIndicatorWidget` to your game's HUD Blueprint.
    - Ensure the `DirectionMasterComponent` is attached to an actor (e.g., the player) and references the widget.
* **Handle Input** (for Manual Mode):
    - In your player Blueprint, capture input (e.g., mouse or gamepad axes).
    - Call `UpdateDirectionFromInput` on the `DirectionMasterComponent`, passing the input values and `DeltaTime`.
* **Dynamic Updates**:
    - Use `SetTarget` or `SetTargetLocation` to dynamically change the target in `Target` or `Location` modes.
    - Use `StopUpdatingDirection` and `ResumeUpdatingDirection` to pause/resume updates.

***

## Code Structure

The plugin is organized into the following files:
* **DirectionMaster.h/.cpp**: Module interface for plugin initialization and shutdown.

* **DirectionMasterComponent.h/.cpp**: Core component handling direction calculations, input processing, and widget updates.

* **DirectionIndicatorWidget.h/.cpp**: UI widget for visualizing direction, with Blueprint-implementable functions.

* **DirectionMasterTypes.h**: Enums and structs for configuration (`EDirectionMode`, `FDirectionSettings`, etc.).

Key classes:
* `UDirectionMasterComponent`: Manages direction logic and updates the widget.

* `UDirectionIndicatorWidget`: Displays the direction visually, customizable via Blueprint.

* `FDirectionSettings`: Struct containing configuration options (mode, snapping, visuals, input).

***

## Configuration Options

The `FDirectionSettings` struct in `DirectionMasterComponent` provides the following properties:

| Property | Type | Description  | Default |
| ------------- | ------------- | ------------- | ------------- |
| `DirectionMode`  | `EDirectionMode` | Mode of direction calculation (`Manual`, `Target`, `Location`). | `Manual` |
| `DirectionOffsetAngle` | `float` | Offset for snapping angles (degrees). | `0.0` |
| `DirectionSidesCount` | `int32` | Number of fixed directions for snapping (e.g., 4 for cardinal directions). | `4` |
| `InputSettings.MouseSensitivity` | `float` | Sensitivity for manual input. | `1.0` |
| `InputSettings.DeadZoneThreshold` | `float` | Minimum input value to register movement. | `0.1` |
| `VisualSettings.TextureUpOffset` | `float` | Angle offset to align the widget's texture (degrees). | `90.0` |
| `VisualSettings.bHideWhenBehind` | `bool` | Hide the widget when the target is behind the camera. | `true` |

Additional component properties:

* `SmoothingSpeed` (`float`): Speed of angle interpolation (higher = faster). Default: `10.0`.
* `TargetActor` (`AActor*`): Actor to track in `Target` mode.
* `TargetLocation` (`FVector`): World location to track in `Location` mode.
* `DirectionWidget` (`UDirectionIndicatorWidget*`): Widget for displaying the direction.

***

## Blueprint Functions

The following functions are exposed to Blueprints:

StopUpdatingDirection**: Pauses direction updates and notifies the widget.

* **ResumeUpdatingDirection**: Resumes direction updates and notifies the widget.

* **SetDirectionMode**: Changes the direction mode (Manual, Target, Location).

* **SetTarget**: Sets the target actor for Target mode.

* **SetTargetLocation**: Sets the target location for Location mode.

* **SetManualDirection**: Sets the direction angle directly in Manual mode.

* **UpdateDirectionFromInput**: Updates the direction based on input values (for Manual mode).

* **SnapAngleToSides**: Snaps an angle to fixed directions (useful for custom logic).



***

## C++ Functions

Key functions in `UDirectionMasterComponent`:

```cpp
void UpdateDirectionFromInput(float InputX, float InputY, float DeltaTime);
void SetDirectionMode(EDirectionMode NewMode);
void SetTarget(AActor* NewTarget);
void SetTargetLocation(FVector NewLocation);
void StopUpdatingDirection();
void ResumeUpdatingDirection();
float SnapAngleToSides(float Angle, int32 Sides, float OffsetAngle);
```

Key widget functions in UDirectionIndicatorWidget (Blueprint-implementable):

```cpp
void UpdateDirection(float Angle);
void StopUpdatingDirection(float Angle);
void ResumeUpdatingDirection(float Angle);
```

***

## Example Use Cases

* **Compass HUD**:
    - Attach `[DirectionMasterComponent](https://github.com/Dragomirson/DirectionMasterPlugin_Demo/wiki/DirectionMaster-WIki#add-the-component)` to the player.
    - Set `DirectionMode` to `Location` and specify a `TargetLocation` (e.g., a quest objective).
![image](https://github.com/user-attachments/assets/81509a11-dfe1-4a7a-a406-75e65c974765)
![image](https://github.com/user-attachments/assets/bd91e087-03eb-4bfa-8dba-fc7a6862925a)
    - [Create](https://github.com/Dragomirson/DirectionMasterPlugin_Demo/wiki/DirectionMaster-WIki#assign-a-widget) a `DirectionIndicatorWidget` Blueprint to rotate an arrow image based on the angle.
    - Enable `bHideWhenBehind` to hide the arrow when the objective is behind the player.
* **Target Tracker**:
    - Use `Target` mode to point at an enemy actor.
    - Implement a flashing effect in the widget's `UpdateDirection` when the target is close.
* **Manual Aiming**:
    - Set `DirectionMode` to `Manual`.
    - In your Blueprint, for the mouse or gamepad event, call the `Update Direction From Input` command.
![image](https://github.com/user-attachments/assets/205cd9a9-7665-4e97-80a2-1fe42fb1fa60)
    - Call `Resume Updating Direction` or `Stop Updating Direction` at the desired location to stop and resume updating the direction.
![image](https://github.com/user-attachments/assets/bd7f659b-58ad-45f7-9ad5-1164ba5dc923)
    - Adjust `InputSettings.DeadZoneThreshold` to fine-tune responsiveness for low value rejection.


***

## Contact

For support or inquiries:
Discord: Join our server at [support](https://discord.gg/D6q26s88Mr).

