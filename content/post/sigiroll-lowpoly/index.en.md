+++
title = 'Dev Log: Seven Tries at the Skeleton, and Every Monster Goes Low Poly'
description = "Rebuilding yesterday's failed skeleton: a man-eating flower helmet, a sword and shield, and a tour through vinyl-toy shading, baked shadows and baked lighting before landing on the same low poly look as the backgrounds. The hedgehog and goblin followed, and the goblin learned to steal."
slug = 'sigiroll-lowpoly'
date = '2026-12-07T18:45:00+08:00'
image = 'skel_low_face.jpg'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', '3D', 'Blender', 'Low Poly']
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making. The previous entry: [Squishing the Hedgehog into Mochi, and a Skeleton That Flopped](/en/p/sigiroll-hedgehog/).

Yesterday, my verdict on the skeleton was "this doesn't work at all." So today's mission was simple: **save the skeleton**.

Somewhere along the way, I ended up changing the art style of every monster in the game 💀

## The Skeleton: From Holding a Flower to Wearing One

In the first version, the skeleton carried a man-eating flower in its hand. Today I changed direction: **the flower became the skeleton's helmet**.

- The flower's two jaws wrap around the whole skull, like a racing helmet. There are leaves on both sides of the top and a row of dinosaur spikes down the back.
- The flower's tongue sticks out beside the neck and wraps around it like a **scarf**, with the tip swaying.
- The stem comes down from the back of the head, coils twice around the spine, then trails along the ground.
- The skeleton itself: a big skull, a rib cage, a pelvis, a sword in the left hand, a round wooden shield in the right, iron pauldrons, a belt and leather boots.

The animations came along too:

- **Attack**: the body twists toward the sword arm, the sword pulls back, then sweeps across. The flower on its head opens wide and snaps shut.
- **Guard** (a new move): the shield goes up in front of the chest, the flower's mouth closes, the tongue pulls back, and a red light appears in the gap between the jaws, sliding back and forth with a trail behind it. Yes, exactly like that talking car from the '80s 🚗

![Skeleton, version 3](skeleton_v3.jpg)

I was happy with this version, with one note: no white highlights in the eyes. Just dark, empty sockets.

## A Round of Trying to Look "Fancier"

The design was settled, so next came the material. I had a photo of a vinyl skeleton toy and asked whether we could make it look like that. That started a whole series of experiments.

### The Toy Photo Look

New lighting and materials: no black outlines, matte vinyl, a light gray background, and a key light from the upper left front. It looked much more three-dimensional, but one thing was missing: **shadows in the crevices**. The darkness between the ribs and around the eye sockets is something the game can't calculate on its own.

![Toy photo test](skeleton_figure.jpg)

### Baking the Shadows in Blender

So we calculated them in Blender first and "baked" them into the model's colors. The ribs, legs and face all got their shadows, and it looked more like a toy.

![Toy photo + baked shadows](skeleton_figure_ao.jpg)

But I felt the face didn't match the reference, and the shadows looked dirty. We tuned the bake, lightened it, and reshaped the teeth and nose...

![Face reshaped to match the reference](skeleton_face.jpg)

Still weird.

### Baking All the Lighting

Then I asked: does the lighting I set up in Blender survive the export to Godot?

The answer is **no**. The model file only carries shape and color. Godot lights everything again from scratch, and more simply. So we set up a little photo studio in Blender with three big soft lights and baked the whole lighting result into the model.

![Rendered in Blender](skel_blender_preview.jpg)
![Baked lighting in the game](skel_lit_face.jpg)

That looked great, but the light was "painted on." When the monster turns around, the bright side turns with it. It doesn't flash a different color when hit, either.

### Three-Point Lighting

In the end, a compromise: Blender bakes only the crevice shadows, and Godot does the lighting itself (key light, fill light, back light, plus a faint light from below as a bounce off the floor). The light is real, so turning, getting hit and changing expressions all work normally.

![Three-point lighting + baked shadows](skel_3pt_face.jpg)

After all that, my verdict was still: **the vinyl look feels off**.

## Fine... Let's Go Low Poly

The backgrounds were already low poly, all flat faces. So why not try the skeleton in low poly too?

The first attempt just reduced the polygons on the existing model. The style was right, but the body looked dirty, the sword got squashed thin, and the face was still weird. My call: don't reduce it, **remake it properly**.

So the new approach builds the model with few faces from the start, every face flat. The faces come out neat, not messy like a reduced mesh. The face was reshaped from the reference too: big round eyes set a bit farther apart, a bigger nose, and four big rounded-square teeth right under the nose.

![Low poly (remade)](skel_low_face.jpg)

That's it! After a long detour, the skeleton finally looked the way it should.

### No Jelly Bounce for the Skeleton

Only yesterday I'd decided that "everything is soft," and today the skeleton broke the rule: it should be **stiff, standing still, not wobbling around**.

