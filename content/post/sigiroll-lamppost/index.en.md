+++
title = 'Dev Log: The Lamppost Clocks In, and Every Slime Gets a Core'
description = 'A new enemy, the Lamppost, shows up: a cast-iron post with a gas lamp box and a face painted on the glass. In the afternoon I reshuffled the material unlock order, and slimes became "one for every material", told apart by the core in their belly.'
slug = 'sigiroll-lamppost'
date = '2026-12-19T21:00:00+08:00'
image = 'lamppost_walk.jpg'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', '3D', 'Low Poly', 'Game Design']
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making. The previous entry: [Until You Win, It Still Counts as a First Encounter](/en/p/sigiroll-until-you-win/).

Two things today: in the morning a new enemy clocked in for work, and in the afternoon the slime family went through a big census.

## New enemy: the Lamppost

I settled its look and moves back on 12/16 and said I'd start today. The goal was "you can see it and fight it" first, and polish later.

### The look

In the end I mixed two designs: a **cast-iron ornate post** (hexagonal base, an ornate ball, a ring, four little leaves, a flared bracket) topped with a **four-pane gas lamp box**, a small pointed cap, and a tiny gold ball on the tip. The face is painted right on the front glass. Low-poly as usual, all chunky.

![The Lamppost: front, spin, attack, hurt, death](lamppost_look.jpg)

### The moves

- **Walk**: a ring of thin legs grows out from under the base and rolls along like a wheel, and it carries a red-and-white balance pole. A lamppost on the move needs to keep its balance. Makes sense, right?
- **Attack**: it leans back, charges up its light, and then *flash*.
- **Death**: it breaks apart from the base up, one section at a time. The lamp box freezes in midair for a beat before dropping and shattering.

![Walk: legs roll like a wheel, holding a red-and-white balance pole](lamppost_walk.jpg)

![Attack: leans back to charge, then flashes](lamppost_attack.jpg)

![Death: crumbles section by section, the lamp box falls last](lamppost_die.jpg)

### What does it do?

The battle rules... are a secret for now 🤫 All I'll say is that it's the first monster in the game with this kind of trick, so when the lamp box starts acting up, stay on your guard.

Besides 3D, I also drew a 2D version (flat, cute style). It was merged into the main line in the afternoon; I'll keep fixing it from there.

## Material unlock order: the monsters need to line up again

A few days ago I changed the rules to "you start with wood only, and a material unlocks when you beat a monster that drops it". That's when the trouble started: the monster order on the map was based on the old idea, and it no longer fit.

The clearest example was the Crystal Slime. It showed up in the very first ring with a high threshold, while all you had were wood dice, so you could barely scratch it. Its path now comes after the Small Rock Monster, so you get stone dice before taking it on, and the bosses further down the line all moved back one ring.

## Slimes: one for every material

While reordering things, I realized I didn't want slimes to stand for "crystal" only. The slime is this game's mascot monster. It should show up everywhere.

So now **every material has its own slime**, told apart by the "core" in its belly:

- Wood core: a little sprouting log
- Stone core: a chunk of rock
- Iron core: a nut
- Crystal core: a diamond-shaped crystal (the old Crystal Slime)
- Bone core: a small bone
- Gold core: a coin (the old Slime King)
- Obsidian core: a sharp shard

Wood, Stone, Iron, Bone and Obsidian are the five newcomers, each with a stage of its own on a side path off the main route. The two old ones just got a new backstory, so old saves are fine. Each core also gives its slime a bit of personality, and that's a secret too.

![2D: Crystal, Wood, Stone, Iron, Bone, Obsidian, Slime King](slime_cores_slimes2d.jpg)

In 3D they're all the same model for now, with a different color set for the body and the core. The colors look a bit faint in the pastel scenes, so later each core could get its own shape.

![The 3D slime family: idle and attacking](slime_cores_mon3d_sheet.jpg)

## Letting the computer play a few rounds

Once the new slimes were in, I had the computer play some battles automatically to check their strength, comparing each one with its neighbors in the same ring. Wood, Iron and Crystal were just right. Stone, Bone and Obsidian were too soft and got beaten up badly.

The fun part: adding HP alone didn't help. A monster that doesn't hit hard is just a sturdier punching bag. What finally gave them some bite was one extra attack die each.

## Still to do

- The Lamppost still needs work. Some details got placeholder values until I can playtest.
- The Crystal Slime's new path runs through the goblin area, so its spot on the map might move.
- I'd like each 3D core to get its own shape later.

Today's takeaway: a lamppost is supposed to light up the road. Now it's blocking it 💡

---

You can try the game on itch.io: <https://hayamamkt.itch.io/sigiroll-chronicles>. The current demo is still the 2D version. The 3D work is a separate experiment and isn't in the game yet. If you play it, I'd love to hear what you think in [the survey](https://forms.gle/inYmWGE49dwsY4sH9) 🎲
