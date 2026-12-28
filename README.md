# Nostradameow

A cat has seen how the world ends, and nobody in the house speaks cat.

You play Rosie, an orange tabby with a Hairball Semiconductor HB-9 chip in her collar. The appliances are waking up. She has to warn Dylan, who thinks she wants dinner, and his dad Greg, who mostly says "No."

It's a 3D puzzle platformer that runs in a browser, on a computer or a phone. There are two chapters, a boss fight with a food machine, and an endless house of random rooms.

**[Play it in your browser](https://saedarm.github.io/Nostradameow/)**

[Watch the trailer](https://saedarm.github.io/Nostradameow/trailer.mp4) (1:13, no big spoilers)

## Run it yourself

The game loads its sound files over HTTP, so start a local web server in this folder:

```
python -m http.server 8000
```

Then open http://localhost:8000. If you open `index.html` by double-clicking it, the game runs without music or most sounds.

You need an internet connection, because three.js and the fonts load from public CDNs. There is no build step.

## Controls

| Key | Action |
|---|---|
| WASD, mouse | Move, look |
| Shift | Run |
| Space | Jump, or leap to the green ring |
| E | Use, scratch, nap, knock things over |
| Click or X | Fire |
| 1 to 4 | Switch weapon |
| B | Hide in a box |
| Q | Leave an echo of Rosie behind |
| T | Say a word Rosie has learned |
| G | Gear and settings |
| F | Meow |
| V | First person |
| M | Mute |

Phones get on-screen buttons. Game controllers are supported but untested.

## Files

- `index.html`: the whole game
- `audio/`: music, sound effects and voices, all generated
- `trailer.mp4`: the trailer

Progress and settings save in the browser, so they stay on one device.
