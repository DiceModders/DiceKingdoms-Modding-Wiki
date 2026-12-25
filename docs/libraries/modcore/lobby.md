---
summary: ModCore lobby API - members and host, lobby rules the host sets for everybody (frozen at match start), rule groups and sections, locked rules, presets, the version and compatibility check
---

# Lobby and rules

## The lobby

`Core.Lobby` tells you whether the player is in a Steam lobby, who is in it and who hosts it. `Changed` fires when somebody joins, leaves or is kicked, or the host changes.
AI players are not Steam members; list them with [`Core.Players`](match-and-players.md).

```csharp
if (Core.Lobby.InLobby && Core.Lobby.IsHost) Log.LogInfo("I am the host");

foreach (LobbyMember m in Core.Lobby.Members)
    Log.LogInfo($"{m.Name} id={m.SteamId} host={m.IsHost} me={m.IsLocal}");

Core.Lobby.Changed += () => RefreshMyWindow();
```

| Member | Meaning |
|---|---|
| `InLobby`, `IsHost` | In a Steam lobby; the local player owns it |
| `Members` | `SteamId`, `Name`, `IsHost`, `IsLocal`, `IsConnected` |
| `LocalSteamId`, `Current` | The local Steam id; the raw `Steamworks.Data.Lobby?` |
| `Changed` | Joined / left, member joined / left / kicked, owner changed |

## Lobby rules

A rule is a setting the host edits before the match. Its value lives in the Steam lobby data, so everybody reads the same value, and it is **frozen for the match** from the moment the islands start to spawn (a little before `Match.Started`).
Outside a Steam lobby (a local game) the player sets it for himself. Always read `Value` in gameplay code.

```csharp
var meteors = Core.Lobby.Rules.Toggle("author.my-mod.meteors", "Meteors", defaultValue: true,
                                      description: "Disasters hit the islands.");
var speed   = Core.Lobby.Rules.Number("author.my-mod.speed", "Speed", defaultValue: 1, min: 1, max: 5, step: 1);

meteors.Changed += on => Log.LogInfo("meteors: " + on);   // on every machine
if (meteors.Value) SpawnMeteor();                          // host's value, frozen during the match
```

| Member of `LobbyRule<T>` | Meaning |
|---|---|
| `Value` | What to play with: host's value in a lobby, the local value outside one, a frozen copy during a match |
| `Live` | The lobby's value ignoring the freeze (what a settings screen shows) |
| `Editable` | The local player may change it now (host before the match, or a local game) |
| `TrySet(value)` | Change it; false when not allowed |
| `Visible` | Your `visible:` callback; screens hide invisible rules (the value still applies) |
| `IsNonDefault` | Changed from the default (this triggers compatibility warnings) |
| `AffectsSimulation` | `false` for purely visual rules: they never cause a warning |
| `Group` / `InGroup(group)` | The heading it is listed under (below) |
| `Section` / `InSection(section)` | The part of the lobby screen a rule without a heading asks for (below) |
| `InOwnWindow()` | Your own window shows this rule: lobby screens leave it out |
| `LockedWhen(note)` / `LockNote` | Another setting decides this rule now: screens show it locked with the note (below) |

Prefix keys with your mod id; registering a key twice returns the same rule. `Core.Lobby.Rules.All` lists every rule with the mod that registered it, `Registered` fires for new ones. `Core.Lobby.Rules.Fixed` is true while the values are frozen for a match; a rule that changes the islands (read in `IslandGrid.Awake`) should act only then, so menu and editor islands stay normal.

## Rule groups (per civilization)

A lobby screen with many rules can show headings and open one at a time. Every civilization has a heading (`ForCivilization`, created automatically for added civilizations);
a mod can make its own. Rules without a group belong to the general part. A tech tree replacement for a built-in civilization is put under that civilization automatically.

```csharp
var civ = Core.Civilizations.Add("author.my-civ", "My Civ", () => myTree, skinsLike: 2);

Core.Lobby.Rules.Toggle("author.my-civ.archers", "Long-range archers", false)
    .InGroup(Core.Lobby.Groups.ForCivilization(civ.Id));

var events = Core.Lobby.Groups.Get("author.events", "Random events", order: 600);
Core.Lobby.Rules.Toggle("author.events.storms", "Storms", true).InGroup(events);
```

A screen reads the groups and their rules; `Changed` fires when a group appears or a rule moves.

```csharp
foreach (LobbyGroup g in Core.Lobby.Groups.All) {          // sorted: built-in civilizations, mod civilizations, mod groups
    DrawHeading(g.Title, collapsed: g.StartsCollapsed);
    foreach (ILobbyRule r in g.Rules) if (r.Visible) DrawRow(r);
}
Core.Lobby.Groups.Changed += RebuildList;
```

Register a group's on/off switch first and give it the heading's title: [ModBridge](../modbridge.md) shows it as the tick on the heading's line, and the other rules in the
heading's own window.

