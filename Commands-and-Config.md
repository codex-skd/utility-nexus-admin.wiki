# Commands and Config

> Applies to Utility Nexus Admin 1.2.1 for Minecraft 1.21.1 and 0.0.0-beta.3 for Minecraft 26.1.2 (NeoForge).

## The command root

Everything is under `/una`, and it requires an OP permission level — **2 by default**, configurable 0–4.

The level is applied **when the command tree is built**, which is at server start or after a datapack
reload. Changing it needs a restart.

Subcommands: `help`, `version`, `config`, plus the `datapack` and `pregen` subtrees.

## `pregen`

| | |
| --- | --- |
| `start` | Start pregeneration. |
| `stop` | Stop it. |
| `pause` | Pause without losing position. |
| `resume` | Continue. |
| `status` | Current state. |
| `radius` | Get or set the radius in blocks. `-1` is unlimited. |
| `center` | Set the centre. |
| `dimension` | Get or set the dimension. |
| `enabled` | Get or set enabled. |
| `config` | Show current settings. |

## `datapack`

| | |
| --- | --- |
| `list` | What is loaded. |
| `load` | Load one pack. |
| `loadall` | Load everything in the global folder. |
| `reload` | Reload. |
| `unload` | Unload a pack. |
| `validate` | Validate without loading. |

See [Datapack Loading](Datapack-Loading).

## The config

```
config/utility_nexus/admin/config.toml
```

Every option, with defaults. Nothing needs changing.

## `[datapack]`

| Option | Default | Range |
| --- | --- | --- |
| `autoLoad` | `true` | — |
| `validateOnLoad` | `true` | — |
| `createMissingMetadata` | `true` | — |

## `[commands]`

| Option | Default | Range |
| --- | --- | --- |
| `opLevel` | `2` | 0 – 4 |
| `enableDatapackCommands` | `true` | — |
| `enableConfigCommands` | `true` | — |

`enableDatapackCommands` removes the `/una datapack` subtree. Note it does **not** disable automatic
loading — separate switches.

## `[logging]`

| Option | Default | Values |
| --- | --- | --- |
| `level` | `INFO` | `DEBUG` · `INFO` · `WARN` · `ERROR` |

Drop to `DEBUG` when diagnosing why a datapack did not load — that is where the skip reasons go.

## `[creative]`

| Option | Default |
| --- | --- |
| `sortTabsAlphabetically` | `true` |
| `vanillaTabsFirst` | `true` |

Client-side. See [Creative Tabs](Creative-Tabs).

## `[structures.noOverlap]`

| Option | Default | Range |
| --- | --- | --- |
| `enabled` | `true` | — |
| `marginBlocks` | `16` | 0 – 64 |
| `protectedStructures` | `minecraft:stronghold`, `minecraft:ancient_city`, `twilightforest:*` | list |
| `ignoredStructures` | empty | list |
| `logRejections` | `true` | — |

Minecraft 26.1.2 only. See [Structure No-Overlap](Structure-No-Overlap).

## `[daycycle]`

Common config (`config/utility_nexus/admin/config.toml`). Minecraft 26.1.2 only.

| Option | Default | Range |
| --- | --- | --- |
| `enabled` | **`false`** | — |
| `dayDurationSeconds` | `587` | 1 – 86400 |
| `duskDurationSeconds` | `90` | 1 – 86400 |
| `nightDurationSeconds` | `433` | 1 – 86400 |
| `dawnDurationSeconds` | `90` | 1 – 86400 |

See [Day-Night Cycle](Day-Night-Cycle).

## `[pregen]`

The budgets that keep it invisible, then the cycle and the area:

| Option | Default | Range |
| --- | --- | --- |
| `chunksPerTick` | 8 | 1 – 200 |
| `maxConcurrentChunks` | 4 | 1 – 64 |
| `maxMillisPerTick` | 8 | 1 – 40 |
| `maxServerMspt` | 45 | 10 – 500 |
| `workSeconds` | 300 | 5 – 86400 |
| `restSeconds` | 120 | 0 – 86400 |
| `resumeGraceSeconds` | 30 | 0 – 3600 |
| `startupDelaySeconds` | 60 | 0 – 3600 |
| `startX` | 0 | any |
| `startZ` | 0 | any |
| `radius` | 0 | −1 = unlimited |
| `dimension` | `minecraft:overworld` | any |
| `enabled` | — | — |

See [Chunk Pregeneration](Chunk-Pregeneration) for what each one does.

## `[schedule]`

Off by default. Higher burst budgets, for a window when the server should be empty:

| Option | Default | Range |
| --- | --- | --- |
| `enabled` | **`false`** | — |
| `startHour` | 8 | 0 – 23 |
| `endHour` | 10 | 0 – 23 |
| `burstChunksPerTick` | 64 | 1 – 200 |
| `burstMaxConcurrentChunks` | 16 | 1 – 64 |
| `burstMaxMillisPerTick` | 30 | 1 – 40 |
| `burstMaxServerMspt` | 500 | 10 – 500 |
| `ignorePlayers` | `true` | — |
| `autoStopAtWindowEnd` | `true` | — |
| `requireRestartAfter` | `true` | — |

## Tuning

| Symptom | Change |
| --- | --- |
| Pregen too slow | `chunksPerTick` up, watch `maxMillisPerTick` |
| Server stuttering during pregen | `maxMillisPerTick` down to 4–5, then `chunksPerTick` down |
| A datapack did not load | `[logging] level = DEBUG`, then check the WARN |
| A folder datapack skipped | `pack.mcmeta` missing — `createMissingMetadata` fixes folders, **never zips** |
| Tabs sorted but you want vanilla first | `vanillaTabsFirst` is already `true`; check the client has the mod |
| Nights or days too long or short | `[daycycle]` durations, with `enabled = true` |
| Command permission not applying | Restart, or reload datapacks — the tree is built at startup |