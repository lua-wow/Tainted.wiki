# Tainted

**Tainted** is a minimalistic user interface replacement for World of Warcraft, heavily inspired by
[Tukui](https://www.tukui.org) and built on [oUF](https://github.com/oUF-wow/oUF). One addon folder
serves every supported client and looks the same on all of them.

> Tainted is being revived after a long break. Many modules still need in-game verification, and
> **your bug reports are very welcome**. See
> [known limitations](https://github.com/lua-wow/Tainted/blob/master/docs/limitations.md) and
> [unverified features](https://github.com/lua-wow/Tainted/blob/master/docs/unverified.md).

## Supported clients

-   Retail (Midnight)
-   Classic Forever
-   Classic Era
-   Classic TBC
-   Classic WotLK (Titan)
-   Classic MoP

Cataclysm is not supported.

## Features

-   Unit frames for player, target, target of target, pet, focus, party, raid, boss and arena, with
    class resources, castbars and auras; nameplates
-   Action bars, player auras, tooltips and a single bag window (and a bank window on Classic)
-   Square minimap with datatexts, styled world map and chat
-   Quality of life: auto repair, auto sell junk, auto screenshots, interrupt announcements and a threat bar

Some features depend on the client. The [README](https://github.com/lua-wow/Tainted#modules) has the
full table.

## Installation

1.  Back up your `Interface` and `WTF` folders.
2.  Download the latest release zip from [GitHub Releases](https://github.com/lua-wow/Tainted/releases).
3.  Copy the `Tainted` folder into your client's `Interface/AddOns` folder, e.g.
    `World of Warcraft/_retail_/Interface/AddOns`.
4.  Launch the game.

On a character's first login, Tainted resets its chat windows and sets the UI scale and some game options.

## Commands

-   `/tainted` or `/tainted help`: list all commands.
-   `/tainted healer`: set the healer role; raid frames move to the centre (groups of up to 20).
-   `/tainted tank` or `/tainted dps`: set the tank or damage role; raid frames stay above the chat.
-   `/tainted auto`: clear the manual role and use the detected one.
-   `/tainted spell <spellID|name>`: print a spell's name, ID and whether you know it.
-   `/tainted items`: list equipped gear, bag gear, quest items and, with the bank open, bank items
    with their itemID.
-   `/tainted test [boss|arena]`: show test unit frames using your character (default `boss`).
-   `/tainted reset`: factory reset this character and reload the UI (see [Settings](#settings)).
-   `/rl`: reload the UI.

Your role is detected from your specialization (talent points on Era, TBC and WotLK). The role
commands override it for that character.

## Minimap

-   `Right-Click`: open the tracking menu (on clients that have one).
-   `Middle-Click`: open the expansion landing page (Retail and Forever, when it is available).

## Datatexts

-   `Gold`: `Click` toggles the bags; `Shift-Click` shows the bag slots when Tainted bags are disabled
    (Retail and Forever).
-   `Micro Menu`: `Click` shows the micro menu bar and the game menu.
-   `Character`: `Click` opens the character frame.
-   `Time`: `Click` opens the calendar (where it exists); `Right-Click` opens the time manager.
-   `Coords`: `Click` opens the world map; `Shift-Click` prints map IDs.
-   `Guild`: `Click` opens the guild frame.
-   `Friends`: `Click` opens the friends list.
-   `Specialization`: `Click` opens the talents; `Right-Click` cycles the loot specialization, or swaps
    the talent group (dual spec) on clients without specializations.
-   `System`: `Ctrl-Click` or `Alt-Click` frees addon memory.
-   `Voice Chat`: `Click` opens the chat channels.

Some datatexts show extra information while you hold `Shift`.

## Settings

Tainted has no in-game configuration: its settings are defined in
[`config/settings.lua`](https://github.com/lua-wow/Tainted/blob/master/config/settings.lua). To change
them in game, install [Tainted_Options](https://github.com/lua-wow/Tainted_Options) and type
`/tainted config`. Your changes are saved as a settings profile and the UI reloads. Tainted applies
the profile even when Tainted_Options is disabled.

`/tainted reset` clears this character's data, the chat history, and this character's own settings
profile and profile assignment. Shared profiles are kept.

## Customizing by code

An edit addon customizes Tainted from a separate addon, without changing Tainted's files. Start from
[Tainted_Template](https://github.com/lua-wow/Tainted_Template), and see the [API](API) page for what
an edit addon may rely on.

## Reporting bugs

Open an [issue](https://github.com/lua-wow/Tainted/issues/new/choose) and include:

-   Which game client you play
-   Your Tainted version
-   Class and specialization
-   What you did, what you expected and what happened
-   The full Lua error text, if there is one (`/console scriptErrors 1` shows errors)
