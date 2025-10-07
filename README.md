# Super Mario-Style Mobile Platformer in Unity

## Project Overview

This repository captures the high-level design, gameplay pillars, and
production plan for creating a 2D mobile platformer inspired by *Super Mario*.
The target platform is iOS and Android built with Unity 2022 LTS or newer.

## Core Pillars

1. **Responsive Platforming** – Tight jump arcs, air control, wall interactions,
   and enemy collisions tuned for touch controls.
2. **Exploration & Reward Loops** – Hidden areas, collectibles, and branching
   paths that encourage replayability.
3. **Expressive Visuals** – Hand-drawn sprites and layered parallax backgrounds
   that perform well on mobile hardware.
4. **Session-Friendly Progression** – Short levels, checkpointing, and auto-save
   that respect mobile play sessions.

## Gameplay Breakdown

### Player Abilities

- Walk, run, crouch, and jump with variable height based on press duration.
- Power-up system (e.g., mushroom for growth, fire flower for ranged attacks).
- Temporary invincibility after taking damage.

### Enemies & Hazards

- Walking enemies with patrol AI.
- Shell-based enemies that can be kicked.
- Environmental hazards: pits, spikes, moving platforms, and lava.

### Collectibles & Goals

- Coins for score and unlocking bonus stages.
- Power-ups contained in breakable blocks.
- Level exits via flagpole or warp pipe.

## Technical Architecture

### Project Structure

```
Assets/
  Art/
  Audio/
  Prefabs/
  Scenes/
  Scripts/
    Characters/
    Systems/
    UI/
```

### Key Systems

| System | Responsibilities | Notes |
| --- | --- | --- |
| `PlayerController` | Handle input, movement, state transitions | Use Unity's new Input System for touch & gamepad. |
| `EnemyController` | State machine for enemy behaviors | ScriptableObject configs for reusability. |
| `LevelManager` | Checkpointing, timer, victory conditions | Persist data between scenes. |
| `CollectibleManager` | Track coin counts & power-up inventory | Integrate with UI. |
| `CameraController` | Follow player with dead zones & constraints | Cinemachine recommended. |

## Mobile Considerations

- Implement virtual joystick & buttons with customizable layouts.
- Optimize spritesheets and audio for low memory usage.
- Provide 30/60 FPS graphics options with automatic quality scaling.
- Integrate haptic feedback (where supported) and adaptive audio mixing.

## Production Roadmap

1. **Prototype (Weeks 1-2)**
   - Greybox one level, implement core movement, placeholder art.
2. **Vertical Slice (Weeks 3-6)**
   - Finalize player feel, one themed world, two enemy types, basic UI.
3. **Content Expansion (Weeks 7-14)**
   - Additional worlds, bosses, power-ups, polish art/audio.
4. **Soft Launch (Weeks 15-18)**
   - Analytics, A/B testing difficulty, optimize build size.
5. **Global Release (Weeks 19-20)**
   - Localization, marketing assets, platform certification.

## Tooling & Integrations

- **Version Control** – Git LFS for large assets, Unity Smart Merge.
- **CI/CD** – Unity Cloud Build for automated Android/iOS builds.
- **Analytics** – Unity Analytics or GameAnalytics SDK for telemetry.
- **Monetization** – Optional in-app purchases for cosmetic skins and an
  ad-free upgrade.

## Next Steps

- Initialize Unity project with URP template.
- Create prototype scene with tilemap-based level.
- Implement `PlayerController` script and touch input bindings.
- Set up Git LFS tracking for `*.psd`, `*.png`, and audio assets.
