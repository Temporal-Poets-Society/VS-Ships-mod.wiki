# For mod authors

## What Ships reads and writes

Ships uses the [open sea contracts](https://github.com/Temporal-Poets-Society/VS-Sea-mod/wiki/Open-sea-contracts) whenever Sea's bridge isn't loaded. A mod that provides these roles gets Ships' caravel on its water without either mod referencing the other.

| Role | Member | What Ships does with it |
|---|---|---|
| `seacontracts:surface` | `trains`, `seconds` | the waves `ShipMotion` integrates over the hull (up to 24 trains) |
| | `height` | near a beach: the drawn surf, as a plane fitted under the hull |
| | `pose` | used when a surface owner gives no trains |
| `seacontracts:seastate` | `at` | the sea state for the chart chalk, and the wind when there is no weather owner |
| | `shelter`, `surf`, `current`, `lee` | shelter of the waves, coastal water, drift with the current |
| `seacontracts:weather` | `wind` | the sails' wind, m/s |
| `seacontracts:hulls` | `register`, `registerDry` | each hull as a record, checked every 2 s; dry places on both sides |

Hull records: Ships sends the detailed record (163 values: footprint, slopes, flooding, 16-station profile, calm level, inset, rake, and the dry outline in 4 levels × 32 stations) to an owner that publishes `recordLength` of at least that, as Sea does. Any other owner gets the plain record. For the index table, see section 8 of [the spec](https://github.com/Temporal-Poets-Society/VS-Sea-mod/blob/main/docs/open-sea-contracts.md).

## Development switch: contracts only

`VintagestoryData/ModConfig/ships-dev.json`:

```json
{ "SeaBridge": false }
```

With this, Ships ignores an installed Sea's typed API and reads Sea through the open contracts only, as another mod's boat would. It logs one warning that the switch is on. Leave the file out in normal play.

## The bridge

- `sea-bridge/` builds `ShipsSea.dll`, which references Sea and Ships. It ships in the package as `native/ShipsSea.dll`, because the game's mod loader leaves a mod's `native/` folder alone.
- `SeaBridgeLoader` (in `HansaMod.Start`, order 0.2, after Sea's own Start) looks for the mod `sea` at version 0.6.0-pre.1 or newer, loads the bridge with `Assembly.LoadFrom`, and binds it per side.
- Ships' own types (`Wind`, `Beaufort`, `WindCompass`, `HullWaterClip`) match Sea's field for field, and the bridge copies between them.

Build against a Sea checkout's Release DLL:

```
dotnet build -c Release -p:SeaRoot="<Sea checkout>"
```
