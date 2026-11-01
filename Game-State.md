The app keeps track of a lot already. Show any of it in module.xml with `{Binding Game.Name}`, or read it in the
script as `game.Name`, without handling any events yourself.

```xml
<TextBlock Text="{Binding Game.StarSystem}"/>
<ProgressBar Style="{StaticResource Bar}" Value="{Binding Game.HullPercent, Mode=OneWay}" Maximum="100"/>
```

```js
on("tick", () => set("rich", game.Credits > 1e9));
```

| Area | Names |
|---|---|
| Commander | `Commander` · `Credits` · `CreditsText` · `CreditsShort` · `LegalState` · `GameMode` |
| Ship | `Ship` · `ShipName` · `Fuel` · `FuelPercent` · `FuelText` · `FuelCapacity` · `HullPercent` · `HullText` · `Cargo` · `CargoCapacity` · `CargoText` · `JumpRange` · `Limpets` |
| Power and controls | `PipSys` · `PipEng` · `PipWep` · `FireGroup` · `SelectedWeapon` |
| Flags (true / false) | `Docked` · `Landed` · `LandingGear` · `ShieldsUp` · `Supercruise` · `Hardpoints` · `CargoScoop` · `SilentRunning` · `ScoopingFuel` · `MassLocked` · `FsdCharging` · `LowFuel` · `Overheating` · `InDanger` · `BeingInterdicted` · `InSrv` · `InFighter` · `OnFoot` |
| Shields | `ShieldsText` (UP / DOWN) · `ShieldsDetail` ("down 0:42") · `ShieldDrops` |
| Where | `FlightMode` · `StarSystem` · `Station` · `LandingPad` · `Body` · `Economy` · `Security` · `Allegiance` · `Population` · `StarClass` · `Scoopable` |
| Route | `NextTarget` · `JumpsRemaining` · `RouteDestination` |
| On a planet / on foot | `GroundSpeed` · `VerticalSpeed` · `Altitude` · `Heading` · `Oxygen` · `Health` · `Temperature` · `Gravity` |
| Session | `ClockText` · `SessionTimeText` · `SessionJumps` · `SessionDistance` · `SessionBounties` · `SessionKills` · `SessionBodiesScanned` · `SessionExplorationValue` · `SessionIncome` · `SessionProfitText` · `MissionsActive` |
| Target | `HasTarget` · `TargetShip` · `TargetPilot` · `TargetRank` · `TargetLegal` · `TargetFaction` · `TargetBounty` · `TargetShield` · `TargetHull` |

Names ending in `Text` are ready to show ("1,234,567 cr"); the plain ones are numbers you can calculate with.

## Lists the app keeps

These fill themselves: use one as an `ItemsControl`'s `ItemsSource`, or read it in a script as `game.…`.

| List | Each item has |
|---|---|
| `Game.RecentSystems` | `System`, `DistanceText`, `TimeText` |
| `Game.RecentStations` | `Station`, `System`, `Type`, `TimeText` |
| `Game.Route` | `Name`, `ClassText`, `Note` |
| `Game.CargoItems` | `Name`, `Count` |
| `Game.Missions` | `Title`, `DestinationText`, `RewardText`, `ExpiryText` |
| `Game.SystemBodies` | `Name`, `Type`, `ValueText` |
| `Game.Refined` | `Name`, `Tons`, `RateText` |
| `Game.ProspectMaterials` | `Name`, `Text` |
| `Game.Ranks` | `Category`, `Rank`, `ProgressText` |
| `Game.Feed` | `TimeText`, `Icon`, `Text` (the Ship's Log) |

```xml
<ItemsControl ItemsSource="{Binding Game.RecentSystems}">
    <ItemsControl.ItemTemplate>
        <DataTemplate>
            <DockPanel>
                <TextBlock DockPanel.Dock="Right" Text="{Binding DistanceText}" Foreground="{StaticResource HudDim}"/>
                <TextBlock Text="{Binding System}"/>
            </DockPanel>
        </DataTemplate>
    </ItemsControl.ItemTemplate>
</ItemsControl>
```

In a script, read them by index: `const n = game.CargoItems.length; for (let i = 0; i < n; i++) { const c = game.CargoItems[i]; … }`.
