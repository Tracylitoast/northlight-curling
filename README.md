# Northlight Curling — The Aurora Sheet

[![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
![rank](https://make.fun/badge/best-curling-game-20261228-2125/Tracylitoast/northlight-curling/rank.svg)
![reward](https://make.fun/badge/best-curling-game-20261228-2125/Tracylitoast/northlight-curling/reward.svg)

Entry for [Make the best curling game](https://make.fun/bounty/best-curling-game-20261228-2125) on make.fun.

A complete, original curling game that plays **offline in a desktop browser
from its own static files**. No network requests, no external assets: the
aurora sheet, stones and sounds are all drawn/synthesized with code.

![House battle](screenshots/03-house-battle.jpg)

## Play

Open `game/index.html` in Chrome. You (gold) play the Aurora AI (rose) over
4 ends, 6 stones each per end, hammer shown on screen.

- **Mouse** aim, hold to charge power, release to throw
- **A/D or ←/→** choose curl before throwing
- **Hold SPACE / mouse** while your stone slides to sweep (brush trail,
  less friction, straighter line)
- Stones collide and can knock each other out of the house; closest team
  scores one per stone closer than the opponent's best
- **R** restart, **N** mute

## Layout

```
main.ts            Node 22 entrypoint: copies game/ + screenshots/, writes dossier.json
vendor/            makefun-game.ts, copied unchanged from the kit
LICENSE            MIT
game/index.html    the entire game, one static file
screenshots/       4 renders of the game's own code (?shot=1..4 scenes)
shots.json         screenshot scene list
```

Screenshots are renders of the game's own Canvas2D code staged with
`?shot=1..4` (aim / sweeping trail / house battle / match result), produced
by executing the game code and rasterizing its drawing instructions; they
are not edited mock-ups. See BUILD_LOG.md.

## License

MIT. All names, art and sounds are original to this entry.
