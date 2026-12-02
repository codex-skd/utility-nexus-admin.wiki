# Datapack Loading

> Applies to Utility Nexus Admin 1.2.1 for Minecraft 1.21.1 and 0.0.0-beta.1 for Minecraft 26.1.2 (NeoForge).

## What it does

Every datapack found in:

```
<gameDir>/datapacks/
```

is **injected into every world automatically** — client and server alike.

The problem it solves: Minecraft's datapack system is per-world. To give every world the same pack you
normally copy it into each `world/datapacks/`, or maintain a copy per world and remember to update
them all. This puts them in one folder and they apply everywhere.

There is **no per-world toggle and no per-world copying**. The packs are always enabled.

## Options

All under `[datapack]`:

| Option | Default | What it does |
| --- | --- | --- |
| `autoLoad` | `true` | Master switch. `false` and the global folder is **ignored entirely**. |
| `validateOnLoad` | `true` | Validate pack structure before injecting; skip invalid ones with a warning. |
| `createMissingMetadata` | `true` | Generate a default `pack.mcmeta` if a **folder** pack has none. |

## Validation

With `validateOnLoad` on, a pack is checked before it is injected:

- `pack.mcmeta` must parse.
- a `data/` directory must be present.

**An invalid pack is skipped with a WARN in the log, and the rest still load.** One broken pack does not
take the whole set down.

If a pack you expected does not appear, **the log is where it says why.** That is the first place to
look.

## Automatic metadata repair

With `createMissingMetadata` on, a **folder** datapack missing its `pack.mcmeta` gets a default one
generated, at **pack format 48** on 1.21.1, and with `min_format`/`max_format` set to the running game's data pack format (101 on 26.1.2) on 26.1.2.

**ZIP packs without a `pack.mcmeta` cannot be repaired and are skipped.** That limit is real and worth
knowing: a zip is binary and the mod will not rewrite inside it. If you need a zip to work, add the
`pack.mcmeta` yourself.

## Commands

Under the `/una datapack` subtree — see [Commands and Config](Commands-and-Config):

| | |
| --- | --- |
| `list` | Show what is loaded. |
| `load` | Load one pack. |
| `loadall` | Load everything in the global folder. |
| `reload` | Reload. |
| `unload` | Unload a pack. |
| `validate` | Validate without loading. |

## The command tree can be disabled

`commands.enableDatapackCommands` controls whether the `/una datapack ...` subtree is registered at
all. Turning it off removes the commands but **not** the automatic loading — those are separate
switches.

## Note on what these packs are

They are **ordinary Minecraft datapacks**. Nothing about them depends on this mod, so a world remains
valid and readable after you uninstall. The only thing lost is the automatic injection.

## Interaction with vanilla

This uses the standard datapack mechanism — it does not invent a parallel one. A pack loaded this way
is indistinguishable from one placed in `world/datapacks/`, including its `pack.mcmeta` requirements
and its ordering relative to other packs.