- No squashing, and no jelly wobble when hit.
- Idle is just **slightly bent knees bobbing up and down**. That meant splitting the leg into thigh, shin and ankle joints.
- At first the knee bend was too small to notice when zoomed out, so I made it bigger.
- With the bigger bend, the skeleton looked like it was slowly sinking into the floor: as the shin bent back, the boot tilted with it and the toe poked into the ground. An ankle joint fixed that, so the boots always stay flat.
- The stem trailing on the ground also floated up and down with the body, which looked odd. So the stem was split in two: the part around the spine follows the body, and the part on the ground stays on the ground.

![Slightly bent knees (side view)](skel_knee_side.jpg)

### Real Holes

Then I noticed the eyes and nostrils looked **stuck on**.

So we carved them for real: in Blender, one shape cuts into the skull to make proper eye sockets and nostrils. The expressions changed to match. Angry is a piece of bone slanting over the top half of the holes; hit and dead fill the holes back in first, then draw > < and X X on top.

![Real holes](skel_holes.jpg)

## The Hedgehog Goes Low Poly Too

With the skeleton done, I put it side by side with the hedgehog.

![Low poly hedgehog and skeleton](hog_low_pair.jpg)

One look at the pair made it clear: **every monster should be low poly**. The mochi hedgehog I'd only just finished yesterday had to change too. I was a little worried it wouldn't look as good, but after trying it, I liked it.

- Like the skeleton, it's built with few faces from the start, and the face, eyes and spikes sit on the flat body.
- No vinyl shine, no jelly bounce. It doesn't hop while idle anymore. Its feet stay on the ground and it just breathes gently.
- **Walking**: it used to hop along, which looked unnatural. Now its legs step in diagonal pairs, like a puppy trotting.

After seeing the hedgehog's new walk, the skeleton switched to a normal walk too: legs stepping forward in turn, arms swinging opposite the legs, and the trailing stem still stuck to the ground.

### Goodbye, Dice Pips

Yesterday, rule #1 of the "Sigiroll style" was **dice pips**: dice dots somewhere on each monster, like a birthmark.

Today I saw them on the skeleton and said: **they look like a birthmark, and not in a good way**. So the dice pips came off every monster. A rule from yesterday, already deleted today 🫠

## The Goblin: Rebuilt from Three References, and Now It Steals

Last up was the goblin. The first version was just a reduced-polygon copy of the old one, but I wanted a goblin with **more personality**, so I gave it three reference images and changed things bit by bit.

- Big round eyes (no highlights, no blush) and a wide grin with sharp teeth.
- A red-orange hood with leather trim, silver studs and a point at the back.
- Big, wide pointed ears poking out of both sides of the hood, with gold earrings.
- A short-sleeved shirt, a cloth over the shoulder, a diagonal strap, blue shorts and pointy shoes.

Its stance has some drama: **standing sideways, feet apart in a slight crouch, both hands raised in front of its chest**, head turned to glare at you, with a dagger held in a reverse grip in its right hand. Its attack is a backhand slash.

![Low poly goblin](goblin_low.jpg)

### New Move: Steal

The goblin gained a new move, "Steal":

1. It crouches and vanishes with a whoosh, leaving a burst of cartoon leaves floating down.
2. It pops back in an instant.
3. **Success**: one hand on its hip, a cocky stance, the other hand holding up a sparkling gem, eyes half-closed and smug.
4. **Failure**: covered in soot, with gray patches on its face, head hanging, ears drooping and smoke rising from its head.

![Steal: success and failure](goblin_steal.jpg)

The failure pose is my favorite thing from today.

## Today's Decisions

- **Every monster goes low poly**: built with few faces from the start, flat faces, no vinyl look, no jelly bounce. One at a time; so far the skeleton, hedgehog and goblin are done.
- **No dice pips** on any monster.
- Anything touching the ground (feet, trailing stems, tails) must not float with the body or poke into the floor.
- Everyone walks normally, no hopping.
- The skeleton's signature is the **man-eating flower helmet**, with the tongue as a scarf. Guarding means the mouth closes and a red light sweeps back and forth.
- The goblin's steal has success and failure versions. What it steals will be decided some other way; the animation just needs something shiny.

## Next Steps

- How the skeleton should move when attacking, getting hit and dying. I still need to think about it.
- The skeleton's rank gear (red scarf, military cap) clashed with the new design, so it's gone for now. I need a new way to tell the ranks apart.
- At the middle of the slash, the sword points straight at the camera and looks very short. Maybe a slash trail would help.
- When the goblin actually steals in battle, it should play the steal animation, with success or failure tied to the battle result.
- Keep converting the rest of the monsters to low poly.

---

You can try the game on itch.io: <https://hayamamkt.itch.io/sigiroll-chronicles>. The current demo is still the 2D version. The 3D work is a separate experiment and isn't in the game yet. If you play it, I'd love to hear what you think in [the survey](https://forms.gle/inYmWGE49dwsY4sH9) 🎲