A heading or a rule can also ask for a part of the lobby screen. It is a hint: a screen that does not know the name lists it under `Other`.

```csharp
events.Section = LobbySections.Gameplay;                                               // World, Buildings, Gameplay, Match, Other
Core.Lobby.Rules.Toggle("author.fog", "Fog", false).InSection(LobbySections.World);    // a rule without a heading
```

What each section is for: [Where your mod is listed](../modbridge.md#where-your-mod-is-listed).

## Locked rules

When another setting decides what your rule would, say so instead of letting the host change a number that does nothing. The callback returns the note to show, or `null`
while the rule is free.

```csharp
farms.LockedWhen(() => Core.Buildings.OwnerOf(BuildingTypeName.FARM) is string owner ? "Set by " + owner : null);
```

This only changes how screens show the rule. Its value is still synced and frozen, so your code must ignore it while the other setting decides.

## Presets

`Core.Lobby.Presets` saves every lobby rule together with the game's own match settings (timer, multi meteor, teams, wonder victory). Your rules are included without any
code. [ModBridge](../modbridge.md) has the window for it.

```csharp
Core.Lobby.Presets.Save("Big islands");              // BepInEx\config\DiceModders.Presets\Big islands.txt
Core.Lobby.Presets.Load("Big islands");              // the host, before the match
string code = Core.Lobby.Presets.Export();           // everybody: the settings of this lobby as a short code
int applied = Core.Lobby.Presets.Import(code);       // the host, before the match; -1 when not allowed or not a code
```

- Unknown keys are ignored and missing ones stay as they are, so a preset still loads when the players have other mods than the one who made it.
- Values are read like the lobby data, so a number outside your `min` and `max` is moved to the nearest allowed one.
- The settings of the last match the player hosted come back once when he opens a new lobby (`Presets.RestoreLast`, on by default).

The code is `DKP1:` followed by Base64 of the raw DEFLATE of UTF-8 text, one `key=value` line per setting, sorted by key.

## Version and compatibility check

Every player publishes the rules and civilizations he has, each with its mod's version. A gameplay change (a rule, a tech tree, unit or building values, a civilization) is
used only when every member has the **same version** of that mod, so different versions cannot desync. The warnings name the problem:

```csharp
foreach (string line in Core.Lobby.Compatibility.Warnings)
    Log.LogWarning(line);   // "Alice has My Mod 1.0.0, the host has 1.1.0: this rule will be off for everyone in the match." / "Bob does not have My Mod, this rule will be off for everyone in the match."
bool ok = Core.Lobby.Compatibility.IsCompatible;
```

**Builds.** Each mod that changes the simulation also publishes a fingerprint of its DLL. Same version but a different file (changed code, or a Debug build) gives a warning such as "Alice has a different build of My Mod 1.0.0: if the match desyncs, use the same files."; the match still uses the mod. To give everybody who builds the same code the same file, build reproducibly:

```xml
<PropertyGroup>
  <Deterministic>true</Deterministic>
  <PathMap>$(MSBuildProjectDirectory)\=/_/</PathMap>
  <IncludeSourceRevisionInInformationalVersion>false</IncludeSourceRevisionInInformationalVersion>
  <EnableSourceLink>false</EnableSourceLink>
  <EmbedUntrackedSources>false</EmbedUntrackedSources>
</PropertyGroup>
```

Without these the DLL contains the build folder, the git commit and copies of generated files, so two people building the same code get different files. Data that changes what is simulated (a tech tree, values) belongs inside the DLL (an embedded resource), not in a loose file next to it, or the fingerprint does not cover it.

**The host decides.** When the rules are fixed for a match, the host writes the values it uses into the lobby data (`modcore.decision`, cleared when the match ends). A client that fixes its rules later uses the host's values, so a late lobby update or a rejoin after a member without the mod left cannot give it other values (for a grid size that would mean islands of another size). Before the host's values have arrived every computer decides by itself from the same lobby data.

ModCore is desync protection, not anticheat: it warns before the match and falls back to the game's own values. During a match the host refuses a player who joins (or rejoins) without every rule the match uses, in the same version, through the network layer's own connection approval; the others keep playing.

## Choices and text rules

`Rules.Choice` is one value out of a few named ones; ModBridge shows the game's own drop-down. Use it instead of several toggles that exclude each other.

```csharp
var castle = Core.Lobby.Rules.Choice("author.my-mod.castle", "Castle hits", 0, new[] { "Game rule", "Any meteor", "Never" });
if (castle.Value == 2) ProtectCastles();
```

`Rules.Text` carries a text value, for data your own window edits (for example many changed numbers in one compact string). It is synced, frozen at match start and checked like every rule, but ModBridge draws no row for it. Steam keeps up to about 8 KB per value.

```csharp
var values = Core.Lobby.Rules.Text("author.my-mod.values", "My values", "", visible: () => false);
values.Changed += text => Apply(Parse(text));   // every player, whenever the host changes it
if (values.Editable) values.TrySet("archer.range=8;castle.health=400");   // host, before the match
```
