# cljd-flame-roguelike

A sandbox for learning ClojureDart by building a top-down roguelike with the
[Flame](https://flame-engine.org) game engine.

Sprites are [Kenney's Tiny Dungeon](https://kenney.nl/assets/tiny-dungeon)
(CC0). Source license at `assets/sprites/License.txt`.

## What's here

- A `FlameGame` subclass (`RogueGame`) that lays down a 16×12 floor of tiles
  and places a player on it.
- Arrow keys move the player one tile at a time.
- All written in cljd; the only Dart file is the one-line shim at
  `lib/main.dart`.

The whole game is a single file: `src/main.cljd`.

## Run

```sh
clojure -M:cljd flutter   # compiles cljd → dart, then `flutter run`
```

Or, for a tighter loop, run the watcher in one terminal:

```sh
clojure -M:cljd watch     # rebuilds on .cljd changes
flutter run               # in another terminal; `r` to hot-reload
```

## Customising

- **Tile coordinates** — change `floor-tile` and `hero-tile` in `src/main.cljd`
  (each is `[col row]` into `assets/images/tilemap_packed.png`, 12 cols × 11
  rows of 16×16 tiles, no padding).
- **Grid size** — `grid-cols`, `grid-rows`.
- **Render size** — `tile-size` (source is 16px; we render at 32px).

## ClojureDart + Flame interop notes

A few things that bit during setup:

- `deftype` with `:extends` only allows **overriding** parent methods. New
  methods (e.g. `move`) need to live under a protocol, or be ordinary `defn`s
  that take the instance — that's what `move-player!` does here.
- Static fields use the `alias.Class/field` form: e.g.
  `srv.LogicalKeyboardKey/arrowLeft`.
- `KeyEventResult` is in `package:flutter/widgets.dart`, not services or
  flame — so `w.KeyEventResult/handled`.
- Mixins on a `:extends` class are listed as `^:mixin SomeMixin` between the
  parent class and the methods that come from it.
- `super` calls use `^super` metadata on `this` at the call site:
  `(.onLoad ^super this)`.

## Where to take it next

A natural progression that exercises more cljd:

1. Walls and collision — keep the player off non-floor tiles.
2. Procedural rooms — Clojure's data manipulation should shine here.
3. Enemies that take a turn after the player moves.
4. Pickups and a tiny inventory.
5. Field-of-view (shadowcasting).

Each of these is a few dozen lines and progressively makes the project look
more like a real roguelike.
