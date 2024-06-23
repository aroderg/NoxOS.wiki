# **v0.1**
**[v0.1](https://github.com/Another-Soul/NoxOS/releases/tag/v0.1)** is the first (initial) release of **NoxOS** which was released on May 11th, 2024. It introduced:
- NoxUI 09.I (the first operating system)
- 3 types of segments: blue (which give 5%), yellow (same as blue but do not give a progress bonus), and red (causes [[TES|TES]] to appear once touched)
- Scoring and scoring bonuses
- About menu
- Statistics

## **v0.1.1**
**[v0.1.1](https://github.com/Another-Soul/NoxOS/releases/tag/v0.1.1)** is the second (and last in the v0.1.x range) version of NoxOS, released on May 14th, 2024. It is a minor update, it made these changes:
- The game shows a loading screen before the actual OS starts
- Fixed a bug where opening menus did not disallow other menus (not caused by a button press in the active window) to be opened

# **v0.2**
**[v0.2](https://github.com/Another-Soul/NoxOS/releases/tag/v0.2)** is the third NoxOS version (released on May 21st, 2024). The changes were:
- Added save files, allowing you to save your progress
- Added NoxUI 09.II (new icons, increased level limit are all exclusive to this OS)
- Added Boot menu, using which you can access both NoxUI 09.I and 09.II
- Changes in initial progress bar position: The progressbar automatically spawns at the center of your screen when starting a level
- Due to save files being added, the "Start from Level 1" button in Start menu now deletes your savefile instead of setting your level to 1
- Opening About System menu causes the Start menu to close
- Amount of TES (The Error Screens) now is tracked by the Statistics screen
- OS loading stops any menus from being opened

## **v0.2.1**
**[v0.2.1](https://github.com/Another-Soul/NoxOS/releases/tag/v0.2.1)** is the fourth NoxOS update, released on May 24th, 2024. It made the level increase animation better, bringing a box and the OS name there as well. The possibility of pausing the game mid-level has also been added in this version. The more detailed changelog can be seen here:
- Added the pause key (only Q for now), allowing you to pause the game in level
- The progress bar will now "show" that a segment is collected by spawning a text which says "+5%", indicating that this segment was worth 5%
- A small scoring rebalance: OS bonus awards 300 points on NoxUI 09.I or 600 points on NoxUI 09.II (from 200 and 400), the Perfectionist bonus awards 1200 points (from 800), and Reversed Perfectionist awards 1800 (from 1600)
- The level increasing animation doesn't appear in NoxUI 09.II (because it's the last OS for now) and when you're on level 20+ in NoxUI 09.I (you've already unlocked the next OS)

## **v0.2.2**
**[v0.2.2](https://github.com/Another-Soul/NoxOS/releases/tag/v0.2.2)** is a minor update that was released on 26th of May, 2024. It added more improvements to the pause and quit level feature. v0.2.2 changed:
- The segment, notification and notification flash timings, increasing segment speed and decreasing the time between notifications and until a segment becomes active
- The quit key was added (Escape), which allows you to quit the level without having to beat it
- If NoxOS is paused while in-level, a text saying "PAUSED" shows up in the level window (at the top).

# **v0.3**
**[v0.3](https://github.com/Another-Soul/NoxOS/releases/tag/v0.3)** is a major update released on 22nd of June 2024. It has been the biggest update to NoxOS so far. It brought these changes:

**Added:**
- NoxUI 10.I and NoxUI 10.II
    - New assets
    - Increased level limits
    - A darkened version of the wallpaper is shown when NoxUI 10.I or NoxUI 10.II boots up.
    - Eaters on NoxUI 10.I or NoxUI 10.II
    - Effects (exclusive to NoxUI 10.II)
- A start.sh file to allow NoxOS more easily run under Linux.
- The game automatically converts any v0.2.x saves to the v0.3 format
- Battery percentage indicator on taskbar (toggleable, NoxUI 10.I and NoxUI 10.II exclusive)
- Settings saving between sessions
- The advanced pause menu
- 2 new gamemodes: Notify Hard and Notify Intense
- Basic support of different screen resolutions
- New boot menu if NoxUI 10.II is unlocked
- Emblems
    - A total of 4 unlockable at those levels: 40, 80, 120 and 160
    - Visible in boot menu near the system name
- A Guide that you can get basic information from

**Changes:**

- Each OS has a unique boot time now

**Bugfixes:**

- The score menus now can't be closed before the "Next" or "Close" button appears
- Eaters now despawn upon exiting a level
- When the restart option window is open, the About menu can't be opened now
- Fixed settings not restoring when re-opening the game

## v0.3.1
**[v0.3.1](https://github.com/Another-Soul/NoxOS/releases/tag/v0.3.1)** is a minor update released on June 23rd 2024. It has been the smallest NoxOS update so far.

**Changed:**
- On Notify Hard and Notify Intense, two or three segments can spawn at the same time

## **Trivia:**
- There is no source code for v0.1 due to an unknown reason.
- v0.3 is the first version to introduce more than one new OS.