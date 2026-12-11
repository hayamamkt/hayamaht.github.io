+++
title = 'Dev Log: Opening Blender and Replacing Every Monster and Background in One Evening'
description = "Morning: clearing yesterday's to-do list, with 3D effects, a dragon that no longer looks like a horse, and a phone layout. Evening: my first time with Blender, starting with dice and a goblin and ending with every background and monster replaced."
slug = 'sigiroll-blender'
date = '2026-12-03T20:00:00+08:00'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', '3D', 'Blender']
image = 'mon_blender_all.jpg'
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making. The previous entry: [Settling on a Mixed Art Style, and Moving 70 Monsters into 3D in One Day](/en/p/sigiroll-3d-monsters/).

The last entry ended with three "next steps": redo the effects, polish a few monsters, and "**I'm still deciding whether to use Blender.**"

This morning I finished the first two. As for the third… I watched a few Blender videos in the evening and got itchy fingers. It went from "still deciding" to "**replace everything**."

## Morning: clearing the to-do list

### A 3D prep screen

The 3D version finally has a prep screen. Four tabs: **Go, Loadout, Forge, and Repair**, with the stage's 3D monster standing on top. Monsters you haven't met yet only show up as a **silhouette**, to keep a little mystery.

Everything works with the keyboard.

![The four tabs of the 3D prep screen. The scarecrow on the first tab hasn't been met yet, so it's just a silhouette](prep3d.jpg)

### All 58 effects are now 3D

Last time I said the symbol effects were still 2D pixel art and didn't fit the 3D scene. Today all **58 effects** (symbol effects and monster attacks) became small low-poly 3D models.

![Some of the 58 effects: bomb, chain, curse, eye, fire, lightning, hourglass, shield… all small 3D models now](fx3d.jpg)

### Monster polish: the dragon is no longer a horse 🐴

- **Mantis swordsman**: bigger head, bigger eyes, much more mantis-like.
- **Dragon**: rebuilt as a sitting dragon with a wide face, big horns, fangs, and a thick tail. **No longer a horse.** The horse you all spotted last time is officially retired.
- **Health bars**: now placed according to each monster's height, so they stop covering crowns.

![The rebuilt dragon (left) and a few other monsters I touched up, in pairs: idle on the left, attacking on the right](mon3d_fix.jpg)

I also added a **camera that looks down from above at an angle** (press C), which makes the whole battlefield easier to read. In the flat-color style, dice numbers, symbols, and skull stickers now have black outlines too. And the all-black bomb monster is now **dark blue-gray**, so you can finally see its outline.

![Left: dice numbers and symbols with outlines / Middle: the bomb in dark blue-gray, outline finally visible / Right: the angled overhead camera](lines_cam.jpg)

### Bug fixes, and "quiet screenshots"

- Dice occasionally **rolled out of the tray**. Fixed.
- Added "**quiet screenshots**": taking a screenshot no longer opens a window or grabs the keyboard. Before, every screenshot popped up a window and interrupted whatever I was doing on my computer. Very annoying 😤

### A phone layout

The game now **detects phone or desktop** and switches layouts automatically, and you can switch manually too. The phone layout has bigger buttons, and hints don't say things like "press C," since phones don't have keyboards.

![Phone layout: big buttons on top, "Roll Dice" and target arrows at the bottom. The rightmost shot is the desktop layout, with a manual switch in the top-right corner](phone.jpg)

(Honestly, I haven't tried it on a real phone yet. It's just my computer pretending to be a phone 📱)

## Evening: opening Blender for the first time

