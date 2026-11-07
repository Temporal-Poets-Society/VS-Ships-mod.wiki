# Wind

Ships takes the sails' wind from the first of these that exists:

1. **Sea's typed API** (through the bridge), when Sea is installed. Sea's wind is Earth's on an Earth world, or Sea's steady configured wind otherwise.
2. **`seacontracts:weather`**: any mod's weather model, in m/s (Earth publishes this role on a development branch).
3. **`seacontracts:seastate`**: the wind the sea follows (`at`'s `WindX`, `WindZ`), so that the sails and the waves agree.
4. **Vanilla's wind** just above sea level.

## The vanilla-wind warning

Vanilla's wind only has an east-west strength, so under vanilla's wind a ship sails as if it always blows from the west or the east. That is no wind model. When Ships falls back to it, it says so in three places:

- a warning in the client and server logs;
- a chat line to the player, 5 seconds after the world is up (an earlier version sent it during loading, when the chat lost it);
- an orange line on the wind panel: "No wind model: vanilla wind, east or west only".

To get a real wind, install Sea, or any mod that provides wind through the open sea contracts.

## Found in game

On 7 November, a test with Ships reading Sea only through the contracts showed the wind panel on vanilla's wind while the waves followed Sea's wind. Step 3 above was added for that. With no weather provider, a sea provider's wind is now used, and the warning appears only when neither exists.
