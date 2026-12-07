# Structure No-Overlap

> Applies to Utility Nexus Admin 0.0.0-beta.2 for Minecraft 26.1.2 (NeoForge). Not available for Minecraft 1.21.1 yet.

## What it does

Stops structures from **different mods** from generating on top of each other.

Every mod places its structures on its own grid and none of them knows about the others, so in a big
modpack a village, a dungeon and a modded tower can end up inside the same spot. This feature checks every
structure right before it is stored and **drops it if it would overlap one that is already there**.
Structures may still end up close to each other; they just no longer share blocks.

## How it works

- Each time a structure start is generated, its bounding box is compared with the starts already accepted in the **same dimension**.
- The box is widened by `marginBlocks` on the X and Z axes only. Heights are compared as they are, so a cave structure under a surface one is fine.
- If they collide, the new structure is **dropped, not moved**. First come, first served: whichever generates first wins.
- Accepted starts are saved per dimension, so the check keeps working after a restart.
- It only covers chunks generated **after** the feature is on. Terrain that already exists is not scanned.

## The options

All under `[structures.noOverlap]` in `config/utility_nexus/admin/config.toml`:

| Option | Default | What it does |
| --- | --- | --- |
| `enabled` | **`true`** | Master switch. |
| `marginBlocks` | `16` | Horizontal gap, in blocks, kept between structures (0 – 64). With `0` only real overlap is blocked. |
| `protectedStructures` | `minecraft:stronghold`, `minecraft:ancient_city`, `twilightforest:*` | Never dropped. Everything else yields to them. |
| `ignoredStructures` | none | Not checked and not registered: they may overlap anything. |
| `logRejections` | `true` | Log every dropped structure and the one it collided with. |

Both lists take exact ids (`minecraft:stronghold`) or a whole namespace (`twilightforest:*`).

## Protected vs ignored

- **Protected** structures are always generated. If one is generated *after* a normal structure that sits in the same spot, both stay and they overlap; that is the only case where overlaps remain. Later structures avoid it.
- **Ignored** structures are invisible to the feature. Use it for mods whose structures are meant to chain or cover large areas (large nature features, roads, decoration).
- A structure listed in both lists is treated as protected.

## Reading the log

With `logRejections = true`, every drop is logged:

```
Rejected structure <id> in dimension <dimension> at chunk <x>,<z> due to overlap with <other id>
```

If one mod shows up as both the rejected and the other structure all the time, its structures are designed to sit
next to each other: add it to `ignoredStructures`.

## Tuning

| Symptom | Change |
| --- | --- |
| Too many structures missing | Lower `marginBlocks`, or add the mod to `ignoredStructures` |
| Structures still touching | Raise `marginBlocks` |
| A key structure never generates | Add it to `protectedStructures` |
| One mod rejects itself constantly | Add its namespace to `ignoredStructures` |

See [Commands and Config](Commands-and-Config) for every other option.
