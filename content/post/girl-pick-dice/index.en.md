+++
title = 'The Girl Learns to Crouch, and to Pick Up Dice'
description = "One move at a time: first she learns to crouch, then to pick things up, and finally she really picks the dice off the ground and walks around with them. On the Sigiroll side, yesterday's First Encounter rules made it into the game."
slug = 'girl-pick-dice'
date = '2026-12-16T19:00:00+08:00'
image = 'dice_hold.jpg'
categories = ['Game Development']
tags = ['Prototype', '3D', 'Blender', 'Godot', 'Character', 'Animation', 'Sigiroll Chronicles']
+++

> This translation is an AI draft and may read a little awkwardly.

A few days ago the girl learned to [run, jump and climb walls](/en/p/dressup-girl/), and to [ride a bike](/en/p/bike-friends/). Today I taught her some smaller moves.

The rule is simple: **one move at a time. Once a move is done, I take a look, and only after I say OK do we start the next one.** Just like teaching a little kid: don't cram too much in at once.

## Lesson 1: Crouch

Hold Ctrl (left trigger on a gamepad) to crouch, let go to stand back up. Her grown-up friends learned it too.

![Crouching: top to bottom is standing, half crouched, fully crouched; left to right are three angles](crouch_sheet.jpg)

The animation only covers "stand → fully crouched." In the game it plays to the end and holds, and standing up just plays it backward. Simple, and it looks natural.

The scariest thing about crouching is **feet sliding on the floor**: the body goes down and drags the feet along, like she's ice skating. This time, every frame lowers her hips until her feet just touch the ground, and shifts her forward or back a little so her ankles stay put.

![Crouching in the game](crouch_godot.jpg)

I checked it. OK. Next lesson.

## Lesson 2: Pick things up

Press G (right trigger on a gamepad): crouch → right hand reaches to the ground in front of her toes, left hand on her knee → stand up holding the thing at her chest → back to standing.

![Picking something up: each row is one angle, left to right is the motion](pick_sheet.jpg)

This lesson had a pitfall: **when her body leaned forward, her hanging arms swung backward.** The arms' direction turns together with the body, so when she bent over, her arms got dragged behind her, like some weird stretching routine.

The fix: first subtract the bend, then work out where the arm should point. Now her hand reaches forward like it should.

![Picking something up in the game](pick_godot.jpg)

But at this point her hand was empty. She was only acting out picking something up. After watching it I said: if you're going to pick something up, really pick it up.

## Lesson 3: Actually pick up the dice

Now there are three dice on the ground in the test area. Walk up to one and press G, and she turns toward it and picks it up. You can walk around holding it, and pressing G again puts it back down.

![Holding a die in her right hand](dice_hold.jpg)

A small detail: the die is only picked up or put down at the 42% mark of the animation, the moment her hand touches the ground. While she's holding it, it follows her right palm every frame. Grab it too early and the die flies into her hand from mid-air; too late and her hand comes back while the die is still on the ground. Both are awkward.

## Sigiroll: thought up yesterday, built today

Over in [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), [the First Encounter rules I worked out yesterday](/en/p/sigiroll-first-look/) are now in the 2D version:

- For monsters you haven't met, Threshold and HP become clearer in three stages. If any of your dice rolled against it this turn, it moves up one stage at the end of the turn.
- First Encounter challenges are in (details secret).
- The Eye symbol's two new hidden effects are done too, bringing the hidden effects from 33 to 35.
- The dice help text no longer says the old "max 3 dice." You can now throw as many as you like in a turn.

The Tower rules were also finalized and written into the design doc, which changed how several monster moves work. More on that once it's in the game 🤫

In the evening I merged both lines of work back into the main branch and tidied up the project: a 450 MB nature asset pack was way too chunky, so it stays out of git.

## Not done yet

- "Heavy moves get a warning on turn one" and "see who acts first" aren't in the game yet.
- A few First Encounter details are still being worked out, like whether losing the first fight means you miss the challenge.

The girl learned three things today, and every one of them passed my inspection. She's better behaved than I was as a kid.
