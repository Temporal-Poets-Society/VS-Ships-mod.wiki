# With and without Sea

Vintage Story 1.22 has no optional mod dependencies, and an assembly that names Sea's types cannot load without Sea's DLL. So `Ships.dll` has no reference to Sea at all. Everything typed against Sea lives in a small bridge, `native/ShipsSea.dll`, inside Ships' package. Ships loads the bridge only when Sea 0.6.0-pre.1 or newer is installed.

All screenshots were taken on 7 November 2026 in a storm (force 8 or more) on an automated test bench.

## 1. With Sea (the bridge)

![The caravel from above in a storm, through Sea's typed API: deck and hold dry, no water drawn inside the hull](images/caravel-sea-api.jpg)

Ships binds to Sea's typed API through the bridge. She rides Sea's waves, sails in Sea's wind (or Earth's, through Sea), and Sea's water shader cuts the sea out of her hull every frame, following her pitch, roll and flooding.

## 2. Through the open sea contracts only

![The same caravel when Ships reads Sea only through the contracts: the hull is cut the same way](images/caravel-contracts-only.jpg)

This is how another mod's boat would see Sea. Ships reads the waves from `seacontracts:surface`, the sea state and wind from `seacontracts:seastate`, and registers its hulls with `seacontracts:hulls` as detailed records. Both pictures show the same dry deck and hold.

![The wind panel on the contracts: Sea's wind, force 8 from the north-west](images/wind-panel-contracts.jpg)

The wind panel shows Sea's wind (force 8 from the north-west), read from `seastate.at`. The first in-game test showed vanilla's wind here instead; that was fixed (see [[Wind]]).

To try this mode with Sea installed, use the development switch described in [[For mod authors|For-mod-authors]].

## 3. Without Sea

- **Wind:** from a `seacontracts:weather` provider, else a sea provider's wind, else vanilla's with a warning (see [[Wind]]).
- **Waves:** from a `seacontracts:surface` provider, else calm water: she floats level.
- **Water in her hull:** if some mod provides `seacontracts:hulls`, Ships registers her hulls there. Otherwise Ships keeps the hold dry itself: no drowning or underwater fog in it, and a depth-only lid hides the water surface seen from above, as vanilla's boats do. From below the still-water level the water surface still shows overhead, because a lid is not a cut.

![The wind panel without Sea: an orange line warns that vanilla's wind blows only east or west](images/wind-panel-no-sea.jpg)

![Chat without Sea: Ships warns that no wind model is installed](images/chat-warning-no-sea.jpg)
