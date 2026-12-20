# mygame

A game built with [Godot Engine](https://godotengine.org/download) 4.8 (GDScript).

Source repository: <https://github.com/luciusrockwing/mygame>

## Get started

1. Install [Godot 4.8](https://godotengine.org/download) (standard build, GDScript)
2. Clone this repository and open `project.godot` in Godot
3. Run the project (F5) — the main menu scene (`scenes/menu/menu.tscn`) is the entry point

## Debug shortcuts

Active in the editor and debug builds, automatically disabled in release exports:

| Key           | Action                                              |
| ------------- | --------------------------------------------------- |
| P             | Pause the game                                      |
| .             | Advance one frame while paused                      |
| R             | Restart the current scene                           |
| Q             | Quit the game                                       |
| Shift (hold)  | Sets time scale to 2x while held                    |

## Project structure

- `assets/` — textures, sprites, sounds, music, fonts
- `scenes/` — Godot scenes and their scripts
- `resources/` — shared resources (themes, ...)
- `addons/` — plugins: scene manager with transitions (`ggt-core`), debug shortcuts (`ggt-debug-shortcuts`)
- `builds/` — output directory for local builds (ignored by git)

Conventions: **snake_case** for files and folders, **PascalCase** for node names.

## Building

From the project root (requires a `godot` binary in your `$PATH`):

```sh
./release.sh
```

Artifacts are written to `builds/<name>-<version>/` for Linux, Windows, macOS and Web.

## Scene management

Scenes are switched through the `GGT` autoload:

```gdscript
GGT.change_scene("res://scenes/gameplay/gameplay.tscn")

# with parameters
GGT.change_scene("res://scenes/gameplay/gameplay.tscn", { "level": 4 })
```

Read incoming parameters in the target scene:

```gdscript
func _ready():
    var params = GGT.get_current_scene_data().params
    print(params.level)
```

---

## Credits

This project is based on [Godot Game Template](https://github.com/crystal-bit/godot-game-template) by [Crystal Bit](https://github.com/crystal-bit), used under the [MIT License](license.txt).