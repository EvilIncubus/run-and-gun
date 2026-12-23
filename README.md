# Run and Gun

A top-down arena shooter in Java, built with [libGDX](https://libgdx.com). Survive 25 waves, pick upgrades along the way
and beat the final boss.

## Gameplay

- **Waves:** each one adds more and tougher enemies, a mix of melee and ranged.
- **Bosses:** a mini-boss every 5 waves and the final boss on wave 25.
- **Upgrades:** choose one of three weighted random cards: attack speed, damage, double shot, homing bullets,
  move speed or extra health.
- **Input:** keyboard and mouse, or a gamepad.

| Action | Keyboard and mouse | Gamepad |
| --- | --- | --- |
| Move | WASD | Left stick |
| Aim | Mouse | Right stick |
| Shoot | Left mouse button | Button 0 (A / X) |
| Pick an upgrade | 1, 2, 3 | |
| Pause | Esc | Button 1 |

## Run it

You need JDK 17 or newer.

```bash
./gradlew desktop:run
```

The build passes `-XstartOnFirstThread`, which macOS needs. On Windows and Linux, remove it from
`applicationDefaultJvmArgs` in `desktop/build.gradle` first.

## Code structure

Each rule of the game is its own small system, coordinated by `GameLogicSystem`:

```text
desktop/src/main/java/org/arena/survival/
  entity/   player, enemies, bosses, bullets, upgrade cards
  system/   waves, weapons, collisions, enemy AI, movement, knockback, upgrades, HUD, pause
  input/    one interface over keyboard/mouse and gamepad
  render/   sprites and shapes
  screen/   menu and game screens
```

## Stack

Java, libGDX 1.14 (LWJGL3), gdx-controllers, Gradle, Tiled maps