[Blender](https://www.blender.org/) is free 3D software. I'd watched a few Blender videos and really wanted to try it.

But I didn't sculpt everything vertex by vertex myself. I used **Blender MCP**, a tool that lets Claude operate Blender directly. I describe what I want, it builds it in Blender, and I look and ask for changes.

### First up: the goblin

The first models were **pastel dice and a goblin**.

Once the goblin was in the game, I noticed a problem: the model's pastel colors looked **blindingly white** under the game's lighting, like an overexposed photo. So the robe, belt, and blade went back to the game's original colors.

![Three goblins made in Blender: normal, dirty, and enraged, each shown idle and attacking](goblin_blender.jpg)

### All-new dice

The dice are now **pastel, rounded, and outlined in black**, and D4, D6, D8, D10, D12, and D20 each have their own shape. A few details:

- On a **D4**, you read the **corner pointing up**.
- On **D10 and above**, 6 and 9 get **a small dot after them** so you can't read them upside down (otherwise 6 and 9 would never stop arguing).

I also fixed an old problem: dice would **pass through walls** or **sink into the tray floor**. The cause was that when dice roll quietly in the background, each step jumped too far, sometimes right past a wall. Now they're calculated in small steps, and they stay in the tray.

![D4 to D20 rolled together: pastel, rounded, outlined. Look closely and you'll see the small dot after 6 and 9](dice_all.jpg)

### Scarecrow: old vs. new

The scarecrow got a Blender version too. I compared the old and new ones side by side and went with **the Blender one**.

![The Blender scarecrow: round body, big eyes, rosy cheeks, and the same plaid shirt and overalls](crow_blender.jpg)

### New backgrounds, low poly style

By this point I thought: let's make the backgrounds in Blender too, and go **low poly** (the faceted style where you can see the edges).

I also found a bug: in darker scenes, **some trees turned completely black**. The cause was that some faces on the code-built pine trees were **flipped inside out**, so the black outline covered the whole tree.

In the end, all seven scenes were rebuilt from **68 low-poly pieces made in Blender**.

![Before: the code-built backgrounds. In the first forest panel, a few trees in the back are completely black](bg_before.jpg)

![After: low-poly Blender backgrounds. Forest, snow, volcano, desert, beach, cave, and castle](bg_lowpoly.jpg)

### Slimes: body and puddle made separately

The slime and the Slime King got Blender versions too. The puddle on the ground **shouldn't bounce with the body**, so the body and the puddle are separate pieces that move on their own.

![The Blender slime: body and puddle are separate, so the puddle stays put when it bounces. Bottom right is the Slime King with its crown](slime_blender.jpg)

### Press B to change the scene

I asked, "How do I change the scene in battle?" and found out… **battles were always in the forest.** There was no way to change it 😅

So now there's a **B key**: press B during a battle to swap the background, and the fight just keeps going. Phones don't have keyboards, so the phone layout gets a "Change Scene" button.

![Press B to change the scene: same battle, background swapped from volcano to cave to forest. The phone layout has a "Change Scene" button in the top-right](biome_key.jpg)

### Two shadows? Remove one

I noticed monsters had **two shadows** under their feet: a real one, and a painted black circle. The circle is gone; only the real shadow is left.

## Every monster replaced with a Blender model

After the goblin, scarecrow, and slimes, there was no going back: **replace every monster.**

There are about 70 monsters. Sculpting them one by one would take until next year. So the code and Blender work together:

1. The game sends Blender each monster's **joints and part positions**.
2. Blender turns them into smooth models, **merges connected parts of the same color into one piece**, and wraps them in a black outline.
3. The finished model gets **attached back onto the original joints**.

The joints didn't change, so **none of the attack animations had to be rewritten**. Whether a monster spins or lunges, it still moves the same way with its new model.

Of course, it wasn't perfect on the first try. I went through the screenshots and fixed the odd ones, like **the knight's crooked shield** and **the sealer's missing black face**.

![Every monster in its Blender version (the mimic at the far right of the second row is before its rebuild)](mon_blender_all.jpg)

### Rebuilding the mimic: no eyes

The three mimics were rebuilt from a reference image: **wooden chest, iron frame, big fangs, purple tongue, keyhole**, and **no eyes**. The biggest one even gets a gold frame and a crown 👑 Without eyes, it looks more like an ordinary chest, and you only find out it bites when it opens.

One funny problem: the tongue used to flop around and, during attacks, **stab right into its own chest**. Now it only curls upward.

![The rebuilt mimics, no eyes. Top left: normal, top right: big, bottom left: giant (gold frame and crown), bottom right: attacking](mimic_blender.jpg)

## Today's decisions

- **All 3D monsters use Blender models, with black outlines.** This overturns yesterday's "no outlines on monsters": first the goblin was an exception, then everyone followed.
- **Backgrounds go low poly**, with visible edges, and keep their black outlines.
- **Battle scenes are changed with the B key**, not tied to the stage.
- **Mimics have no eyes.**

## What I learned today

- **Yesterday's decision can be overturned today**: "no outlines on monsters" lasted one day. If you find a better way, switch. No need to stick with it just to save face.
- **Let tools handle the repetitive work**: instead of sculpting 70 monsters one by one, hand Blender the joints and parts, and the animations carry over for free.
- **Check colors in the game**: a model that looks good in Blender doesn't necessarily look good under the game's lighting.
- **Asking "how do I change this?" often uncovers a hole**: I just wanted to change the scene, and found out battles were always in the forest.

## Next steps

- I haven't measured how smoothly it runs on phones and in the web build yet (the new monsters are about 12 MB).
- The 3D prep screen still needs **shard exchange, the bestiary, and the stage map**.
- The new 3D text hasn't been translated into English yet, and the 3D version isn't in the web build yet.
- Before the goblin attacks, **its knife is hidden behind its own hand**.
- The bomb monster's skull sticker and eyes are still textures, not models.

---

You can play the game on itch.io: <https://hayamamkt.itch.io/sigiroll-chronicles>. The current playable build is still 2D; the 3D work is a separate experiment and isn't in the game yet. If you try it, I'd love your feedback in [this survey](https://forms.gle/inYmWGE49dwsY4sH9) 🎲
