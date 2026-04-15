# wolf_behavior

A standalone RedM script that adjusts ambient wolf NPCs to behave more like real wolves.

## What it does

By default, RDR2's wolves have very large detection ranges and are locked into combat with no flee behavior. They'll charge a fully armed player from extreme distances without hesitation. This script patches nearby ambient wolves to:

- Reduce seeing range to ~30m (from game default which can exceed 80m)
- Reduce hearing range to ~20m
- Allow wolves to flee when injured
- Make wolves hesitate when engaging armed opponents
- Re-check wolves periodically to handle RDR2's entity handle reuse

## Installation

1. Drop the `wolf_behavior` folder into your server's `resources` directory.
2. Add `ensure wolf_behavior` to your `server.cfg`.
3. That's it! No SQL, no framework, no dependencies.

## Configuration

Open `client.lua` and adjust the values at the top:

| Variable | Default | Description |
|---|---|---|
| `WOLF_SEE_RANGE` | `30.0` | Visual detection radius (metres) |
| `WOLF_HEAR_RANGE` | `20.0` | Audio detection radius (metres) |
| `MAX_PROCESS_DIST` | `150.0` | Max distance from player to process a wolf |
| `POLL_INTERVAL` | `2000` | How often (ms) the script checks for nearby wolves |
| `RECHECK_INTERVAL` | `30000` | How often (ms) a processed wolf is re-evaluated |

## Compatibility

- Standalone: No framework required
- Works alongside VORP, RSG, RedEM:RP and any other framework
- Client-side only, low performance impact

## License

MIT
