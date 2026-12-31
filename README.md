# Goatfall

Ride a goat down an endless Alpine descent while an avalanche chases you. It runs in the browser and uses Three.js.

Goatfall is inspired by [Goat Kicker](https://lumhop.com/goatkicker) by [offsyntax](https://x.com/offsyntax/status/2135464555870290047). The feature list in the [initial prompt](docs/initial_prompt.md) comes from their post.

**[Play Goatfall in your browser](https://rupertgermann.github.io/goatfall/)** or [on itch.io](https://rupger.itch.io/goatfall). There is nothing to install.

[![The Goatfall title screen: a rider in a red jacket grips the horns of a furry goat on a snowy slope](docs/screenshots/title.jpg)](https://rupertgermann.github.io/goatfall/)

## The ride

If you only gallop straight ahead, the avalanche catches you after about a kilometre. Flips, wall rides and headbutts score style points.

<p>
  <img src="docs/screenshots/village.jpg" alt="The rider and goat gallop into a village as a headbutted cow flies ahead" width="49%">
  <img src="docs/screenshots/wall-ride.jpg" alt="The goat gallops along a gorge wall beside a deep blue crevasse" width="49%">
</p>
<p>
  <img src="docs/screenshots/ice-cave.jpg" alt="The goat races through a turquoise ice cave towards the bright exit" width="49%">
  <img src="docs/screenshots/avalanche.jpg" alt="Looking back at the goat and rider with a wall of snow close behind them" width="49%">
</p>

At the end of a run you get your score and usually a postcard with a picture from the ride.

![The end of a run: the goat's head, a boot, a hat and a hand stick out of the snow beside a postcard and a score of 12,901](docs/screenshots/end.jpg)

## Controls

| Key | Action |
|---|---|
| A / D | Steer, or spin in the air |
| W | Gallop, or frontflip in the air |
| S | Brake, or backflip in the air |
| Space | Hold and release to jump. After a crash, press it repeatedly to climb back on. |
| Shift | Headbutt |
| B | Bleat |
| C | Look back |
| Esc | Pause |
| M | Turn the sound on or off |

The arrow keys do the same as W, A, S and D. Steer up the gorge walls to ride them, and jump over the crevasses.

Goatfall is tested in Chrome on a desktop computer. Safari, Firefox and gamepads are untested.

## Play offline

Download `goatfall.html` from the [latest release](https://github.com/rupertgermann/goatfall/releases/latest) and open it in Chrome. The file contains the whole game.

## Develop

```bash
npm install
npm run dev     # http://localhost:5199
npm test
npm run build   # writes the whole game to dist/index.html
```

`src/contract.ts` holds the shared types. `src/track.ts` defines the shape of the slope, which physics and rendering both use. Each folder in `src` is one part of the game, except `src/util`, which holds shared helpers. `tools/shot.mjs` plays a scripted run and saves pictures of it. With `--fps` it measures how long each frame takes.

### Local checks before pushing

Use Node.js 24 and install the [pre-push hook](.githooks/pre-push) once per clone. If you already have a pre-push hook, combine the two before installing.

```sh
install -m 755 .githooks/pre-push "$(git rev-parse --git-path hooks/pre-push)"
```

For each branch you push, the hook installs the locked dependencies in a temporary copy of the commit, runs `npm test` and builds the game. A failure stops the push. The hook does not touch your working files or your local build.

### Publishing

Pull requests do not start GitHub Actions. Each push to `main` runs the tests, builds the game and publishes `dist/` to GitHub Pages. The same [workflow](.github/workflows/pages.yml) then uploads the game to [itch.io](https://rupger.itch.io/goatfall) if it has changed. If a test or the build fails, both pages keep the previous version. To publish again, run **Deploy game to GitHub Pages** on `main` in Actions.

## Support

Support development on [Patreon](https://patreon.com/rupertgermann) or [Buy Me a Coffee](https://buymeacoffee.com/rupertgermann).

## License

Goatfall is released under the [MIT license](LICENSE). Three.js has its own MIT copyright notice, and the built HTML file includes both.
