+++
title = 'Dev Log: Makeover Day at the Monster Clinic'
description = 'The scarecrow learns to glide, the slime turns into a see-through lava lamp, the dirty goblin cradles its stolen swords, the mimic pretends to be a plain old chest, and the Bomb Monster gets a head tilt and a bow-legged stance. Plus the desktop version finally lies down sideways.'
slug = 'sigiroll-monster-clinic'
date = '2026-12-08T21:30:00+08:00'
image = 'mimic_attack.jpg'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', '3D', 'Blender', 'Low Poly']
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making. The previous entry: [Seven Tries at the Skeleton, and Every Monster Goes Low Poly](/en/p/sigiroll-lowpoly/).

Yesterday I made a decision that sounded breezy and turned out to be brutal: **every monster goes low poly, and nobody bounces anymore.**

Easy to say. In practice it means dragging each monster into Blender one at a time, shaving off faces and redoing the animations. So today the monster cosmetic clinic was open for business. On the appointment list: the scarecrow, the slime, the mimic, the Bomb Monster, and one dirty goblin in need of a "deep clean." During the break I also turned the whole desktop version 90 degrees.

Next patient, please.

## Scarecrow: learning to glide

The scarecrow has a single wooden pole for a leg, and it used to hop everywhere. I tried two ways of moving: gliding along the ground, or hopping but landing flat. Gliding won.

Now it sways a little side to side as it moves, leans slightly toward where it's going, and holds its arms out like it's on a balance beam. The bottom of the pole never leaves the ground. It looks like a scarecrow on ice skates, and it's oddly elegant.

On the model side, every face is flat and the circles have a third as many segments. The tricky part was the face: the eyes, blush and stitched mouth used to sit on a smooth round head. Once the head had hard edges, the features got poked through by corners or floated in midair. I ended up "projecting" the face onto the flat head, and it finally sat where it should.

![The scarecrow next to the goblin](scarecrow_pair.jpg)

## Intermission: desktop version, lie down

This part is my confession. The desktop version I made on 12/3 was really just the portrait phone screen placed in the middle with a few buttons hidden. **That's not a desktop version. That's a phone version sitting on a desk.**

So now it's official: the phone version stays portrait at 720×1280, the desktop version is landscape at 1280×720, and each has its own layout and controls.

The whole battle screen got rearranged: monster info in the bottom right, HP in the bottom left, dice cards in four columns, a horizontal tray, and the results window and stage list in the middle. Pressing O to switch between phone and desktop rotates the window too, which feels a lot like turning your phone sideways.

![Desktop: looking at the monster](pc_1.jpg)
![Desktop: picking dice](pc_2.jpg)

Once battle looked right, the prep screens went landscape as well: on the departure page the monster stands on the left and the stage list is on the right; on the forge page the preview is on the left and you pick material, shape and symbol on the right. With two columns spread out, it finally feels like playing a game on a computer.

![Desktop prep screen: departure](prep_pc_1.jpg)
![Desktop prep screen: forge](prep_pc_3.jpg)

## Slime: a breathing lava lamp

The slime was the most soothing one today. I gave it reference images (tiny black bean eyes, an ω cat mouth, pink blush) and sketched the body shape on a whiteboard: the sides bulge out, then curve back in to touch the ground, like a piece of mochi.

The big change: **the body is now see-through**, so you can look inside:

- A big core (about 70% of the body, sitting low) that slowly changes shape like a lava lamp.
- Little bubbles that keep floating up, vanish at the top, and come back from the bottom.

I also added three expressions: angry when attacking (slanted brows, mouth turned down), "> <" with a wavy mouth when hurt, and "X X" with an open mouth when it dies. The face-swapping code got pulled out so every monster can share it, which makes future expressions much easier.

![Normal](slime_1.jpg) ![Angry](slime_4.jpg) ![Hurt](slime_5.jpg)

A small hiccup: I got the draw order wrong at first, so the puddle on the ground covered the core and the outline turned blue. Ordering it "body → puddle → outline" fixed it. Anything see-through is a diva.

## Dirty goblin: filthy, with personality

The dirty goblin's "dirt" used to be a few brown balls stuck to its body. Honestly, they looked more like chocolate chips than dirt.

This time I redefined dirty, all four ways at once:

- Grime smeared on its face.
- Patched shirt and worn-out clothes (more yellow and dull), with jagged holes in the sleeves and shorts.
- Three flies circling its head.
- Green stink lines drifting off its body.

But I wanted more than dirty. I wanted **personality**. The idea: this guy absolutely treasures its swords, which it stole from who knows where. Each battle it picks one at random:

| Sword | Grip | Skill |
|---|---|---|
| Dagger | Reverse grip | Combo |
| Longsword | Normal grip | Triple strike (sweep, backswing, jumping chop; all three moves are different) |
| Greatsword | Taller than itself, dragged along the ground with both hands, keeps glancing back at it | Greatsword Slam: drops you to 1 HP, can't be blocked |

