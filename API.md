# API

An edit addon customizes Tainted from a separate addon, without changing Tainted's files. This page
lists what an edit addon may rely on: the stable surface. Everything else is internal and may change
without notice. [Tainted_Template](https://github.com/lua-wow/Tainted_Template) is a working example
to start from.

## Loading

-   Declare `## Dependencies: Tainted` in your TOC.
-   Your files run after all of Tainted's files and before `PLAYER_LOGIN`. Tainted builds its frames
    at `PLAYER_LOGIN`, one module at a time.
-   Tainted is the global `Tainted`.

```lua
local _, ns = ...
ns.E = _G.Tainted
```

## Versioning

`Tainted.version` is the `## Version` from
[`Tainted.toc`](https://github.com/lua-wow/Tainted/blob/master/Tainted.toc). There is no separate API
version:

-   major: very big changes;
-   minor: any change, including changes to this page;
-   patch: bug fixes only.

Every change to the stable surface gets a
[CHANGELOG](https://github.com/lua-wow/Tainted/blob/master/CHANGELOG.md) entry, even when players
see no difference.

## `Tainted`

-   `Tainted.version`: the version string, e.g. `"1.9.0"`.
-   `Tainted.db`: this character's runtime data (see [SavedVariables](#savedvariables)). It exists from
    Tainted's `ADDON_LOADED`, so your files can use it at file scope.
-   `Tainted.C`: the settings, `config/settings.lua` with the settings profile applied.
-   `Tainted.defaults`: a copy of `config/settings.lua` before the profile; colours are plain
    `{ r, g, b, a }` tables.
-   `Tainted.profile`: the name of the active settings profile.
-   `Tainted.characterKey`: `"Name - Realm"`, or `"Name"` on Forever.
-   `Tainted:GetModule(name)`: a module, or `nil`. Modules: `ActionBars`, `Bags`, `Blizzard`, `Chat`,
    `DataTexts`, `Maps`, `Minimap`, `Tooltips`, `UnitFrames`.
-   `Tainted:AddCommand(command, handler, description)`: adds `/tainted <command>`. `handler(arg)` gets
    the rest of the line, trimmed, or `nil`. `description` is shown by `/tainted help`. Using an
    existing name replaces that command.

## Hooks

### Module `PostInit`

Tainted calls `module:PostInit()` right after the module's `Init` succeeds, at `PLAYER_LOGIN`. Define
it from your files:

```lua
local ActionBars = Tainted:GetModule("ActionBars")

function ActionBars:PostInit()
    -- the bars exist here
end
```

A module has one `PostInit`. If another edit addon may define it too, wrap the existing one instead
of replacing it.

### Unit frame constructors

The unit frame style looks up its constructors on the `UnitFrames` module each time it builds a
frame, so wrapping one works as a post-create hook. Wrap them from your files, before `PLAYER_LOGIN`:

```lua
local UnitFrames = Tainted:GetModule("UnitFrames")

local CreatePlayerFrame = UnitFrames.CreatePlayerFrame
function UnitFrames:CreatePlayerFrame(frame)
    CreatePlayerFrame(self, frame)
    -- customize the player frame
end
```

Constructors, each called as `UnitFrames:Create<Unit>Frame(frame)`: `CreatePlayerFrame`,
`CreateTargetFrame`, `CreateTargetTargetFrame`, `CreateFocusFrame`, `CreateFocusTargetFrame`,
`CreatePetFrame`, `CreatePartyFrame`, `CreateRaidFrame`, `CreateBossFrame`, `CreateArenaFrame`,
`CreateNameplateFrame`.

### Action bar 3 combat fade

Bar 3 fades out when you enter combat and back in when you leave it, through
`UpdateCombatFade(inCombat)` on the bar. Tainted looks it up on the frame each time, so replacing it
changes or drops the fade:

```lua
local ActionBars = Tainted:GetModule("ActionBars")

function ActionBars:PostInit()
    self.ActionBar3.UpdateCombatFade = function() end
end
```

## Frames

Created at `PLAYER_LOGIN`, when their module and unit are enabled.

-   Unit frames: `TaintedPlayer`, `TaintedTarget`, `TaintedTargetTarget`, `TaintedPet`,
    `TaintedFocus`, `TaintedFocusTarget`, `TaintedBoss1`…, `TaintedArena1`…
-   Group headers: `TaintedParty`, `TaintedRaid`, `TaintedRaid40`.
-   Action bars: `TaintedActionBar1` … `TaintedActionBar8`, `TaintedPetBar`, `TaintedStanceBar`. The
    same frames are fields of the `ActionBars` module: `ActionBar1` … `ActionBar8`, `PetBar`,
    `StanceBar`.
-   Ability buttons: `TaintedExtraAbilityHolder`, `TaintedZoneAbilityHolder`.
-   Chat panels: `TaintedChatLeft`, `TaintedChatRight`.
-   `TaintedExperienceBar` and `TaintedMinimapDataText`.

## Settings

Changing `Tainted.C` from your files works for settings that Tainted reads at `PLAYER_LOGIN` or later,
which is most of them, and wins over the settings profile. Change values, not whole tables: some
modules keep a reference to their settings table.

Some settings are read while Tainted's files load, before yours run. Only a settings profile can
change them:

-   Module switches: `auras.enabled`, `tooltips.enabled`, `maps.enabled`, `chat.history.enabled`,
    `blizzard.durability`, `blizzard.ghost`, `blizzard.mirrortimers`, `blizzard.swingtimer`,
    `blizzard.talkinghead`, `blizzard.uiwidgets`, `blizzard.wellrested`, `miscellaneous.threatbar`,
    `miscellaneous.mythic.autokeystone`, `miscellaneous.mythic.portals`.
-   `general.taintLog`, for the blocked-action messages.
-   `auras.size`, `auras.spacing`, `auras.rows` and `auras.columns` (Retail, Forever).
-   `unitframes.texture`, for the mirror timers, the Blizzard swing timer skin and the Well-Rested
    timer.
-   `unitframes.classpower.width`, `height` and `spacing`, for the Blizzard swing timer skin.
-   `miscellaneous.font` and `general.background.multiplier`, for the threat bar.

## SavedVariables

-   `Tainted.db` is this character's table in `TaintedDatabase`, which is `realm → character → data`.
    Keep your per-character state in `Tainted.db[<your addon folder name>]` and write nowhere else in
    `TaintedDatabase`.
-   Reserved keys: `installed`, `experience`, `money`, `keystone`, `vault`, `role`, `chat`, and any
    future Tainted key. Tainted's keys are lowercase words and never an addon folder name.
-   For account-wide state, declare your own `## SavedVariables`: Tainted has none for edit addons.
-   `/tainted reset` wipes this character's table in place, your subtable included, and
    `TaintedChatHistory`, then reloads the UI. It doesn't touch your own SavedVariables.
-   Don't write to `Tainted.db` on `PLAYER_LOGOUT`: the write would land after a reset's wipe and
    survive it.

```lua
local addon = ...
Tainted.db[addon] = Tainted.db[addon] or {}
```

### `TaintedSettings`

For options addons such as [Tainted_Options](https://github.com/lua-wow/Tainted_Options).

```lua
TaintedSettings = {
    profiles = { [name] = overrides },
    keys = { [characterKey] = name },
}
```

-   A profile has `Tainted.C`'s shape and only the values that differ from `config/settings.lua`.
    Colours are stored as `{ r, g, b, a }` (0–1).
-   Each character's own profile is named after its character key. Sharing a profile means assigning
    its name in `keys`. An unassigned character, or one assigned a missing profile, uses its own
    profile, or no overrides if that doesn't exist.
-   Tainted applies the profile once while it loads, leaf by leaf. Unknown keys and type mismatches
    are ignored. In lists, existing indices can be replaced but not added or removed. Frame references
    can't be overridden.
-   Write `TaintedSettings`, then call `ReloadUI()`. Build overrides from the saved profile plus your
    edits, never from `Tainted.C`.
-   `/tainted reset` clears this character's entry in `keys` and its own profile. Shared profiles are
    kept.

## Not covered

Anything not on this page is internal: other module methods and fields, other frames, client flags
and Tainted's oUF. Custom oUF tags aren't possible yet
([#11](https://github.com/lua-wow/Tainted/issues/11)).
