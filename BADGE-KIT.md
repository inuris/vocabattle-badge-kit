# VocaBattle badge kit

You are designing life badge levels for VocaBattle, an English word game for school students. You cannot see the game's code. Everything you need is in this file and in `badge-preview.html`, which runs the game's real badge code. `badges.png` shows the 16 levels of today.

**Your answer must be one code block with `BADGE({ ... });`, one call for each badge, in the format below. No other code, no images, no SVG files, no page. A few short notes under the block are fine.** The person pastes that text into `badge-preview.html` to see it and later hands the same text to the game's developer.

If you can open a browser, load your block in `badge-preview.html` and fix everything Check reports before you answer. If you cannot, say so in a note; the person will paste the report back to you.

## 1. The idea

There is **one creature that keeps changing**, from a seed to a phoenix. A new level is never a new picture. It is the same body with other numbers, and the player watches it change.

Sleepy Seed, Baby Sprout, Lucky Leaf, Twin Leaves, Tiny Mushroom, Big Hat, Red Spotty, Blue Diver, Jolly Jellyfish, Ten-Leg Octopus, Puffy Blowfish, Little Swimmer, Flying Fish, Brave Birdie, Golden Wings, Fire Phoenix.

Each change has a small reason: the mushroom's hat becomes the jellyfish's bell, the octopus drops its legs and puffs up, the fish's fins open into wings. Strange and funny is good. Say yours in one sentence (`story`) before you draw.

A badge needs all of these:

| Piece | What it is |
|---|---|
| Name | Two friendly words, about 16 characters at most ("Jolly Jellyfish") |
| Change | The growth from the level before, 1.3 to 2.7 seconds, up to 3.6 |
| Stage | The resting picture, with a light idle movement |
| Trick | One big funny show of 1.3 to 2.8 seconds; the game repeats it every 3 to 5 seconds |
| Burst | Small pieces that fly out over the frame during the change |
| Silhouette | Made by itself: the filled shapes in one grey, for a locked level |

## 2. Style

- Flat 2D side view. The creature looks to the **right**. Friendly, not scary, not realistic.
- Filled shapes only, with 2 or 3 tones for each part. No outlines around shapes, no hairlines, no gradients, no drawn cracks. Lines (mouth, motion marks) are at least 2 units wide with round ends.
- Slim, clear bodies. The game's owner does not like fat birds.
- Strong, warm colours on a calm background: `bg` for the inside, `edge` a darker tone of it for the frame. The background tells the place (soil, forest, sea, sky, night) and changes with the creature.
- It must be clear at **52 pixels**. If a detail is gone at that size, leave it out or make it bigger.
- The outline alone must tell what it is, because locked levels show only the silhouette. Make main parts from fills.
- No text and no emoji in the picture.
- Movement feels like real things touching: shaking, squashing, knocking against the frame. Prefer that to many flying things.

## 3. How to keep the change smooth

1. **Start from the exact pose of the level before.** The first key changes that pose. Never reset it.
2. **Use the parts that are there first.** Turn the hat into the shell, the fins into wings. Add new parts for what the creature lacks (horns, snout, paws, bat wings): old parts shrink away, new ones grow in the same place.
3. **2 to 5 in-between keys, one idea in each**: get ready (crouch, curl, swell), change, settle. Usual time is 450 to 800 ms for a key.
4. **Nothing pops — always prefer morph over fade-in.** When transforming, prefer physical morphing, growth, extrusion, unfolding, or opening from size 0 to full size rather than opacity fade-in effects. Opacity alone is not enough for a part.
5. **A part may jump in place, angle or kind only while its size is 0.** Shrink it, move it, grow it again.
6. **Change size before kind.** Example: the wings shrink to 0 in one key, the flippers grow in the next.
7. **Move colours in steps** and avoid grey or muddy colours halfway. Give an in-between key its own colour, or use `via: { hat: "#..." }` to pass through a colour.
8. **Move the world with the creature.** Water level, soil and background change over the same keys.
9. The game eases between keys by itself: it stops softly at a stage and flows through in-between keys. Don't write easing for the change.
10. Set every number of the level before that you no longer want (fire, flap, bob, crest...) back to 0.

