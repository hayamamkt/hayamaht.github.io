+++
title = 'Dev Log: I Want My Dice Game in 3D, but I Know Nothing About 3D'
description = 'Zero 3D experience. By making a few versions and picking, I worked my way from rolling dice to lighting and camera angles. I also tried AI image-to-3D, and well…'
slug = 'sigiroll-3d-style'
date = '2026-11-30T17:00:00+08:00'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', '3D']
image = 'sigiroll3d_low.png'
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making.

## The starting point: "Wait… this looks fun!"

I've been thinking about one thing lately: life moves so fast now that if something doesn't give you a little spark, you just won't touch it. That's true for me, and probably for players too.

So the very first impression of the game matters a lot. Ideally, it's:

> Wait… this game looks really fun!!

I decided to start with the game's **style**. I've always wanted to make it in 3D, but I have **zero 3D experience**. So let's begin with the simplest option: low poly (3D with very few faces, all sharp edges and angles).

## Step 1: Make just the dice 3D

Instead of turning the whole game into 3D at once, I picked the smallest piece: **the dice**.

Dice rolling across a table, bumping into each other, then settling down: that moment alone feels great, and it's a perfect "wait, what?" moment. The battle rules and UI stay untouched, so the risk is small.

The first version came together fast: a tray, three dice, press a key to throw them, and when they stop, the symbol on top shows up. Every model was built in code, with no image files at all.

It worked, but something felt **missing**.

## Step 2: Breaking down the "mini clay town"

I found an image on Pinterest I really liked: a tiny clay town that looks like a model sitting on a table.

After breaking it down, I realized it doesn't look good just because of "lighting and material". It's four things together:

1. **Tilt-shift blur**: the top and bottom of the image are blurry and the middle is sharp, so your eyes believe it's "a tiny model on a table". This is the most important one.
2. **Clay material**: matte, not shiny, with tiny bumps on the surface.
3. **Soft light**: warm light coming in at an angle, with soft-edged shadows.
4. **Lots of stuff, packed tight**: trees, houses, flowers, and paths fill the whole frame.

Following those four points, the second version looked much better: a little town, a river, and woods grew around the tray.

![Second version: a town, a river and woods around the tray](dice3d.webp)

## Step 3: Can't say what I want? Then pick

At this point I got stuck: it wasn't quite what I imagined, but I couldn't say what I *was* imagining either.

Later I realized that's normal. The feeling you want usually isn't something you figure out first and then build. You **look at a lot of things and slowly pick it out**.

So I had Claude build 4 completely different moods using the same tray:

- **Daytime town**: bright and cute
- **Night magic table**: candles, glowing crystals, a magic circle
- **Wooden board game**: cards, coins, game pieces, like friends gathered around a table
- **Pastel paper model**: soft colors, with trees made of folded paper cones

![One tray, four moods](dice3d_compare.webp)

Picking is so much easier than imagining. Even if you can't find your favorite, you quickly learn which ones are "not it".

## Step 4: Putting references on a whiteboard

Next, I pinned all the reference images I'd collected onto a whiteboard and wrote down why I liked each one:

- Monsters: **clay-toy-like** little 3D monsters, built from round shapes, with big eyes.
- Colors: bright and saturated, like the blues and greens of the sea and grass.
- Characters: I like the **black-outline, flat-color** look.
- Screen: portrait orientation, since I want to support phones later.

Once that was sorted, the direction was clear. I also spotted something to watch out for: **don't mix too many styles**. 2D outlined characters, 3D clay monsters, and low poly scenery together can easily look like a collage.

## Step 5: A portrait battle screen prototype

With a direction set, I made a small battle screen to test it:

- Portrait screen
- A 3D **Bomb Bug** on top (a monster already in the game: round orange body, a fuse on its head)
- The dice tray at the bottom
- Roll an attack symbol and it hits the monster: the monster flashes white, turns red, wobbles side to side, its HP bar drops, and when it's defeated it disappears with a "pop" and bounces back

![Portrait battle prototype (before the lighting work)](sigiroll3d_before.png)

I picked the Bomb Bug because it's already "a few circles stuck together", which makes it easy to turn into 3D. Turning red and having its spark grow when hit is also easy to show.

## Step 6: Trying AI image-to-3D

The code-built monster is cute, but compared to the "hand-sculpted clay toy" in the reference, it still falls short in two ways:

- **Shape**: the reference is sculpted, with natural curves and details; code can only stack spheres and cylinders.
- **Light**: the reference uses lighting that pro software spends a long time calculating. A game has to draw in real time, so many of those effects aren't available.

So I tried a few AI image-to-3D tools:

| Tool | Result |
|---|---|
| **Tripo** | The first try came out flat, like a cookie. A second try got the shape right, but **exporting costs money**, and the AI auto-coloring didn't look great. |
| **Meshy** (free plan) | Free to download, but the cheapest model is rougher, the surface is bumpy, and the face disappeared (because the face was only color painted on the image). |
| **Hunyuan3D** (Tencent) | Has a free web version you can download from. A backup option. |

I put the Meshy model into the game, added eyes, blush, and a mouth, and compared it side by side with the code-built version:

![The AI image-to-3D version](sigiroll3d_ai.png)

The verdict: **the AI version isn't better**.

