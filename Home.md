# Ships

**Ships** is a [Vintage Story](https://www.vintagestory.at/) 1.22 mod for building, sailing and living aboard your own ships. The public release centres on a caravel inspired by the Boa Esperança. She is crafted from a charter and six material bundles, and you can sail her, build aboard, carry cargo and guns, and take damage and make repairs. The long-term goal is historically accurate ocean-going ships, with any gameplay deviations stated.

## Status

- **Released:** 0.1.0 (1 November 2026, ModDB).
- **This repository's `main`:** 0.1.1 in development. Ships no longer requires the [Sea](https://github.com/Temporal-Poets-Society/VS-Sea-mod) mod. With Sea 0.6.0-pre.1 or newer installed it rides Sea's waves as before. Without Sea it reads any mod that provides wind, waves or a hull cut through the [open sea contracts](https://github.com/Temporal-Poets-Society/VS-Sea-mod/wiki/Open-sea-contracts), and otherwise falls back to vanilla.
- **Tested in game on 7 November 2026** on a singleplayer test bench, with Sea, without Sea, and on the contracts alone. Multiplayer is not checked yet.

## Pages

- [[With and without Sea|With-and-without-Sea]]: the three ways Ships runs, with screenshots.
- [[Wind]]: where the sails' wind comes from, and the warning when there is no wind model.
- [[For mod authors|For-mod-authors]]: the contracts Ships reads, hull records, and the development switch.
- [[Testing]]: offline tests and in-game results.

## How a ship moves

![The caravel in a force 12 storm with rain, heeled and pitching](images/caravel-storm-beam.jpg)


Ships has its own ship physics (`ShipMotion`). Each wave train is integrated over the hull's waterplane, with the encounter frequency, separate heave, pitch and roll periods and damping, sail steadying, heel in the wind and yaw from the waves. Near a beach the ship also follows the drawn surf: a plane is fitted to the drawn surface under her hull. On the server she drifts with Sea's longshore and rip currents, except at anchor or aground.

License: GPL-3.0.