## 4. The block

```js
BADGE({
  id: "star-turtle",          // lower case with dashes, never changes later
  name: "Star Turtle",        // what players read
  after: "Fire Phoenix",      // the level before it. To change a level instead: replaces: "Golden Wings"
  words: 1000,                // your suggestion: learned words needed (Fire Phoenix needs 800)
  story: "One sentence that tells how it changes.",
  parts: { shell: 0, shellCol: "#24806a" },          // only new numbers and colours, with their hidden value
  keys: [                                            // each key holds only what changes from the key before
    ["wings fold", { ms: 600, wl: 0, fwl: 0, fire: 0 }],
    ["Star Turtle", { stage: true, ms: 750, shell: 1, bob: 4 }],   // the last key is the stage
  ],
  draw(p, t, idle, h) { return [ /* shapes of the new parts */ ]; },                // only with new parts
  trick: { ms: 2200, act(u, p, seed, h) { /* change p */ return { extras: [] }; } },
  burst: {
    cue: [["wings fold", 0.5]],                      // halfway through the change into that key
    shapes: { turtleStar: '<path d="..." fill="#ffe14d"/>' },   // each in a 20 x 20 box
    run(c, h) { h.volley(c, "turtleStar", 11, -180, 180, { size: 19, reach: 42, dur: 1100 }); },
  },
});
```

Rules: colours are `"#rrggbb"`. Key, shape and part names are new and used once. No `Math.random`, `Date`, imports, page elements or network. In `draw` and `act` use `h.noise(n)` or `h.random(seed, n)()` when something should look random.

**More than one badge:** one `BADGE` call after the other; the second has `after: "<name of the first>"`.

**Changing a level that exists:** in the preview choose the level and press "Copy as block". Edit the numbers and keep the key names. Paste it together with your new badges, if there are any. `trick: "keep"` and `burst: "keep"` leave those two as they are.

## 5. The numbers of the creature

The picture is a 200 x 200 box, 0,0 at the top left, y goes down. Angles are degrees: 0 right, 90 down, -90 up. The frame is a rounded square of 7 units; keep the resting creature between about 20 and 180.

| Group | Names |
|---|---|
| Body | `cx cy` centre, `tilt`, `stretch` (+ tall, - flat), `w` half width, `h` height above the centre, `b` depth below it, `p` corner (1 round, lower is boxier), `scallop` wavy lower edge, `hat` colour, `shade` and `shine` 0 to 1, `belly` 0 to 1, `chest` colour, `chestH` |
| Head | `hr` radius, `hx hy` place as a part of `w` and `h` (y up), `neck`, `arch`, `cheek`, `brow`, `hatTilt` turns body and head |
| Face | `eye pupil` 0 to 1, `e2x e2y e2r` the eye in view, `onHead` 1 puts the eye on the head, `shut` closes it, `mouth`, `smile` (on the body, not on the head), `beak`, `hook`, `beakCol` |
| Crest | `crest` length, `crest3` third feather, `crestBack`, `crestCol` |
| Near wing | `wl` length, `ww` width, `wa` angle, `wx wy` root, `wing wing2 wing3` colours, `row3` |
| Far wing | `fwl fa fx fy farWing`, `flip` |
| Wing kind | `fl` 0 smooth fin to 1 feathers, `flap` degrees, `flapSpeed` |
| Bird tail | `ft` length, `ftw` width, `tailX tailY` root, `fta` angle, `fts` spread, `plume` 0 to 1, `tailCol tail2` |
| Fish | `tail topFin sideFin` sizes, `fin` colour, `spike` length, `spikeDrop` 0 to 1 they fall, `spikeCol`, `air` 0 to 1 blows bubbles |
| Legs (5 pairs) | `legLen`, `leg0 leg1` half widths, `x0..x4` roots, `a0..a4` angles, `split` 0 to 1 pairs part, `curl`, `wild` 0 to 1 each its own way, `wave`, `legDrop` 0 to 1 they fall, `leg` colour |
| Dots | `dotSize`, `dotA` opacity, `dot` colour, `back` 0 to 1 moves them to the back |
| Plant | `stemLen stem0 stem1 footX arcX arcY stem`, leaves `l1 l1w l1a l2 l2w l2a leafAt droop leafCol ribCol`, `skirtW skirtH`, `gill`, `under` |
| Seed | `seed sink open lid seedCol mark shake` |
| World | `bg`, `edge`, `ground` (soil height, above 205 hidden), `soil`, `waterY` (above 205 hidden, below -12 full), `water`, `bubbles`, `clouds` 0 to 1 |
| Fire | `fire` 0 to 1 flames on wings and tail, `heat` 0 to 1 glowing body |
| Idle | `bob` up and down, `swim` side to side, `sway`, `pulse` (.02 to .05), `wave` legs |

