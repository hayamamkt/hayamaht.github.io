+++
title = 'Prototype: Building a Dress-Up Girl in Code'
description = 'I wanted to see whether I could build a character in Blender from a three-view sheet. It turned into a twin-tailed girl with adjustable height, face shape, hair, outfits and eight expressions, who can run, jump and climb walls in an empty test scene.'
slug = 'dressup-girl'
date = '2026-12-12T19:30:00+08:00'
image = 'girl_new.jpg'
categories = ['Game Development']
tags = ['Prototype', '3D', 'Blender', 'Godot', 'Shader', 'Character']
+++

> This translation is an AI draft and may read a little awkwardly.

Today I gave the dice monsters a day off and played with something else: **given a three-view sheet, can I build a character in Blender?**

Once she existed, I wondered: could I drop her into Godot and walk her around, make her jump, climb a wall? Once she was walking, I wondered: could players adjust her looks, like the character creator at the start of a mobile game?

One question led to the next, and by evening there was a twin-tailed girl.

![The dress-up screen](girl_new.jpg)

## Starting with a reference sheet for practice

I started from a reference image just to practice and see whether building a person in code would work at all. It did, but that image was someone else's drawing, so it couldn't become my own character. Before noon I'd redesigned her completely:

- **Twin tails**, a **dice hair clip**, a **dice skirt** and short boots.
- New proportions too: bigger head, shorter body and legs, short arms. A bit more chibi.

The whole character is "written" in Python inside Blender, not sculpted with a mouse. The upside: changing proportions means changing a few numbers. The downside: sometimes you change one number and the chin ends up at the ears.

## Dress-up: one skeleton, every outfit fits

The dress-up screen lets you change height, build, face shape, eyes, eye color, mouth, hair, hair color, skin tone, outfit, outfit color and hat. Can't decide? Press R for a random look.

A few small design choices:

- **Recoloring needs no new model**: the model only stores "which zone is this, and how light or dark." The shader multiplies in the color at the end. Want blue hair? No need to build the hair again.
- **Height and build change the bones**: clothes follow the same skeleton, so when her body changes, the clothes still fit. No need to redo every outfit.
- **New clothes are easy to add**: make one more piece in Blender and add one row to a table.

## Eight expressions

The eyes, mouth and eyebrows aren't textures. The shader "draws" them right onto the face. Press 1–8 to switch: neutral, happy, laughing, angry, sad, surprised, sleepy and shy.

![Eight expressions; each row uses different eyes, mouth, hair and skin tone](girl_moods.jpg)

My favorite is the "sleepy" column. Every one of them looks like "please, just let me clock out."

This part had its own mishap: I spotted a thin line under her ears that made her look like an alien wearing a human mask 👽 The cause was an edge calculation in the shader that only ran in some places, so it came out wrong at the boundary. Running it everywhere made the line disappear. While I was at it, the jaw now slopes up toward the ears and the neck is thicker, so she looks less alien.

## New hairstyle

Later I looked down at her from above and found a gap in the middle of her hair. The hairstyle also felt off: pointy on top, with a big triangle of exposed forehead.

The gap had a simple cause: the top ring of the hair was never closed. Pinching it into a single point fixed it. I rebuilt the hairstyle too, and now giving it "a ring of hair-tip heights" is enough to make new bangs.

![The new hairstyle in the empty test scene](girl_hair.jpg)

I also tried lighting: highlights, shadows, hair shine, darker strands. In the end I liked the original flat look better and took it all out. Sometimes less is more.

## Running, jumping and climbing in the test scene

The test scene is bare bones: a floor, a few steps and a blue wall. WASD to walk, Shift to run, Space to jump. Keep walking into the blue wall and she climbs it.

Running was redone twice:

1. **The first version looked like speed-walking**: one foot was always stuck to the ground. Now both feet leave the ground, the body dips when a foot lands and rises when she's in the air, so it finally reads as running.
2. **The arms looked strange from the front and back**: the forearms kept swinging outward. Now I tell the hands directly where to point, which is much smoother.

Then I noticed she **jittered while walking**. I found three causes:

- The game updates positions 60 times a second, but the screen draws more often, so the distance between her and the camera kept jumping back and forth.
- Her body height jumped the moment heel switched to toe.
- The animation held one extra frame when it looped.

After the fixes she stopped jittering. I also made the shoes fit properly: the toes used to be too long and pushed her whole body up.

The last one was "the missing hands": from the side, her hands disappeared into her skirt. The skirt flares out, but her arms hung too straight and poked about 8 cm into it. Angling the arms out a little fixed it; if I make a puffier skirt later, I'll adjust that angle.

![Checking from every angle whether the skirt eats her hands](girl_arms.jpg)

To avoid more mishaps, the tests now also capture views from above, at an angle and from below, plus standing, walking, running and wall-climbing for slim, regular and chubby builds. Any future gap or clipping will show up at a glance.

## Bonus: exporting the Mimic for my website

In the evening I also exported the Mimic from [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/) as a 3D file that "looks exactly like it does in the game," to use on my own website. Its idle, hop, bite and open-mouth animations are packed into the file, so the website can just play them. I left out the drool. The website doesn't need to be that realistic.

![The Mimic's 3D file and a few of its animations](mimic_glb.jpg)

## Still to do

- When she runs, her arm swings forward and brushes a twin tail.
- Height and build only change her looks; run speed and jump height stay the same. (A short girl jumping as high as a tall one feels a little unfair.)
- Controller and web build haven't been tested yet.

I don't know yet what this girl will become. For now her look is settled. Tomorrow is another day.
