# RTS v0.0.81 unit movement speed update

This is a movement-speed test build based on v0.0.80 Northern Isles, not a completed runtime-certification release. The original game file is preserved. Dota2MapA/B and lane waves remain planned and are not added by this change.

## Units and the 1.2x increase

The old `userData.speed` values were applied once per animation frame, with no delta-time factor. Their actual units were world units/frame. World units are abstract scene coordinates, not calibrated meters or Warcraft/Dota units.

Preserve those authored values but interpret them against a 60-Hz reference. Effective movement speed now has explicit world-units/second units:

```js
worldUnitsPerSecond = authoredSpeed * 60 * 1.2 * slowMultiplier;
distanceThisUpdate = worldUnitsPerSecond * dtSeconds;
```

This is 20% faster than the original at 60 FPS. Trip duration becomes `oldDuration / 1.2`, or about 16.7% shorter. For example, a 60-world-unit trip at base speed .10 changes from 10 seconds to about 8.33 seconds. The old build varied with refresh rate; the new build is not necessarily faster than its buggy 120-FPS behavior.

| Unit or state | Authored value | Old at 60 FPS, world units/s | New world units/s |
| --- | ---: | ---: | ---: |
| Neutral pursuit fallback | .045 | 2.70 | 3.24 |
| Mechanical infantry | .080 | 4.80 | 5.76 |
| North Crossbowman | .095 | 5.70 | 6.84 |
| Skeleton Mage | .100 | 6.00 | 7.20 |
| Great Bear | .105 | 6.30 | 7.56 |
| Worker | .110 | 6.60 | 7.92 |
| Skeleton Swordsman | .115 | 6.90 | 8.28 |
| Skeleton Archer and unmounted Ranger | .125 | 7.50 | 9.00 |
| Rifleman | .135 | 8.10 | 9.72 |
| Horseman | .160 | 9.60 | 11.52 |
| Mounted Ranger | .170 | 10.20 | 12.24 |
| North Dire Wolf | .185 | 11.10 | 13.32 |

## Implementation

1. Add one `UNIT_MOVEMENT_MULTIPLIER = 1.2` and `UNIT_MOVEMENT_REFERENCE_FPS = 60` near `getMovementSpeed`.
2. Make `getMovementSpeed(unit, fallback)` return world units/second, preserve zero speed, retain existing slows, and return zero for stationary/non-movable units.
3. Use `getMovementStep(unit, dt, fallback)` at every ordinary locomotion consumer. Its delta guard matches the game's existing 0.1-second maximum simulation step.
4. Pass `dt` to worker travel and normal combat-unit orders. Convert friendly combat pursuit and neutral pursuit to the same policy, including Northern Isles routing.
5. Clamp direct travel to the remaining distance to prevent overshooting destinations; clamp prototype pursuit to its attack-range edge.
6. Keep authored speeds unchanged, so newly trained units, recruited units, heroes, scroll summons, and bear mount transitions receive exactly one multiplier without accumulating buffs.
7. Add a selected-unit HUD readout in world units/s and `window.unitMovement81` diagnostic methods.

Only normal locomotion changes. Special movement abilities such as blink, knockback and hook travel, projectiles, camera motion, animation clocks, five-second mining, ten-gold loads, production, cooldowns and 120-second summons retain their original timing. Faster workers shorten the travel part of harvesting, so total economic throughput can increase by less than 20% when mining time dominates.

## Verified checks

Full JavaScript module parses. The supplied Node test passes 56 deterministic checks: worker travel, normal orders, friendly pursuit and neutral pursuit at 30/60/120 FPS; prototype and Northern Isles open-route paths; sample roster speeds; slows; zero/stationary speed; repeated Ranger state changes; destination clamping; and no raw frame-speed locomotion calls left in those consumers.

Run from the file directory:

```sh
node --experimental-vm-modules test-unit-speed-81.cjs
```

The tests use lightweight vector and navigation stubs. They do not prove full Three.js startup, obstacle traversal, real mount transitions, economy integration or UI rendering. A headless browser launch was attempted but the installed browser executable was unavailable.

## Browser testing checklist

- [ ] Start Northern Isles, select a worker and confirm 7.92 world units/s; test the original prototype map too.
- [ ] Right-click an open route and compare 30/60/120 FPS where your browser permits throttling; repeat after inventory/HUD clicks.
- [ ] Run six workers through mine entry, five-second mining, ten-gold return and repeat; confirm no increased crowding/stalls.
- [ ] Train/recruit units and summon skeletons; confirm the same one-time speed increase.
- [ ] Summon the Bear, mount and dismount repeatedly; confirm 7.56 Bear, 9.00 unmounted Ranger and 12.24 mounted Ranger, with no accumulating multiplier.
- [ ] Observe neutral pursuit and slowed combat units. Confirm attacks, cooldowns and projectile timing do not accelerate.
- [ ] Test cliffs, narrow paths, low FPS, nearby arrival and map boundaries for clipping or jitter.
- [ ] Confirm stationary deployed Blackwing still cannot move.

Console diagnostics:

```js
console.table(window.unitMovement81.report());
// API speed(unit) is now world units/second; step(unit, dt) is distance/update.
```

Future lane creeps should use the same movement-step API, not multiply their authored speed again. Full browser regression remains pending.