`splash`, `splashX` and `ring` belong to moments of today's levels; don't set them.
How they are drawn:

- The body, neck and head are all in the colour `hat`. The lower front of the body is in `chest` when `belly` is 1.
- The head's centre is at x = `hx * w`, y = `-hy * h` from the body centre. The eye in view sits on it, a little up and to the front: a white circle of radius `e2r` with a dark pupil. `shut: 1` makes it a sleeping line.
- The body reaches from `cy - h` to `cy + b`. It stands on the ground when `cy + b` (plus any feet) is about `ground`.
- `beak` is a length, pointed, in front of the head. Set it to 0 and draw a snout yourself if you need one.
- Wings are feathered or fin-like, the tail is a fan of 3 feathers (`plume: 1`: 5 long curling ones), the crest is 2 or 3 curved feathers on the head. For another kind of wing or tail set these to 0 and use a new part.

Legs, spikes, dots and plant parts sit where an earlier level left them. Before you show one again (for example `legDrop: 0`), first check that its size is 0.

## 6. New parts: `draw(p, t, idle, h)`

Called for every frame **of every level**, so each shape must be empty (`d: ""`) while its part is 0. Return a list of `{ layer, d, fill, stroke, width, opacity }`.

- Layers `back` (behind the body), `mid` (over the body and head, under the near wing) and `front` use the body's own units: 0,0 is the body centre, x to the front, y down. They follow every tilt, hop and trick.
- Layer `scene` is the 200 box behind the creature, for stars or plants. It is not in the silhouette.
- `p.w p.h p.b` are the drawn sizes, `h.head` is the head as `{ x, y, r }`, also in body units. `t` is seconds. Multiply every idle movement by `idle`: `idle * 5 * Math.sin(t * 2)`.
- Always return the same shapes in the same order, and multiply sizes by the part number so it grows from nothing.

## 7. The trick: `act(u, p, seed, h)`

`u` runs from 0 to 1. Change the numbers of `p` and return an object with any of:

- `body`: `{ x, y, r, sx, sy, px: p.cx, py: p.cy, o, layer }` moves, turns and scales the whole creature, new parts included. To move only the head, change `p.hx`, `p.hy`, `p.hr`; new parts drawn at `h.head` follow. `layer: "front"` lets it leave the frame, `"behind"` goes behind the badge.
- `frame`: `{ s, x, y }` punches and shakes the whole badge.
- `extras`: shapes `{ layer, d, fill, stroke, width, opacity }` in the 200 box, layers `behind under in front top`.

At `u` 0 and 1 everything must be back in the stage pose, with a soft start and end. One clear joke with a hit: wind up, act, knock or land, settle. Pieces may leave the frame by about 60 units.

