# Contributing to LibForever-1.0

LibForever-1.0 is the shared library behind our addons for WoW: Forever. Pull requests are welcome. This file is the
brief for you and for any AI agent working with you (`CLAUDE.md` loads it). How to use the library from an addon is in
the README; this file is about changing the library itself.

## Who a change reaches

- Seven addons embed the library: AutoFeed, BagWarden, BuffWarden, Campfire, Grudgekeeper, Guildhall and Skillwright.
  Each TOC loads its own set of files: Grudgekeeper only the core, `Maps.lua` and `Windows.lua`, the others most of
  them.
- **The newest copy wins.** Every addon ships its own copy, and through LibStub the copy with the highest version runs
  for all of them in a player's game, including addons that were never tested against it. A change shipped in one
  addon is a change to all seven as soon as a player has that addon installed.
- So a change is safe only when an addon written against an older copy still works.

## How we work together

- Contributors open pull requests against `main`. **Only the owner pushes to `main` and pushes tags.** A tag publishes
  nothing by itself, but each addon builds against the tag its `.pkgmeta` names (`tag: v1.2.0`), so a moved or
  rewritten tag changes what seven addons ship.
- Start from the newest `main`, and check again before you hand anything over: `git fetch` and compare with
  `origin/main`.
- One change per pull request. A library change is never in the same commit as an addon change.
- Say what you checked in the game and what you did not. "Not tested in game" is a fine sentence; a guess presented as
  a result is not.
- Before a merge we run a private suite over every addon that embeds the library: every file loaded in a real Lua
  runtime, a scan for locals called before they are defined, a house-rules audit, and the comms run against the real
  AceComm-3.0 and ChatThrottleLib. A pull request can come back with a failing check. Load what you change in Lua 5.1
  yourself: it is the game's Lua.
- "The owner" means the repository's owner. They write Norwegian; code, comments and pull requests are in English,
  and their words are quoted as they wrote them.

## Before you claim anything

Every claim carries three lines: **Claim** (one sentence), **How I know** (`file:line`, a test name, a measurement, or
"the owner said so"; when it is a search, paste the search), and **Not checked** (the step between the evidence and
the claim that you did not walk). The third line is never "nothing".

- Verify the thing you depend on, not the nearest thing to it: the API docs are not the game, and the working tree is
  not the copy the game loaded. With several copies of the library installed, ask which one LibStub picked before you
  read a result as evidence about the code you just wrote.
- A green test you cannot explain is not a pass. Ask what the test would have to see to fail.

## Keeping it compatible

- **Never remove a function, an argument, a return value or a callback, and never change what one means.** Add new
  ones beside them. A module that goes keeps its entry points as no-ops, as `Launcher.lua` does.
- **Bump the version of what you changed**, or the change may never run: LibStub keeps the first copy it met of an
  equal version.
  - The core: `MINOR` in `LibForever-1.0.lua`.
  - A module: its own `VERSION` at the top of the file (`Windows.lua`, `Minimap.lua`, `Settings.lua`, `Welcome.lua`,
    `SelfTest.lua`, `Launcher.lua`).
- **Names have no realm since client build 71037**, and characters have surnames. The library remembers the realm it
  last saw for each character (`LIB.Realm`) for addons that still key players by "Name-Realm", and gives names without
  one (`LIB.Plain`, `LIB.PlainMe`) to addons that key by the name alone, as Grudgekeeper does. Keep both working, and
  never build a key ending in "-".
- `Maps.lua` is generated from the client's own data. Don't edit it by hand.
- The library has no saved variables of its own. What it remembers goes in the calling addon's saved table.

## The game

- **Forever runs the Mainline 12.1.5 API with Midnight's addon restrictions.** TOC interface `16001`. No Classic or
  retail fallbacks.
- **Addon messages are not chat.** Never hold them back during chat lockdown. Decide from what
  `C_ChatInfo.SendAddonMessage` returns, never from a check made beforehand. AceComm calls a chunk callback with
  `(message, bytesSoFar, totalBytes, didSend)`, and ChatThrottleLib's result code never reaches it (MINOR 22).
- **Secret values.** Check `issecretvalue` before comparing or storing, and treat a secret as unknown, never as missing.
- **Combat lockdown.** `HideUIPanel` does nothing from addon code in a fight, so every close path calls `:Hide()`.
  Never close Blizzard's Settings panel from addon code.
- **Never assign over a Blizzard function or frame script.** Use `hooksecurefunc` and `HookScript`.

## House rules

- **Everything from another player is data.** Text goes through `LIB.Sanitize`, numbers and enums are range-checked,
  what a peer can make us keep is capped, and every sender has a budget.
- **Quiet.** No chat line at login and no popups.
- **No real player's name anywhere**: code, comments, tests, the changelog. Use made-up ones (Kari, Edvard).
- **Lua 5.1.** A function holds at most 200 locals, and a `local function` must be defined above its first caller, or
  it is a nil global at runtime.
- When a script writes code, read the written line back: a `\n` that became a real line break loads as an "unfinished
  string". Keep each file's line endings as they are.
- Comments say why.

## Changelog and releases

- New lines go under `## Unreleased` at the top of `CHANGELOG.md`, led by "Fixed:" or "New:" and ending with the
  version they came in, for example "(MINOR 22)". A section that has been tagged is never edited.
- A release is the owner's: the Unreleased heading becomes the version, `main` is pushed and then the tag (`vX.Y.Z`).
  The library is tagged and pushed before any addon tag that needs it, and each addon's `.pkgmeta` then moves to the
  new tag.

## License

MIT. Your contribution is given under the same licence. See [LICENSE](LICENSE).
