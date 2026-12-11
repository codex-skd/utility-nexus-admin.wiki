# Day-Night Cycle

> Applies to Utility Nexus Admin 0.0.0-beta.3 for Minecraft 26.1.2 (NeoForge). Not available for Minecraft 1.21.1.

## What it does

Lets you choose how long each part of the Minecraft day lasts, in **real seconds**: the day, the dusk, the night and the dawn, each one on its own. Only the **overworld** is affected.

Vanilla's day is a fixed 20 minutes, split roughly into 587 s of day, 90 s of dusk, 433 s of night and 90 s of dawn. With this feature you can, for example, make nights short, keep long days, or stretch the dawn and dusk.

## How it works

- In 26.1.2 the time of day is kept by a **world clock**. The mod changes the speed of the overworld clock at each phase boundary: `speed = ticks in the phase / (seconds you set x 20)`.
- Everything driven by the clock follows along: sky colour, light level, mobs burning in daylight, bees, villager schedules and so on.
- The speed is sent to the clients, so the sky moves smoothly. Clients without the mod may see a small time correction about once per second.
- The phases follow vanilla's own light curve:

| Phase | Clock ticks (of 24000) | Vanilla length |
| --- | --- | --- |
| Day | 133 – 11867 | about 587 s |
| Dusk | 11867 – 13670 | about 90 s |
| Night | 13670 – 22330 | about 433 s |
| Dawn | 22330 – 133 (wraps past midnight) | about 90 s |

- Sleeping, `/time` and the `advance_time` game rule keep working as in vanilla. While time is stopped the mod does nothing.
- When the feature is turned off, and just before the server saves on shutdown, the speed is put back to normal, so no modified speed stays in the world data.

## The options

All under `[daycycle]` in the **common** config, `config/utility_nexus/admin/config.toml` (not in `pregen.toml`; it also applies in singleplayer):

| Option | Default | Range | What it does |
| --- | --- | --- | --- |
| `enabled` | **`false`** | — | Master switch. While off the mod never touches the clock speed. |
| `dayDurationSeconds` | `587` | 1 – 86400 | Real seconds of the day phase. |
| `duskDurationSeconds` | `90` | 1 – 86400 | Real seconds of the dusk. |
| `nightDurationSeconds` | `433` | 1 – 86400 | Real seconds of the night. |
| `dawnDurationSeconds` | `90` | 1 – 86400 | Real seconds of the dawn. |

The defaults add up to 1200 seconds, exactly like vanilla, so turning the feature on without editing the values changes nothing.

## Changing it live

```
/una config set daycycle.enabled true
/una config set daycycle.nightDurationSeconds 120
/una config get daycycle.dayDurationSeconds
```

The new values apply from the next tick.

## Good to know

- Another mod or command that also sets the clock speed (for example `/neoforge day`) is overridden while `daycycle.enabled` is on.
- Very short phases make the sky change fast. A dawn or dusk of a few seconds is allowed but looks abrupt.
- Time-based mechanics are shortened or stretched together with the phase: a 60 s night means mobs, bees and villagers go through their night schedule in 60 s.

## Tuning

| Symptom | Change |
| --- | --- |
| Nights feel too long | Lower `nightDurationSeconds` |
| Want longer days to build or explore | Raise `dayDurationSeconds` |
| Sky changes too abruptly at sunrise or sunset | Raise `dawnDurationSeconds` / `duskDurationSeconds` |
| Another mod's day length stopped working | Turn `enabled` off, or remove the other setting |

See [Commands and Config](Commands-and-Config) for every other option.
