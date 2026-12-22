# DropZone

A third-person mobile battle royale prototype built with Unity and C#.

## Current milestone — Prototype 0.1

- Third-person character movement using a Character Controller
- Camera-relative movement
- Jumping and gravity
- Smooth follow camera
- Keyboard controls for editor testing

## Planned roadmap

1. Player movement and camera
2. Mobile joystick and action buttons
3. Prototype island and environment
4. Weapon handling, aiming and shooting
5. Loot, inventory and health
6. Training bots and combat loop
7. Shrinking safe zone
8. Multiplayer, lobby and match flow
9. Android optimisation and builds

## Getting started

1. Install Unity Hub and a supported Unity 6 editor.
2. Create a new **3D (Built-In Render Pipeline)** project named `DropZone`.
3. Copy the `Assets` folder from this repository into the project.
4. Create a scene with a Plane, a Capsule and a Camera.
5. Add a Character Controller component to the Capsule.
6. Attach `PlayerMovement.cs` to the Capsule.
7. Attach `ThirdPersonCamera.cs` to the Camera and assign the Capsule as its target.
8. Press Play. Use WASD or arrow keys to move and Space to jump.

## Editor controls

| Input | Action |
|---|---|
| W / A / S / D | Move |
| Space | Jump |
| Mouse | Rotate camera |

Mobile touch controls will be added in the next milestone.

## Project structure

```
Assets/
  Scripts/
    Player/
      PlayerMovement.cs
    Camera/
      ThirdPersonCamera.cs
```

## Note

DropZone is an original learning project inspired by the battle royale genre. It is not affiliated with or a copy of any existing game. All original assets, names, maps and branding will be developed independently.
