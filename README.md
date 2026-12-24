# Example: Boss rush

Several boss fights in one run (since API 1.18). The game's two bosses come one after the other, then
both at once under one bar, with a rest between the fights to open chests in; the last fight wins the run.

One of the example mods of the game Direction Down: play it, take it apart, start your own from it.

## Play it

In the game's client (**Mods**, **My mods**) or in the game's mods menu, install `vblacksquare/direction-down-example-boss-rush`.

## Change it

The installed game runs the mod straight from this folder (on macOS the program is inside the `.app`):

```bash
<game> -- --mod-dev="$PWD"
```

`reload` in the console takes a change in. `--check-mod="$PWD"` says what is wrong with the mod, `--pack-mod="$PWD"` makes
`build/example_boss_rush.pck`. The mod API is described in `docs/modding.md` and `docs/modding-tutorial.md`, which come with the game.
For a mod of your own change `id`, `name`, `author` and `repo` in `mod.json`, and the folder's texts in `lang/`.

A tag `v` and the `version` of `mod.json` releases the mod: the workflow packs it and attaches the pack.

## Where it comes from

The original is part of the game's sources, whose tests run it. This repository is a copy that follows it.