But the trip wasn't wasted. I learned a few key things about AI image-to-3D:

- The image you feed it works best when it **has depth and is shot from a 45° angle**. Flat images tend to come out flat.
- Most free plans have limits: you can't download the newest models, your work has to be public, or you need to credit the source.
- Watch the face count. A 4.8-million-face model won't run in a game at all; around 10k–30k faces is about right.

## Step 7: The real problem is the light

Looking back at the code-built version, I kept feeling the "lighting is weird", but since I don't know 3D, that vague feeling was all I could say.

Broken down, the problems were roughly:

- **Only one light**: bright parts are very bright, dark parts are gray, and nothing feels solid.
- **The edge between light and shadow is too hard**: clay should fade gradually from light to dark.
- **No shadows under things**: they look like they're floating.
- **The background is too bright and neon**, stealing attention.

So I did two things:

1. **A custom clay material**: soft shading, a hint of warm color where light meets shadow (like light sinking into the clay), and a broad, matte highlight instead of a tiny plastic shine.
2. **The three-light setup used in toy photography**:
   - **Key light**: warm light from the upper front left, doing most of the shading.
   - **Fill light**: cool light from the front right, so the dark side isn't pitch black.
   - **Back light**: shining from straight behind, putting a bright rim around the outline so things "pop" off the background.

Tuning the light turned out much harder than I expected. It went wrong twice:

- **First try**: the back light also lit up the ground, and the whole screen blew out to white 😂 Making the back light hit only the monster and dice fixed it.
- **Second try**: the orange Bomb Bug turned **yellow**. The light was so strong the color "blew out", and the brightest parts drifted toward yellow-white. Switching to a different way of squeezing too-bright colors back into what a screen can show (AgX tone mapping) brought the orange back.

![After the lighting work](sigiroll3d.png)

(Scroll back up to Step 5 for the "before".)

## Step 8: Still too bright? Pick again

After all that, it still felt "a bit too bright, and the light still isn't quite right".

Instead of forcing an answer, I made 4 lighting setups side by side:

| Lighting | Feel |
|---|---|
| **Current** | Very bright; the ground is as bright as the monster, so the star doesn't stand out |
| **Warm afternoon** | Low-angled sun, long shadows, darker ground; the monster stands out most |
| **Soft studio** | Like a figure photo shoot: very soft light, faint shadows, bright but not harsh |
| **Dusk** | Low orange light with purple shadows |

![Four lighting setups side by side](sigiroll3d_lights.webp)

My answer: **the shadows of "warm afternoon" + the brightness of "soft studio"**.

It turns out you don't have to pick just one. **Mixing is a way of picking too.** Saying what you like about each version lets you build something closer to what you imagined.

![Left: warm afternoon / middle: mix / right: soft studio](sigiroll3d_mix.webp)

## Step 9: The light is right, now it's the camera

With the light mostly sorted, I compared it to the references again. The biggest gap was no longer the light, but:

1. **The camera is too high and the monster too small**: like looking down at a table from the ceiling, with the monster taking up a tiny part of the screen.
2. **The monster is too "clean"**: a few perfect spheres stuck together, missing the personality of a tilted pose, teeth, or little accessories.
3. **The scene is too empty**: you can't tell where this fight is happening.

Point 1 is the easiest to fix, so I started there, again with 3 camera angles to compare:

![Three cameras: original (high) / mid / low and close](sigiroll3d_cams.webp)

I picked **low and close**: the monster is biggest and most imposing, like it's standing right in front of you.

But lowering the camera brought new problems: the dice tray covered the monster's feet, and the labels on the dice overlapped. Moving the monster back, pulling the tray forward, and staggering the dice labels' heights finally made the layout work.

![The final "low and close" look](sigiroll3d_low.png)

## What I learned today

- **Not knowing is fine: pick instead**: when you can't say what you want, make a few totally different versions, then pick the closest one or cut the ones that are "obviously not it".
- **Being vague is fine too**: "the light feels weird" is actually useful. You can break the problems out one by one from there.
- **Try it free first**: while you're still finding direction, free tools are good enough for comparing.
- **Start with the smallest piece**: I didn't convert the whole game to 3D, just the dice and one monster. If it's wrong, it doesn't hurt.
- **Mixing is a way of picking too**: "A's shadows + B's brightness" is far easier than describing what you want from scratch.
- **Solving one problem reveals the next**: until the light was fixed, I hadn't even noticed the camera was too high. Peeling it back layer by layer beats trying to think of everything at once.

## Next steps

- **Give the monsters more personality**: the Bomb Bug is too clean; I need to think about adding details (a tilted pose, teeth, little accessories).
- **Give the battle scene a story**: you should be able to tell where the fight is happening at a glance.
- **Find more specific references**: the overall style direction is there; next I need references for battle screen composition and monster design.
- Decide whether characters will be 3D or black-outlined 2D, so the whole style stays consistent.
- Once that's settled, turn the other monsters into 3D too.

---

You can play the game on itch.io: <https://hayamamkt.itch.io/sigiroll-chronicles>. The current playable build is still 2D; the 3D work is a separate experiment and isn't in the game yet. If you try it, I'd love your feedback in [this survey](https://forms.gle/inYmWGE49dwsY4sH9) 🎲
