# The Sky Is Falling

A 16-bit Western action game set in the high desert, in the spirit of the classic stage-select and exploration action games. An alien mothership hangs over the mesas, raining gloop-laced meteors. The gloop infects whatever it touches, so the horned toads, jackrabbits, buzzards, cholla and tumbleweeds have all turned into monsters. Cowboy has to get into five bases of a secret government facility and flip a switch in each one. With all five switches on, the facility's mega-weapon wakes up and shoots down the mothership. His only weapons are a lasso he cracks like a whip and a saddlebag of dynamite.

Open `index.html` in a browser to play. It's one self-contained file with no build step.

## Controls

| Key | Action |
| --- | --- |
| Arrows / A D | Run |
| Z / Space | Jump (hold for higher). Jump at a wall, then jump again to wall-jump. Down + jump drops through ledges. |
| Mouse click / F | Crack the lasso whip. Click aims anywhere; F cracks toward the arrows you hold (8 ways). Aim at a hook to swing from it. On a touch screen, tap where you want to whip. |
| Up / Down | Climb ladders. While swinging, reel the rope in or out; jump lets go. |
| G | Throw dynamite (hold Down to drop it at your feet) |
| P / M | Pause / sound |

On a phone or tablet, buttons appear under the screen.

## How it plays

Each base is a set of rooms. Walking off the edge of a room slides the camera to the next one. Cowboy has an energy bar instead of hearts. Beans refill 4 energy, and one heart canteen is hidden in each base that adds 4 for good. Checkpoint flags refill energy and are where you restart after losing a life.

The lasso whip:

- hits hardest at the very tip and knocks mutants back
- swats darts and gloop out of the air
- breaks crates, flips levers, and knocks stalactites loose
- grabs hooks to swing; whip the next hook in mid-air to chain swings

The terrain fights back:

| Thing | What it does |
| --- | --- |
| Hooks | Whip to swing. Up/Down reels the rope, Left/Right pumps the swing. |
| Levers and gates | Whip a lever to raise every gate in that room |
| Ladders | Up/Down to climb, jump to let go |
| Crumbling rock | Gives way half a second after you land, comes back later |
| Moving platforms | Carry you over gloop |
| Dart traps | Glow red, then fire across the room |
| Stalactites | Shake loose when you pass under; whip one down onto a mutant |
| Cracked rock | Only dynamite breaks it, often hiding a secret |
| Gloop and spikes | Burn 4 energy and bounce you out |

## The five bases

1. Perimeter Fence: sagebrush flats at dawn under snowcapped peaks, with tutorial hints for every move
2. Canyon Hangar: a drop down a dart-trapped shaft into the hangar caves, across gloop and crumbling rock
3. Mesa Bio Lab: a cave climb up to the lab mesa, then a hook-to-hook chasm under meteor fall
4. Radar Plateau: a three-hook chasm and a wall-jump shaft under heavy meteor fall
5. Missile Silo: down the hatch into the silo, then King Stinger, a giant mutant scorpion, guards the last switch

## Gloop mutants

| Mutant | Behavior |
| --- | --- |
| Horned toad | Crawls back and forth and turns at ledges |
| Jackrabbit | Leaps at you |
| Buzzard | Circles overhead and drops gloop |
| Cholla | Lobs gloop from a distance |
| Tumbleweed | Rolls in fast and bounces |
| King Stinger | Fires gloop from its tail, leaps and slams. Hits land double while it rests. |

You can play the bases in any order from the facility map. Progress (switches, lives, dynamite, heart canteens) saves to the browser's localStorage.

## Making changes

- The game draws at 320x240 (Genesis-style) into an offscreen buffer, then scales it up with nearest-neighbor so pixels stay sharp. Text uses a bitmap font built from Press Start 2P with no anti-aliasing.
- Backgrounds are made from layers in `THEMES` (`mtn`, `mesa`, `hill`, plus a props layer per base). Each layer is generated once as a seamless 640px strip and scrolled with parallax.
- Levels are in the `LV` array. Each base is a list of rooms placed on a grid of 20x15-tile screens (`x`, `y`, `w`, `h` count screens). A room is built from fill commands such as `'X 0 0 19 14'` (fill a rectangle) or `'. 1 1 18 12'` (carve it out), in room tiles and applied in order. The tile key is in a comment above `LV`. Hints are `[room, column, row, text]`.
- Sprites are text grids in `SPR`, colored through the shared `PAL` palette and built by `mk()`.
- Music tracks are MIDI note arrays in `TR`.
