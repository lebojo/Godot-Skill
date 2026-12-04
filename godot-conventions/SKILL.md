---
name: godot-conventions
description: Conventions for Godot 4.4+ projects. ALWAYS use this skill before writing, editing, refactoring, or reviewing GDScript (.gd), scenes (.tscn), or resources (.tres), and before structuring a Godot game — covers scenes over code, multiplayer with MultiplayerSynchronizer, sound effects, game backend database migrations, animation retargeting, and coding conventions (no comments).
---

# Godot Conventions

Standards for Godot 4.4+ projects (typed dictionaries required). **Before finishing any task, audit your own diff against every rule in this file** and fix what breaks them.

## 🌳 Scenes Over Code

- **Build Node Trees in Scenes**: Create nodes in `.tscn` files with built-in nodes, never with `add_child()` in `_ready()`. The developer edits scenes in the editor; nodes created in code are invisible there.
- **Resources Too**: Meshes, materials, and `ViewportTexture` belong in the scene as `sub_resource`, with `resource_local_to_scene` when each instance needs its own copy.
- **Code Keeps Only the Dynamic**: Instance scenes from data (`PackedScene.instantiate()` for list items, spawned entities) and compute what depends on runtime values (safe area, screen size). Everything static is in the scene.
- **Decide First**: Apply this before writing any setup code, not as a refactor afterwards.

## 🌐 Multiplayer

- **`MultiplayerSynchronizer` Over Snapshot RPCs**: Never hand-write RPCs that send state snapshots. Replicate properties with synchronizers.
- **One Synchronizer per Direction**: The server has authority over game state. Each client has authority over a separate inputs node that the server reads.
- **RPCs for One-Shot Events Only**: Lobby events, match start, chat — not continuous state.
- **Gotchas**:
    - Synchronizers pair by `NodePath`: the node must exist at the same path on every peer from the start.
    - `peer_connected` also fires on clients: once for the server (id `1`) and once for every other client. Guard host-only logic with `multiplayer.is_server()`.

## 🔊 Sound Effects: Ephemeral Voices

- **Pattern**: A tiny scene (`AudioStreamPlayer` root) plays in `_ready()` and frees itself on `finished`. An autoload spawns it by key: `Sfx.play(&"coin")`.

`sfx_voice.gd`, attached to the root of `sfx_voice.tscn`:

```gdscript
extends AudioStreamPlayer

func _ready() -> void:
	finished.connect(queue_free)
	play()
```

`sfx.gd`, the root script of the `Sfx` autoload scene, with streams assigned in the inspector and `process_mode` set to `Always` on the root so sounds still play while the tree is paused:

```gdscript
extends Node

const VOICE := preload("res://audio/sfx_voice.tscn")

@export var streams: Dictionary[StringName, AudioStream]

func play(key: StringName) -> void:
	if not streams.has(key):
		push_warning("Unknown sfx key: %s" % key)
		return
	var voice: AudioStreamPlayer = VOICE.instantiate()
	voice.stream = streams[key]
	add_child(voice)
```

- **Scope**: One-shot sounds only. Music and loops use a persistent player.
- **Deviations**: A dedicated bus, a `const preload` bank, or one player per sound are fine when argued. State the reason; never silently replace the pattern.

## 🗄 Game Backend Database

- **Before Production**: Edit `schema.sql` directly (`CREATE TABLE IF NOT EXISTS`) and say the database must be recreated by removing only its volume (`docker compose down && docker volume rm <project>_<db-volume>`). Never `docker compose down -v`: it wipes every volume of the project. No `ALTER TABLE`, no migration files.
- **Once in Production**: Write real migrations; never recreate the database.

## 🦴 Animation Retargeting

- **Global Space**: Retarget bone rotations in global space (`G_target = G_source · C`). Copying local rotations passes numeric checks but bends limbs wrong when rest axes differ by 90° or 180°.
- **Verify by Rendering**: Check a retarget by rendering poses, never by numbers alone.
- **Gotcha**: `AnimationNodeAnimation.loop_mode` only applies (and only serializes in `.tres`) when `use_custom_timeline` is on. Otherwise set looping on the `Animation` resource itself, knowing it affects every user of that animation.

## 🖋 Coding Standards

- **No Comments**: Never write `#` comments or `##` doc comments. Rename variables and functions until the code reads alone. Remove existing comments from the code you touch.
- **Readability**: Small functions with explicit names, logical order, no clever tricks.