Tricks of today: the seed's lid jumps off and it snores, the leaf spins like a helicopter, the mushroom throws its hat like a disc, lightning runs down the jellyfish's legs, the octopus shoots ink at the frame, the blowfish fires its spikes, the bird flies around inside, the phoenix explodes.

## 8. Helpers in `h`

- Numbers: `clamp(v, lo, hi)`, `lerp(a, b, t)`, `seg(u, a, b)` 0 to 1 between a and b, `smooth(a, b, u)` the same but soft, `track(u, [[0, 0], [.4, 20, h.OUT], [1, 0]])` values over time, `busy(u)` 0 at both ends and 1 between, `noise(n)`, `TAU`, `RAD`.
- Easings: `IO OUT OUT2 IN IN2 BACK LIN`.
- Shapes (give a `d`): `oval(x, y, rx, ry)`, `poly(points)` closed, `open(points)` a line, `drop(x, y, r, angle)`, `swish(x, y, r, from, to)`, `zig(x0, y0, x1, y1, n, size, seed)`, `flame(x, y, r, angle, lick)`, `blobPath(x, y, n, (i, a) => radius)`.
- Others: `toWorld(p, x, y)` body units to the 200 box, `tint(colourA, colourB, t)`, `blast(v, x, y)` the phoenix explosion.
- Only in `burst.run`: `volley(c, shape, count, fromDeg, toDeg, options)` and `toss(c, shape, deg, options)`. Options: `size reach fall sway spin turn dur delay grow stagger hold`. Degrees go around the frame: -90 is the top, 0 the right. `reach` is how far the pieces fly past the frame. Up to about 20 pieces at one cue. A cue `["key", 0.5]` fires halfway through the change into that key. `c.frame([{ scale: 1 }, { scale: 1.06, offset: .3 }, { scale: 1 }], 520)` punches the badge.

## 9. Before you answer

- [ ] The change starts from the level before and every old part is put away.
- [ ] Nothing pops or jumps in the film strip of the preview (12 moments of the change), and each one looks like a creature.
- [ ] It is clear at 52 px and as a grey silhouette.
- [ ] The trick starts and ends in the stage pose.
- [ ] Check says "No errors". Explain any warning you keep in one line.
- [ ] The answer is the `BADGE({ ... });` text and nothing else, except those short notes.

## 10. The full pose of Fire Phoenix

The start of any badge after it. For another level choose it in the preview and press "Copy pose".

```js
{cx: 110, cy: 100, tilt: -20, stretch: 0, hatTilt: 0, w: 28, h: 23, b: 24, p: 0.95, scallop: 0, under: 0, 
hat: "#f2431c", shade: 0.1, shine: 0.35, stemLen: 0, stem0: 0, stem1: 0, footX: 0, arcX: 0, arcY: 26, 
stem: "#dbeaff", l1: 0, l1w: 0, l1a: -10, l2: 0, l2w: 0, l2a: -170, leafAt: 0.8, droop: 31, leafCol: "#b09a3c", 
ribCol: "#8d8a2c", skirtW: 0, skirtH: 0, gill: "#4d86dd", seed: 0, sink: 16, open: 0.75, lid: "#a8e05f", 
seedCol: "#7a4520", mark: "#eafff2", shake: 0, dotSize: 0, dotA: 0, dot: "#c4700c", back: 1, eye: 1, pupil: 1, 
e1x: 0.2, e1y: 0.22, e1r: 0, e2x: 0.52, e2y: 0.2, e2r: 6.8, wild: 1, x0: -25, x1: -13, x2: 0, x3: 13, 
x4: 25, a0: 152, a1: 122, a2: 90, a3: 58, a4: 28, legLen: 68, leg0: 7, leg1: 2.6, split: 1, curl: 115, 
legDrop: 1, leg: "#f5a623", spike: 0, spikeDrop: 1, spikeCol: "#d9820f", tail: 0, topFin: 0, sideFin: 0, 
mouth: 0, smile: 0, belly: 1, air: 1, fin: "#f08a12", ground: 222, waterY: 215, splash: 0, bubbles: 0, 
bg: "#2b1a5a", edge: "#160c36", soil: "#4a2f1c", water: "#1590a8", wl: 68, ww: 36, wa: -120, wx: -0.3, 
wy: -0.2, fl: 1, fwl: 63, fa: -80, fx: 0.05, fy: -0.55, flip: 1, wing: "#ffd21f", wing2: "#ff8a1a", wing3: "#f2431c", 
farWing: "#ffb01f", row3: 1, flap: 6, flapSpeed: 3.2, hr: 14, hx: 1.6, hy: 1.12, neck: 0.5, onHead: 1, 
cheek: 0, brow: 1, beak: 15, hook: 4.5, chest: "#ffc21f", chestH: -0.02, ft: 77, ftw: 6.8, tailX: -0.72, 
tailY: 0.15, fta: 142, fts: 100, plume: 1, tailCol: "#ff5a1f", tail2: "#ffb01f", arch: 1, crestBack: 0.45, 
shut: 0, heat: 0, crest: 24, crest3: 1, crestCol: "#ffd21f", beakCol: "#ffe14d", fire: 1, clouds: 0, wave: 0, 
bob: 3, pulse: 0, sway: 0, swim: 0}
```

