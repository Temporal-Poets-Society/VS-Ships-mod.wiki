# Testing

## Offline (`tests/HansaTests`, after a Release build)

| Group | What it checks | 7 November |
|---|---|---|
| `sea-bridge` | `Ships.dll` names nothing of Sea; without Sea it takes the contracts or vanilla's wind, the contract surface or calm water, and the hull owner; the bridge's references resolve against Sea's build; the hull record and the lid's outline | 21 checks, all ok |
| `sea-coast` | surf, current, pose and contract wind | all ok |
| `wave-trains` | `ShipMotion` through Ships' own trains type matches the earlier arithmetic bit for bit (7740 storm samples), through Sea's API, by hand and through a fake contract | all ok |
| `wave-sway` | ship response in storms: no excessive roll resonance, no yaw jitter, the drawn pitch and roll axes | 44 ok, 0 failed |

Run one group with `dotnet run -c Release -- <group>`.

**Server self-test `sea-contracts`** (`tools/run-sea-contracts.ps1`): Ships with the real Sea on an isolated dedicated server, on a mostly ocean world. At 421 open-sea places the contract readings equal Sea's typed API exactly, and a dry place registered through the contract is dry in Sea's own answer.

## In game, 7 November 2026

The game ran on an automated test bench: a separate data folder, driven by the AgentBridge test mod, in singleplayer with one client.

| Setup | Result |
|---|---|
| Ships with Sea | the bridge binds; she sails and is kept dry as before |
| Ships with Sea, bridge switched off (contracts only) | hull cut and deck dry through `seacontracts:hulls`; the wind panel shows Sea's wind (after the fix) |
| Ships without Sea | the no-wind-model warning in the log, in chat and on the wind panel |
| Frame rate aboard | about 60 fps (the cap) |

**Found and fixed by the test:** on the contracts alone the sails took vanilla's wind; they now take the sea's ([[Wind]]). The chat warning was lost during loading; it is now sent 5 seconds after the world is up.

## Not yet checked in game

- Multiplayer.
- Without Sea: sailing at length on vanilla's wind, the hold lids, the breathing and camera patches, and the rowing boat's lid.
- Another mod's surface (such as Rough Seas) providing the contracts.
