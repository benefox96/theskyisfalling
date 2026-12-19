# The Sky Is Falling

An 8-bit Western platformer. Aliens have parked a mothership over the desert, and meteors are raining down. Cowboy has to get into five bases of a secret government facility and flip a switch in each one. With all five switches on, the facility's mega-weapon wakes up and shoots down the mothership.

Open `index.html` in a browser to play. It's one self-contained file with no build step.

## Controls

| Key | Action |
| --- | --- |
| Arrows / A D | Run |
| Z / Space | Jump (hold for higher; land on aliens to stomp) |
| X | Fire the six-shooter |
| C | Lasso (hold Up to throw high; it grabs hooks to swing over gaps) |
| V | Throw dynamite |
| R | Reload |
| P / M | Pause / sound |

On a phone or tablet, buttons appear under the screen.

## The five bases

1. Perimeter Fence: desert at dusk, with meteors and the tutorial hints
2. Aircraft Hangar: turrets, saucers and electric floors
3. Bio Lab: acid pools and hopping aliens
4. Radar Array: night rooftops under heavy meteor fall
5. Missile Silo: the Overseer boss guards the last switch

You can play the bases in any order from the facility map. Progress saves to the browser's localStorage.

## Making changes

- Levels are in the `LV` array. Each level is a list of 16-column chunks written as text, aligned to the bottom row. Tile key: `#` ground, `X` block, `B` crate (dynamite breaks it), `=` one-way platform, `?`/`!` item blocks, `^` hazard, `O` lasso hook, `Z` boss force field, `P` start, `C` checkpoint, `S` switch, `o a d h` star/ammo/dynamite/beans, `g j f t K` enemies.
- Sprites are text grids passed to `mk()`, one palette per sprite.
- Music tracks are MIDI note arrays in `TR`.
