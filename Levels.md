In **NoxOS**, Levels are the only way a player can get points or progress towards unlocking new operating systems. The only way of accessing the levels is via the Start menu, by pressing the "Load game" button. So far there's only one gamemode ("**Notify**") where circles called "**Notifications**" appear and flash for a bit before spawning a segment directed to the same rotation as the arrow. Before v0.2.2, the timings for speed, notification flash and between notifications were static. v0.2.2 introduced changed (and harder) timings that depend on the level and max out at level 26.
<details>

  <summary>Timings before v0.2.2</summary>

  | Segment speed (px/s) | Between notification and segment | Between notifications |
  | -------- | -------- | -------- |
  | 160 | 2000 | 4000 |
  
</details>
<details>

  <summary>Timings after v0.2.2</summary>

  | Level | Segment speed (px/s) | Between notification and segment | Between notifications |
  | -------- | -------- | -------- | -------- |
  | 1 | 160 | 2000 | 4000 |
  | 2 | 172 | 1960 | 3940 |
  | 3 | 184 | 1920 | 3880 |
  | 4 | 196 | 1880 | 3820 |
  | 5 | 208 | 1840 | 3760 |
  | 6 | 220 | 1800 | 3700 |
  | 7 | 232 | 1760 | 3640 |
  | 8 | 244 | 1720 | 3580 |
  | 9 | 256 | 1680 | 3520 |
  | 10 | 268 | 1640 | 3460 |
  | 11 | 280 | 1600 | 3400 |
  | 12 | 292 | 1560 | 3340 |
  | 13 | 304 | 1520 | 3280 |
  | 14 | 316 | 1480 | 3220 |
  | 15 | 320 | 1440 | 3160 |
  | 16 | 320 | 1400 | 3100 |
  | 17 | 320 | 1360 | 3040 |
  | 18 | 320 | 1320 | 2980 |
  | 19 | 320 | 1280 | 2920 |
  | 20 | 320 | 1250 | 2860 |
  | 21 | 320 | 1250 | 2800 |
  | 22 | 320 | 1250 | 2740 |
  | 23 | 320 | 1250 | 2680 |
  | 24 | 320 | 1250 | 2620 |
  | 25 | 320 | 1250 | 2540 |
  | 26 and above | 320 | 1250 | 2500 |
  
</details>

The levels also feature 3 types of segments.
1. **Blue:** Add 5% to the progress bar percentage. Besides that, blue segments also award ((level * 1000) / 20).
2. **Yellow:** Same as blue, except they don't add any points.
3. Red: Catching it causes the game to freeze for 1.5 seconds before [[TES|TES]] pops up on the screen.

After the level, you can get score from at least 1 of 4 scoring bonuses, those being:
1. **"Progress points":** Can go up to maximum of (1000 * level), but depends on blue segment amount. Every blue segment present in the progress bar as of completing a level gives 5% of that amount of points.
2. **"Current system":** A bonus that entirely depends on the OS the level was beaten in. 300 points in NoxUI 09.I and 600 points in NoxUI 09.II.
3. **"Perfectionist":** If the progress bar is entirely filled with blue segments, additional 1200 points would be awarded (independent of anything else).
4. **"Reversed perfectionist":** Same as above, except this bonus is awarded for yellow instead of blue segments (and awards 1800 points).

## **Trivia:**
- There is no source code for v0.1 due to an unknown reason.

## **Changelog:**

| Version | Description |
| -------- | -------- |
| v0.1 | Levels are added. |
| v0.2.2 | Level timings changed and depend on level. |