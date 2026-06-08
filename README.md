# AR Custom Plane Manager

A Unity AR mobile application that uses ARFoundation to detect real-world surfaces and spawn a 3D prefab on them. Users can interact with the spawned object using touch gestures and change its color via UI buttons.

---

## How It Works

### Scenes

The project has two scenes:

- **IntroScene** — The landing screen shown when the app launches. Contains buttons to start tracking, toggle instructions, and exit the app.
- **MainScene** — The core AR experience where plane detection and object interaction happen.

---

### Core Scripts

#### `CustomSpawner.cs`
The main AR interaction script attached to the AR Session Origin in MainScene.

- On first tap, it raycasts against detected AR planes and spawns the model prefab at the hit position.
- Once placed, single-finger drag rotates the object around the Y axis.
- Two-finger pinch scales the object up or down.
- Color buttons in the UI change the material color of the spawned object and all its children.

#### `InteractionManager.cs`
An earlier/alternative spawner that places and continuously repositions a prefab on AR planes as the user taps. The spawned object also faces the camera automatically.

#### `FaceCamera.cs`
Attached to any object that should always face the AR camera. In `LateUpdate`, it uses `LookAt` and locks the rotation to the Y axis so the object doesn't tilt.

#### `ARTemplateMenuManager.cs`
Manages the in-scene UI in MainScene:
- Shows/hides the object creation menu with animation.
- Handles delete button visibility based on the currently focused interactable.
- Toggles plane debug visuals and the AR debug menu.
- Clears all spawned objects from the scene.
- Adjusts UI layout for small phone screens.

---

### Gesture Controls (MainScene)

| Gesture | Action |
|---|---|
| Single tap on plane | Spawn object |
| Single finger drag | Rotate object (Y axis) |
| Two-finger pinch | Scale object |
| Tap color button | Change object color |

---

## Project Setup

### Requirements

- Unity 6 (6000.x)
- AR Foundation
- XR Interaction Toolkit
- ARCore XR Plugin (Android) / ARKit XR Plugin (iOS)
- Universal Render Pipeline (URP)
- TextMesh Pro

### Build Target

- Android (ARCore) — a pre-built APK is available at `Builds/Planetrack.apk`
- iOS (ARKit) — supported via ARKit plugin

### Scene Build Order

In **File > Build Settings**, ensure the scenes are ordered:
1. `Assets/Scenes/IntroScene` (index 0 — first scene on launch)
2. `Assets/Scenes/MainScene` (index 1)

---

## Project Structure

```
Assets/
├── CustomSpawner.cs           # Spawning, rotation, scaling, color change
├── InteractionManager.cs      # Alternative plane-based spawner
├── FaceCamera.cs              # Makes objects billboard toward the camera
├── MobileARTemplateAssets/
│   └── Scripts/
│       └── ARTemplateMenuManager.cs  # UI menu management in MainScene
├── Scenes/
│   ├── IntroScene.unity       # App entry point
│   └── MainScene.unity        # AR experience
├── Prefabs/                   # AR plane and spawnable object prefabs
└── Materials/                 # Plane and object materials
```

---

## APK

A ready-to-install Android build is located at:
```
Builds/Planetrack.apk
```
