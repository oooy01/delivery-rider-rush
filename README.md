# Delivery Rider Rush — 外卖骑手极限狂飙

A single-file HTML5 canvas mini-game. Dodge cars, grab orders, beat the timer.

Originally published as a browser mini-game on Bilibili Toy, with short
gameplay videos. This is the clean open-source version: no build step,
no dependencies — just open `index.html`.

## Play

```bash
# any static server works
python3 -m http.server 8000
# open http://localhost:8000
```

Or open `index.html` directly in a browser.

**Controls:** Arrow keys / WASD to move, `Space` to boost, `P` to pause.
Touch: drag to steer.

## Features

- Canvas rendering, 60 fps game loop
- Progressive difficulty, score + delivery timer
- Boost meter, near-miss bonus
- Zero dependencies, single HTML file

## License

MIT