## 11. A complete example

This one passes Check. It shows the format; it is not a level of the game, so don't reuse its design.

```js
// Star Turtle: an EXAMPLE of the format, not a level of the game.
BADGE({
  id: "star-turtle",
  name: "Star Turtle",
  after: "Fire Phoenix",
  words: 1000,
  story: "The phoenix cools into a calm turtle that carries little stars on its shell across the night sky.",

  // new parts with their hidden default: 0 draws nothing
  parts: { shell: 0, paws: 0, glow: 0, sky: 0, spin: 0, shellCol: "#24806a", plateCol: "#35a883", rimCol: "#f3cf72", starCol: "#fff3a0" },

  keys: [
    ["cools down", { ms: 650, shine: .15, cx: 104, cy: 104, tilt: -12, fire: .15, w: 30, h: 27, b: 26, wl: 54, ww: 30, fwl: 48, ft: 44, plume: .5, crest: 12, brow: .2,
      hat: "#c58a58", wing: "#c99a55", wing2: "#d7b477", wing3: "#b06a4a", farWing: "#9c7446", chest: "#f3d896", tailCol: "#a8694a", tail2: "#c99a55",
      crestCol: "#d7b477", flap: 2, bg: "#20286a", edge: "#10163f" }],
    ["wings fold", { ms: 600, shine: 0, shade: 0, cx: 94, cy: 108, tilt: -4, fire: 0, w: 35, h: 28, b: 20, hr: 16, hx: 1.3, hy: .75, arch: .2, crestBack: 0, crest: 0, crest3: 0,
      wl: 0, ww: 14, fwl: 0, wa: -190, fa: -180, ft: 0, plume: 0, beak: 0, hook: 0, brow: 0, cheek: 0, flap: 0, row3: 0,
      hat: "#98cf6c", chest: "#f8e8b4", chestH: .12, shell: .25, sky: .2, bg: "#172866", edge: "#0b143f" }],
    ["shell grows", { ms: 500, cx: 90, tilt: -3, w: 40, h: 29, b: 18, hr: 19, hx: 1.34, hy: .5, neck: .5, arch: 0, shell: .7, paws: .15, e2r: 7.8, hat: "#9ddc74", sky: .4 }],
    ["head out", { ms: 600, cx: 85, shell: 1, w: 42, h: 30, b: 19, hr: 20.5, hx: 1.66, hy: .56, e2r: 8.6, paws: .55, glow: .2, sky: .8, bg: "#142a68", edge: "#09153f", clouds: .35 }],
    ["Star Turtle", { stage: true, ms: 750, cx: 84, cy: 106, tilt: -7, paws: 1, glow: 1, sky: 1, bob: 4, swim: 2, clouds: .45 }],
  ],

  draw(p, t, idle, h) {
    const f = (n) => n.toFixed(1);
    const shell = h.clamp(p.shell, 0, 1), flip = h.clamp(p.paws, 0, 1), glow = h.clamp(p.glow, 0, 1), sky = h.clamp(p.sky, 0, 1);
    const out = [];
    const add = (layer, d, fill, opacity = 1) => out.push({ layer, d, fill, opacity });

    // a four point star, and a few of them far away in the sky
    const star = (x, y, r) => (r < .3 ? "" : `M${f(x)} ${f(y - r)}Q${f(x + r * .18)} ${f(y - r * .18)} ${f(x + r)} ${f(y)}Q${f(x + r * .18)} ${f(y + r * .18)} ${f(x)} ${f(y + r)}`
      + `Q${f(x - r * .18)} ${f(y + r * .18)} ${f(x - r)} ${f(y)}Q${f(x - r * .18)} ${f(y - r * .18)} ${f(x)} ${f(y - r)}Z`);
    let far = "";
    [[34, 44, 6], [78, 24, 3.5], [132, 38, 5], [172, 62, 3.5], [166, 156, 5.5], [112, 174, 3], [40, 160, 4]].forEach(([x, y, r], i) => {
      far += star(x, y, r * sky * (1 + idle * .3 * Math.sin(t * 2.2 + i * 1.9)));
    });
    add("scene", far, "#cfe0ff", .85 * sky);

    // a flipper: a rounded paddle from its root towards `deg`
    const paddle = (x, y, deg, len, wid) => {
      if (len < .8) return "";
      const c = Math.cos(deg * h.RAD), s = Math.sin(deg * h.RAD), q = (a, b) => f(x + a * c - b * s) + " " + f(y + a * s + b * c);
      return `M${q(0, -wid * .45)}C${q(len * .4, -wid * 1.05)} ${q(len * 1.02, -wid * .65)} ${q(len, wid * .05)}C${q(len * .98, wid * .7)} ${q(len * .5, wid * .7)} ${q(0, wid * .5)}Z`;
    };
    const stroke = idle * Math.sin(t * 2.4);
    const size = .3 + .7 * flip, on = flip > .02 ? 1 : 0; // grows out of the shell
    const fl = (x, y, deg, len, wid) => paddle(x, y, deg, len * flip, wid * size * on);
    add("back", fl(24, 8, 46 - 12 * stroke, 39, 13), "#5fa65a");
    add("back", fl(-32, 8, 140 + 9 * stroke, 29, 11), "#5fa65a");
    // tail
    const tx = (x) => f(-44 + x * flip), ty = (y) => f(7 + y * flip);
    add("back", flip < .04 ? "" : `M${tx(6)} ${ty(-8)}Q${tx(-15)} ${ty(-5)} ${tx(-24)} ${ty(5)}Q${tx(-9)} ${ty(10)} ${tx(8)} ${ty(5)}Z`, "#7fc463");

    // the shell: a dome on a flat line, its size grows from nothing
    const W = 55 * shell, H = 50 * shell, X = -3, Y = 5;
    const dome = (w, hh, y) => {
      if (w < .8) return "";
      const k = .56;
      return `M${f(X - w)} ${f(y)}C${f(X - w)} ${f(y - hh * k * 1.25)} ${f(X - w * k)} ${f(y - hh)} ${f(X)} ${f(y - hh)}`
        + `C${f(X + w * k)} ${f(y - hh)} ${f(X + w)} ${f(y - hh * k * 1.25)} ${f(X + w)} ${f(y)}Q${f(X)} ${f(y + hh * .16)} ${f(X - w)} ${f(y)}Z`;
    };
    add("mid", dome(W, H, Y), p.shellCol);

    // plates with a star each. p.spin (in turns) slides them around the dome
    const hex = (x, y, rx, ry) => (rx < .8 ? "" : `M${f(x - rx)} ${f(y)}L${f(x - rx * .52)} ${f(y - ry)}L${f(x + rx * .52)} ${f(y - ry)}L${f(x + rx)} ${f(y)}L${f(x + rx * .52)} ${f(y + ry)}L${f(x - rx * .52)} ${f(y + ry)}Z`);
    let plates = "", lights = "", halo = "";
    const spin = p.spin - Math.floor(p.spin);
    for (let i = 0; i < 6; i++) { // six around, three of them in sight
      const a = (i / 6 + spin) * h.TAU;
      const front = Math.cos(a), side = Math.sin(a);
      const wide = h.smooth(-.1, .45, front);
      const x = X + W * .66 * side, y = Y - H * .42 + H * .04 * Math.abs(side);
      plates += hex(x, y, 14.5 * shell * wide, 12.5 * shell * (.82 + .18 * wide));
      const tw = 1 + idle * .22 * Math.sin(t * 3 + i * 2.1);
      lights += star(x, y, 7 * glow * wide * tw);
      halo += h.oval(x, y, 7.5 * glow * wide * tw);
    }
    plates += hex(X, Y - H * .81, 12 * shell, 6 * shell);
    lights += star(X, Y - H * .81, 4.5 * glow);
    add("mid", plates, p.plateCol);
    add("mid", halo, p.starCol, .22);
    add("mid", lights, p.starCol);

    // the rim
    const rw = 59.5 * shell, rh = 12 * shell;
    add("mid", rw < .8 ? "" : `M${f(X - rw)} ${f(Y)}Q${f(X)} ${f(Y - rh * .5)} ${f(X + rw)} ${f(Y)}Q${f(X + rw + 2)} ${f(Y + rh * .55)} ${f(X + rw - 6 * shell)} ${f(Y + rh * .7)}`
      + `Q${f(X)} ${f(Y + rh * 1.35)} ${f(X - rw + 6 * shell)} ${f(Y + rh * .7)}Q${f(X - rw - 2)} ${f(Y + rh * .55)} ${f(X - rw)} ${f(Y)}Z`, p.rimCol);

    // near flippers over the rim
    add("front", fl(18, 9, 58 + 16 * stroke, 44, 16), "#86cf62");
    add("front", fl(-36, 10, 128 - 11 * stroke, 30, 12), "#86cf62");

    // face: a cheek and a small smile, only while the head is out
    const head = h.head, out2 = flip * h.smooth(54, 68, head.x) * h.smooth(12, 17, head.r);
    add("front", out2 < .05 ? "" : h.oval(head.x + head.r * .12, head.y + head.r * .42, head.r * .24 * out2, head.r * .16 * out2), "#ff9d8a", .85);
    out.push({ layer: "front", stroke: "#2f6b3c", width: 2.6, opacity: out2,
      d: out2 < .05 ? "" : `M${f(head.x + head.r * .42)} ${f(head.y + head.r * .42)}q${f(head.r * .2 * out2)} ${f(head.r * .2 * out2)} ${f(head.r * .42 * out2)} ${f(-head.r * .02 * out2)}` });
    return out;
  },

  trick: {
    ms: 2200,
    act(u, p, seed, h) {
      const tuck = h.smooth(.04, .2, u) * (1 - h.smooth(.78, .9, u));
      const peek = h.track(u, [[0, 0], [.8, 0], [.87, 1, h.OUT], [.93, -.3], [1, 0]]);
      p.hx = h.lerp(p.hx, .35, tuck) + .12 * peek;
      p.hr = h.lerp(p.hr, 8, tuck);
      p.hy = h.lerp(p.hy, .2, tuck);
      p.e2r *= 1 - tuck;
      p.paws *= 1 - tuck;
      p.w = h.lerp(p.w, 32, tuck);
      p.h = h.lerp(p.h, 20, tuck);
      p.b = h.lerp(p.b, 12, tuck);
      p.tilt *= 1 - tuck;
      const whirl = h.smooth(.18, .76, u);
      const turns = 7 * whirl;
      p.spin = whirl >= 1 ? 0 : turns - Math.floor(turns);
      // the walls are at about x 12 and 188; the shell is about 120 wide
      const x = h.track(u, [[0, 0], [.2, 0], [.36, -15, h.IN2], [.52, 44, h.IN2], [.66, -13, h.IN2], [.8, 0, h.OUT], [1, 0]]);
      const fast = h.smooth(.18, .3, u) * (1 - h.smooth(.66, .8, u));
      const lean = fast * 9 * Math.sin(u * 60);
      const hits = [[.36, -1], [.52, 1], [.66, -1]];
      let squash = 0, shake = 0;
      const extras = [];
      for (const [at, side] of hits) {
        const v = h.seg(u, at, at + .13);
        if (v <= 0 || v >= 1) continue;
        squash = Math.max(squash, Math.sin(Math.PI * Math.min(1, v * 1.6)));
        shake = side * 9 * (1 - v) ** 2 * Math.cos(v * 20);
        const wx = side < 0 ? 14 : 186;
        let marks = "";
        [-55, -22, 22, 55].forEach((deg) => {
          const a = (side < 0 ? deg : 180 - deg) * h.RAD, r0 = 6 + 18 * h.OUT(v), r1 = r0 + 16 * (1 - v);
          marks += h.open([[wx + r0 * Math.cos(a), 98 + r0 * Math.sin(a) * 1.5], [wx + r1 * Math.cos(a), 98 + r1 * Math.sin(a) * 1.5]]);
        });
        extras.push({ layer: "top", stroke: "#fff3a0", width: 5, opacity: 1 - v, d: marks });
      }
      // swishes of air around the spinning shell
      if (fast > 0) {
        const cx = p.cx + x, cy = p.cy - 14;
        [[68, 30, 0], [58, -34, 2.1], [72, 8, 4.2]].forEach(([r, dy, phase]) => {
          const a = u * 46 + phase;
          const d = h.open(Array.from({ length: 12 }, (_, i) => [cx + r * Math.cos(a + i * .16), cy + dy + r * .24 * Math.sin(a + i * .16)]));
          extras.push({ layer: Math.sin(a + 1) > 0 ? "top" : "under", stroke: "#cfe6ff", width: 3.5, opacity: .8 * fast, d });
        });
      }
      const body = tuck > 0 ? {
        x, y: -5 * fast * Math.abs(Math.sin(u * 30)), r: lean,
        sx: 1 - .18 * squash, sy: 1 + .12 * squash, px: p.cx, py: p.cy,
      } : undefined;
      return { body, extras, frame: shake ? { x: shake, y: shake * .25, s: 1 } : undefined };
    },
  },

  burst: {
    cue: [["Star Turtle", .45]],
    shapes: {
      turtleStar: '<path d="M10 0Q11.6 8.4 20 10Q11.6 11.6 10 20Q8.4 11.6 0 10Q8.4 8.4 10 0Z" fill="#ffe14d"/><circle cx="10" cy="10" r="3" fill="#ffffff"/>',
      turtleSpark: '<circle cx="10" cy="10" r="9" fill="#8fd0ff"/><circle cx="10" cy="10" r="4.5" fill="#ffffff"/>',
    },
    run(c, h) {
      h.volley(c, "turtleStar", 11, -180, 180, { size: 19, reach: 42, grow: 1.25, spin: 120, dur: 1100, stagger: 260 });
      h.volley(c, "turtleSpark", 9, -180, 180, { size: 8, reach: 56, fall: 14, dur: 900, stagger: 320 });
    },
  },
});
```