![Dragging the greatsword and checking on it](gob_great.jpg)
![Longsword triple strike](gob_long_skill.jpg)

My favorite is the Greatsword Slam: the sword goes upright → falls forward onto you → **the goblin quickly crouches to check whether the sword is okay, and gives it a little pat** → then drags it back. You just got knocked down to 1 HP, and all it cares about is the sword. Very goblin.

![Greatsword Slam, followed by a pat for the sword](gob_great_skill.jpg)

### Clipping, come out of there

A sword that long will obviously stab into its own head when raised. To catch the clipping, I built a frame-by-frame check that measures how deep the greatsword goes into the head, ears and body. The fixes: raise the sword to the front right, tilt the head a bit to the left, and when the sword moves from back to front, swing it around the right side first.

The result: idle, walk, skill, hurt, death, **zero frames of clipping**. Seeing that zero felt amazing.

I also fixed a few death-related problems:

- It mysteriously shrank when dying (it was mixing in the shared death animation). Not anymore.
- The flies kept circling its head after death. Now they scatter and fly away (flies are the most practical creatures there are).
- The dagger and longsword spin twice through the air and stick point-down in the ground, wobbling.
- With the greatsword, it falls backward hugging the sword → the sword lands across its own belly → all four limbs jolt up and twitch.

![Longsword death: blade stuck in the ground, flies leaving](gob_long_die.jpg)
![Greatsword death](gob_great_die.jpg)

Crushed by your beloved sword. In a way, that's a fitting end.

## Mimic: just a normal chest, honest

The first low poly version simply reduced the original model, and after seeing it I wanted to change the animations. Isn't the whole point of a mimic that it looks harmless?

So now the mimic:

- **Idle**: a plain chest that doesn't move. Teeth hidden. It can't even walk.
- **Attack**: the lid opens → a blob of darkness swells inside its mouth → two red eyes light up → a segmented tongue thrashes around, spraying drool that drips onto the ground.
- **Death**: the red glow flickers out → the tongue rolls out → the lid slams shut on it → the tongue slowly spreads out on the ground as the drool puddle grows.

The tongue is split into 9 segments so it can flail this disgustingly (that's a compliment). I also had one small rule: everything behind the eyes must be solid black. If the eyes float in midair, it goes from "scary" to "funny."

![Mimic: from plain chest to drooling mouth](mimic_attack.jpg)
![Mimic death: the lid clamps the tongue](mimic_die.jpg)

## Bomb Monster: the head tilt

The last patient was the Bomb Monster. The change list read like a styling session:

- The lid and fuse tilt 30 degrees to the right, **but the face stays straight** (the skull, eye patch and eyes don't tilt).
- A thicker fuse: a twisted, five-sided tube.
- Bow-legged feet.

At idle, the fuse sways side to side, and it shakes extra fast during the countdown. To attack, it pulls a leg all the way back, leans its body forward, then kicks: the whole thing tips back, lunges forward, hops, and wobbles when it lands.

![Bomb Monster kick](bomber_attack.jpg)

The kick had a problem: the top of the leg poked out of the back of the body, like a broken bone. The fix was splitting the leg in two. The lower half with the shoe does the kicking, and the upper half rotates the opposite way so it always stays straight inside the body. To catch issues like this, I added a side-view option to the screenshot tool.

The Bomb Monster King's crown went low poly too. Head tilt + bow legs + crown gives it a real "I'm a big deal, my legs are just a little short" energy.

![The Bomb Monster and the Bomb Monster King](bomber_pair.jpg)

## Today's decisions

- Scarecrow movement: glide with the pole on the ground, no hopping.
- Phone = portrait 720×1280; desktop = landscape 1280×720, each with its own layout and controls.
- Attack, hurt and death all get their own expressions.
- The dirty goblin treasures its stolen swords and picks one at random each battle; the sword skill replaces its regular attack.
- The mimic is a plain chest that doesn't walk; it only shows its true face when it opens up.

## What's next

Four makeovers plus one full goblin overhaul is pretty good progress for a day. But there are still patients in the waiting room: the treant, the rock golem, the gargoyle, the mushroom... none of them are low poly yet. One at a time.

The other big task is **packaging the 3D into the web version**. So far the 3D only runs on my computer. I haven't tried the web version or a real phone, including today's portrait/landscape switch. Once it's packaged, I'll find out what surprises (or scares) the phone has in store.

That's it for today. I'm going to go check whether that goblin has been polishing its sword 🗡️

---

You can try the game on itch.io: <https://hayamamkt.itch.io/sigiroll-chronicles>. The current demo is still the 2D version. The 3D work is a separate experiment and isn't in the game yet. If you play it, I'd love to hear what you think in [the survey](https://forms.gle/inYmWGE49dwsY4sH9) 🎲
