How to contribute:
1) The Warfare patch declares `[stationary_squads]` (in `mod_offline_combat_simulator_warfare_stationary.ltx`), a section that does **not** exist in vanilla `offline_combat_simulator.ltx`. It must always be dltx'ed as `@[stationary_squads]` — the DLTX "safe override" operator. `@` creates the section when no other addon declares it, and merges (unions) with declarations from other addons (e.g. Dux's Innumerable Characters Kit) instead of raising a duplicate-section fatal. Do **not** use `![stationary_squads]`: `!` only overrides a section that already exists and will not create it, so Warfare's stationary squads would silently fail to register whenever no other addon declares the section. (Use `![section]` only for sections that exist in vanilla, e.g. `![offline_health]`.)

2) Commit messages must follow the **Conventional Commits** format, as they are used to automatically bump the version and generate the changelog on release:

   ```
   <type>: <description>
   ```

   | Type | When to use | Version bump |
   |---|---|---|
   | `feat` | New feature or addition | minor (x.**y**.0) |
   | `fix` | Bug fix | patch (x.y.**z**) |
   | `perf` | Performance improvement | patch |
   | `refactor` | Code restructure, no behavior change | patch |
   | `chore` | Maintenance, CI, deps — not shown in changelog | none |

   Add `!` after the type for **breaking changes** — bumps the major version (e.g. `feat!: rework spawn logic`).

   Examples:
   ```
   feat: add dynamic faction reinforcements
   fix: prevent infinite spawn loop after GAMMA update
   perf: reduce squad evaluation overhead
   feat!: replace static squad tables with dynamic config
   ```

3) Each faction HQ (renegade base, Sin mine, UNISG depot) is a FOMOD option in `optionals/HQ *`, with its GAMMA parts in `patches/GAMMA HQ *`. An option ships only what switches the HQ on: its data module `warfare_hq_<id>.script` (read by `warfare_player_hqs`), its `simulation.ltx` rows and its smart `![exclusive]` job hooks. Squad sections, `[ignore_list]` rows, job logic files and `meshes/dynamics/warfare_props` stay in `src`, so a save never loses a definition it holds. With an option unchecked the game must behave as if that HQ was never written. HQ options are chosen per playthrough.

For other mod authors — sharing squads with Warfare (no calls into Warfare needed):

Warfare reads and writes the vanilla squad field `scripted_target`. On a squad Warfare drives:

| `scripted_target` | Meaning |
|---|---|
| `nil` (or `""`) | Warfare drives it and you may take it. |
| `warfare.SQUAD_MARKER` (`"@warfare"`) | Warfare drives it and holds it: leave it alone. |
| anything else | Another mod has it. Warfare stops driving the squad until the field is `nil` again, then takes it back: squads go home, mutants and patrols get a new target from their own logic. |

- To take a squad, write your own target (a smart name, `"actor"` or an id) the way vanilla does, and set it back to `nil` when done. Don't take squads that carry the marker; `if se_squad.scripted_target then return end` is enough.
- The marker never resolves in vanilla's `get_script_target()`, so vanilla code (tasks included) sees a held squad as having no scripted target. Squads whose section gives them a vanilla target (`target_smart`, `target_random_smart`) never carry the marker, so vanilla still sees that target.
- Read the constant as `warfare and warfare.SQUAD_MARKER`. Values that start with `@` are an open convention: a mod holding squads the same way can write `"@<its name>"`, and `st:sub(2)` names the holder.
- A player order from the Warfare PDA takes a squad back from any mod.
- Removing Warfare from a running save leaves the marker on its squads. Vanilla ignores it, but mods following this convention will keep skipping those squads.

Optional, for mods that drive squads (`warfare_api.script`, add-only):

```lua
if warfare_api and warfare_api.register_controller then
    warfare_api.register_controller("my_mod", {
        controls = function(squad) return my_squads[squad.id] ~= nil end,  -- required, O(1)
        status   = function(squad, reveal) return { "Investigating a massacre" } end,
        release  = function(squad) return my_mod.drop(squad.id) end,
    })
end
```

- `controls(squad)`: your mod drives this squad right now, by any means. True makes Warfare leave the squad alone, so register if you steer squads without `scripted_target`.
- `status(squad, reveal)`: the PDA hover text while you drive the squad, a string or an array of lines. With `reveal = false`, give the action only, no target or location. Without it the hover says "Unknown activity".
- `release(squad)`: a player order from the Warfare PDA is taking the squad back. Stop driving it and stop restoring your target, or you will take it back.
- `warfare_api.is_held(squad)` tells you whether Warfare holds a squad, without comparing strings.
- `warfare_api.has_controller(name)` tells you whether a controller name is registered. Warfare ships an AlifePlus adapter under the name `"alifeplus"` and skips it when AlifePlus registers that name itself from its `on_game_start`.

Changelog:
Fixes after 1.5 version from discord:

- avoid the infinite spawns brought on by the newest gamma update by @notkc


