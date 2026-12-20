# The Sky Is Falling

A 16-bit Western platformer set in the high desert. An alien mothership hangs over the mesas, raining gloop-laced meteors. The gloop infects whatever it touches, so the horned toads, jackrabbits, buzzards, cholla and tumbleweeds have all turned into monsters. Cowboy has to get into five bases of a secret government facility and flip a switch in each one. With all five switches on, the facility's mega-weapon wakes up and shoots down the mothership.

Open `index.html` in a browser to play. It's one self-contained file with no build step.

## Controls

| Key | Action |
| --- | --- |
| Arrows / A D | Run |
| Z / Space | Jump (hold for higher; land on aliens to stomp) |
| Mouse click / X | Fire the six-shooter: click aims anywhere on screen, X fires straight ahead (tap to aim on touch screens) |
| F | Lasso (hold Up to throw high; it grabs hooks to swing over gaps) |
| G | Throw dynamite |
| R | Reload |
| P / M | Pause / sound |

On a phone or tablet, buttons appear under the screen.

## The five bases

1. Perimeter Fence: sagebrush flats at dawn under snowcapped peaks, with the tutorial hints
2. Canyon Hangar: red-rock canyon with quonset hangars and gloop pools
3. Mesa Bio Lab: pinyon-juniper mesa top with the lab domes, under meteor fall
4. Radar Plateau: moonlit plateau under heavy meteor fall
5. Missile Silo: dry lakebed at sunset, where King Stinger, a giant mutant scorpion, guards the last switch

## Gloop mutants

| Mutant | Behavior |
| --- | --- |
| Horned toad | Crawls back and forth; one stomp |
| Jackrabbit | Leaps at you; two hits |
| Buzzard | Circles overhead and drops gloop |
| Cholla | Lobs gloop; too spiky to stomp |
| Tumbleweed | Rolls in fast and bounces |
| King Stinger | Fires gloop from its tail, leaps and slams; stomp it while it recovers |

You can play the bases in any order from the facility map. Progress saves to the browser's localStorage.

## Making changes

- The game draws at 320x240 (Genesis-style) into an offscreen buffer, then scales it up with nearest-neighbor so pixels stay sharp. Text uses a bitmap font built from Press Start 2P with no anti-aliasing.
- Backgrounds are made from layers in `THEMES` (`mtn`, `mesa`, `hill`, plus a props layer per base). Each layer is generated once as a seamless 640px strip and scrolled with parallax.
- Levels are in the `LV` array. Each level is a list of 16-column chunks written as text, aligned to the bottom row. Tile key: `#` ground, `X` block, `B` crate (dynamite breaks it), `=` one-way platform, `?`/`!` item blocks, `^` hazard, `O` lasso hook, `Z` boss force field, `P` start, `C` checkpoint, `S` switch, `o a d h` star/ammo/dynamite/beans, `g` toad, `j` jackrabbit, `f` buzzard, `t` cholla, `u` tumbleweed, `K` King Stinger.
- Sprites are text grids in `SPR`, colored through the shared `PAL` palette and built by `mk()`.
- Music tracks are MIDI note arrays in `TR`.
