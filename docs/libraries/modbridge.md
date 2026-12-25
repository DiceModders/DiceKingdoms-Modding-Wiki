---
summary: ModBridge - one ordered list of every mod's lobby settings, presets, compatibility warnings, mod keys and civilizations on UiKit's screens; where a mod is listed and how to add a new bridge
---

# ModBridge

Connects [ModCore](modcore/index.md) (data, no screens) with [UiKit](uikit/index.md) (screens, no game logic). It has no API: install it and these appear, with nothing for a
mod author to call. Source and releases: [DiceKingdoms-ModBridge](https://github.com/DiceModders/DiceKingdoms-ModBridge).

- **Lobby settings**: one *Mods* list in the Settings box of the lobby screen, with one line per feature: its name, its on/off tick when it has one, and *Open* when it has
  more settings (ticks, drop-downs, numbers with - / + and *Default*, in their own window). Descriptions are tooltips. The host edits before the match, everybody else sees the
  host's values read-only, and the lines follow the lobby live. The list is sorted into [sections](#where-your-mod-is-listed).
- **Presets**: the first line opens a window where the host saves every lobby setting under a name, loads it again, or shares it as a code
  ([Presets](modcore/lobby.md#presets)).
- **Compatibility warnings**: `Core.Lobby.Compatibility.Warnings` are shown at the top of the list.
- **Civilizations**: every civilization added with `Core.Civilizations.Add` gets an entry in the Rules drop-down.
- **Mod keys**: every key added with `Core.Hotkeys.Add` ([Hotkeys](modcore/hotkeys.md)) gets a row in Settings > Input, one heading per mod. The button shows the key; click it and press the new key (Escape cancels). *Default* puts the mod's own key back.

So a mod that registers a rule needs no UI code at all:

```csharp
[BepInPlugin("author.my-mod", "My Mod", "1.0.0")]
[BepInDependency("DiceModders.ModCore")]
public class MyModPlugin : BasePlugin {
    public override void Load() {
        var storms = Core.Lobby.Rules.Toggle("author.my-mod.storms", "Storms", true,
                                             description: "Storms can sink ships.");   // ModBridge draws the row
        Core.Match.PhaseEntered += phase => { if (storms.Value && phase == MatchPhase.Disasters) MaybeStorm(); };
    }
}
```

A mod with a switch and a few settings puts them under its own heading, the switch first and with the heading's title. The list then shows one line with a tick and an
*Open* button, and the settings stay in their window:

```csharp
var tolls = Core.Lobby.Groups.Get("author.tolls", "Tolls");
var on    = Core.Lobby.Rules.Toggle("author.tolls.on", "Tolls", false, description: "Bridges cost gold to cross.").InGroup(tolls);   // the tick in the list
Core.Lobby.Rules.Number("author.tolls.price", "Price", 2, 1, 10, 1, visible: () => on.Live).InGroup(tolls);                           // in the window
Core.Lobby.Rules.Number("author.tolls.free", "Free crossings", 1, 0, 5, 1, visible: () => on.Live).InGroup(tolls);                    // in the window
```

*Open* can be clicked only while one of the window's rules is visible, so here it turns on when the host ticks *Tolls*.

A heading whose first rule is not a tick has no switch, and a mod with its own settings window can keep its rules out of the list:

```csharp
// no tick first: the list shows "Building limits" with an Open button, the numbers are in the window
var limits = Core.Lobby.Groups.Get("author.limits", "Building limits");
Core.Lobby.Rules.Number("author.limits.FARM", "Farm", 0, 0, 50, 1).InGroup(limits);
Core.Lobby.Rules.Number("author.limits.HOUSE", "House", 0, 0, 50, 1).InGroup(limits);

// no line in the list: the mod's own window edits it
var wheel = Core.Lobby.Rules.Toggle("author.wheel.on", "Wheel", false).InOwnWindow();
window.Body.Toggle(wheel.Title, wheel.Live, v => wheel.TrySet(v));
```

A rule marked with `InOwnWindow()` still works and is sent to everybody; only its line is gone. In your own window only the host's `TrySet` is accepted, so show the
others the host's `Live` value read-only and update it on the rule's `Changed`.

## Where your mod is listed

The list has five sections: *World*, *Buildings*, *Extra gameplay*, *Match* and *Other*. Your mod picks one with a constant from ModCore's `LobbySections`; without a choice
it is listed under *Other*.

```csharp
var tolls = Core.Lobby.Groups.Get("author.tolls", "Tolls");
tolls.Section = LobbySections.Gameplay;                                                  // a heading with all its rules

Core.Lobby.Rules.Toggle("author.fog", "Fog", false).InSection(LobbySections.World);      // a rule without a heading

ui.Native.Settings.AddBlock(new SettingsBlockSpec {                                      // rows you draw yourself with UiKit
    Id = "author.my-mod.lobby", Page = SettingsPage.Lobby, Section = LobbySections.Match,
    Build = block => block.AddButton("My settings", "Open", OpenMyWindow),
});
```

| `LobbySections` | For |
|---|---|
| `World` | The islands and the game's own numbers |
| `Buildings` | What and how much may be built |
| `Gameplay` | New things to do in a match |
| `Match` | How the match runs: its speed, who sees what |
| `Other` | Everything else (also a section name ModBridge does not know) |

- For a rule under a heading set the heading's `Section`, not the rule's.
- Inside a section, headings are sorted by the `order` you gave to `Groups.Get`.
- A mod's only tick without a heading is a line of its own. Several rules without a heading share one line with the mod's name and an *Open* button.
- A UiKit block with one row becomes one line. With several rows it keeps them under its own title.
- The tooltip of a heading's line comes from your texts file: `group.<key>.description` ([Texts](modcore/texts.md)).

Mods that use ModCore do not depend on ModBridge: without it their rules still work (with their defaults, or the host's value set by another tool); there are just no rows.
List it as an optional dependency, or required if your mod is useless without the screens.

## Adding a bridge

When a new ModCore feature needs a screen, the screen goes into ModBridge so that ModCore and UiKit stay independent: one file per screen with an `Install(UiScope scope)`
method that reads `Core.*`, draws with the scope's handles and subscribes to ModCore's events to update them, called from `WhenReady`.

```csharp
internal static class KillCounterScreen {
    public static void Install(UiScope scope) {
        var column = scope.Native.Scoreboard.AddColumn("modbridge.kills", "Kills");
        Core.Match.PhaseSynced += _ => {
            foreach (var p in Core.Players.All)
                if (p.Island != null) column?.SetValue(p.Island, CountKills(p).ToString());
        };
        Core.Match.Ended += () => column?.ClearValues();
    }
}

// Plugin.Load():  scope.WhenReady(s => { LobbyRulesScreen.Install(s); CivilizationEntries.Install(s); KillCounterScreen.Install(s); });
```
