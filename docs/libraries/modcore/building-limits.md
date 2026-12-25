---
summary: ModCore building limits - how many buildings of one kind an island may have, suggested by the mod that adds the building, changeable by the host through a lobby mod, limits that depend on the island, checked the same way on every computer
---

# Building limits

`Core.Buildings` keeps every island to a number of buildings of one kind. The mod that adds a building suggests its limit, a lobby mod can let the host change
the numbers, and ModCore checks them inside the game's own build checks, so every computer refuses the same building. 0 means no limit, the default of every
building. An upgraded building (the upgraded Guard Tower) counts with its base building, and only standing buildings count (ruins do not).

## Suggest a limit for your building

Call it in your plugin's `Load()`, for a building your mod adds. From then on an island can have at most that many, whether or not a lobby mod is
installed.

```csharp
public override void Load() {
    var rule = Core.Lobby.Rules.Toggle("author.forge.on", "Forge", false);   // turns your building on
    MyBuilding.Install();
    Core.Buildings.SuggestLimit(MyBuilding.Name, 1, rule);   // 1 per island while on
}
```

With the rule, the limit is used only while that rule is on for everybody (ModCore uses a rule only when every player has its mod), so every computer
keeps to the same limit. Without one (`SuggestLimit(type, n)`) it always applies. Limit only your own buildings: a player without your mod would not keep to
a limit on one of the game's buildings, and the computers would disagree.

The building at its limit is greyed out in the build bar and its tooltip says how many the island has of how many it may have. A lobby mod that lets the host
change the limits ([below](#let-the-host-change-the-limits)) reads the suggestion with `Core.Buildings.SuggestedLimit(type)` and uses it as the default of its number.

## Let the host change the limits

A mod that holds the host's numbers gives ModCore a function from a base building to its limit. `null` keeps the suggested limit.

```csharp
var heading = Core.Lobby.Groups.Get("author.limits", "Building limits");
int farmDefault = Core.Buildings.SuggestedLimit(BuildingTypeName.FARM);
var farms = Core.Lobby.Rules.Number("author.limits.FARM", "Farm", farmDefault, 0, 50, 1).InGroup(heading);

Core.Buildings.SetLimits("My limits", type => type == BuildingTypeName.FARM ? farms.Value : null);
```

The answer must be the same on every computer during the match: a lobby rule's `Value` is (it is frozen when the match starts). Use the suggested limit as the
rule's default. Then a host who changes nothing gives the same limits as a player without your mod, and ModCore requires your mod from everybody only once a number
differs from its default ([Lobby and rules](lobby.md)). The function is asked with base buildings only. There is one source: a second `SetLimits` replaces the first.

## Limits that depend on the island

A limit can follow something the island's player did, for example a technology. The function gets the island and a base building; 0 means no limit.

```csharp
Core.Buildings.AddIslandLimits("My limits",
    (island, type) => type == BuildingTypeName.SORCERER_TOWER && HasLearnt(island, TechnologyName.RITUALS) ? 3 : 0);
```

It is combined with the other limits, and the strictest one wins. It must give the same answer on every computer at the same step, so read only synced game state (the
island's buildings and learnt technologies) and frozen lobby rule values. There is one function per name: the same name again replaces it, `null` removes it.

With a third function your mod can own buildings. For those only the island limits count, and the host's number and the suggested limit are ignored. A lobby mod can then
show its own number [locked](lobby.md#locked-rules).

```csharp
Core.Buildings.AddIslandLimits("My limits", LimitFor, type => pairs.Has(type));   // these buildings follow only my limits
string owner = Core.Buildings.OwnerOf(BuildingTypeName.SORCERER_TOWER);           // "My limits", or null
```

## Read the limits

```csharp
int here  = Core.Buildings.LimitOn(island, BuildingTypeName.GUARD_TOWER);   // the limit checked on this island; 0 = none
int limit = Core.Buildings.LimitOf(BuildingTypeName.GUARD_TOWER_UP);    // the same for every island (the Guard Tower's), without island limits
int count = Core.Buildings.CountOn(island, BuildingTypeName.GUARD_TOWER);   // plain and upgraded ones
bool full = here > 0 && count >= here;
var baseType = Core.Buildings.BaseOf(BuildingTypeName.GUARD_TOWER_UP);  // GUARD_TOWER
```

`BaseOf` comes from the game's `ReplaceBuildings` technologies (`baseBuildingType` is replaced by `upgradedBuildingType`), so it knows the upgrades once the game's
data is loaded.

## How it is checked

ModCore patches these game functions when the first mod calls `SuggestLimit`, `SetLimits` or `AddIslandLimits`; without one the game is unchanged.

- **`BuildData.CanBuildType`** (postfix): the check that counts. The game runs it in `DoAction` when a planned building is placed
  ([Build phase](../../game-architecture/build-phase.md#checks-and-effects)), on every computer at the same step and with the buildings placed earlier in the phase
  already on the island, so all computers refuse the same one. Computer players' buildings go through it too.
- **`BuildData.PlaceBuildingBulk`** (prefix): walls come in groups of ten and the game checks the type once per group, so a group that would go over the limit is
  refused when it is planned.
- **`AIPlay.AssertAction`** (prefix): a computer player puts walls around some buildings without asking first, and a refused action ends its build turn with an
  exception. A ring of walls refused by the limit is left out instead, and the building stays.
- **`Satanism`'s iterator** (`MoveNext`, postfix): this disaster turns a house into a Sorcerer Tower without the build check. If the island then has more Sorcerer Towers than
  its limit, random ones burn down until the limit is met. The towers are sorted by position and drawn from the disaster's own random state, so every computer burns the same ones.
- **`BuildInterface.RefreshBuildingButtons`** (prefix and postfix): a building at its limit is greyed out (`buildingButtons[i].button.Interactable = false`).
- **`BuildData.CanAfford`** (postfix): false at the limit, so placing with Shift held stops there and a computer player picks another building. It is left alone while the build bar is redrawn: there a false
  result would make the tooltip list missing resources ([Interface behaviour](../../game-architecture/interface.md#build-bar-buttons)).
- **`BuildData.CanAffordBulk`** (postfix): the wall placer turns red when the dragged walls would go over.
- **`BuildInterface.TooltipText`** (postfix): adds "On this island: n of m" in the game's language.

The screen counts the buildings once per island and frame (the wall placer asks every frame); the check in `CanBuildType` counts afresh every time.
