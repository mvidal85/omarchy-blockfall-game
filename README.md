# Blockfall

A falling-blocks stacking game for [Omarchy](https://omarchy.org) Game Vibes: rotate and place the falling blocks, clear lines across 10 levels of rising speed and garbage rows, and don't let the stack reach the top. Four looks to choose from (Sakura, Elven Vale, Spice Sands, Hero City) and a local record per player.

![Blockfall](screenshot.png)

## Install

```sh
omarchy games vibes install https://github.com/mvidal85/omarchy-blockfall-game
```

Or from the launcher: **Install → Gaming → Game Vibes**. Updates come through **Update → Game Vibes Games**.

## Play

| Key | Action |
|---|---|
| Arrow keys | Move / rotate / soft drop |
| ↑ ↓ (title and end screens) | Change theme |
| Type on the title screen, Enter | Player name |
| ← → (title and end screens) | Choose player |
| N (end screen) | Change player |
| Space | Hard drop |
| Esc or P | Pause |
| Q | Back to Game Vibes |
| B | Music on or off |
| M | Mute |
| / or ? | Help |

Each look has its own original tune, synthesized as it plays. Records are kept on your computer only. It is a single HTML page built with three.js, in the format Omarchy's `omarchy-make-game` skill produces.

## Credits

Game design and code by Mauro Vidal. Mechanics in the public domain (falling-block stacking); no assets, music, or logo from any licensed tetromino game are used.