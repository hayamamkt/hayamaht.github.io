+++
title = 'The Girl Has Friends Now, Plus Two Bikes'
description = 'A few friends joined her in the empty test scene, along with a big bike and a small one. You can switch characters, get on and off, pedal and steer. And when the bike stops, she finally stays sitting on the saddle.'
slug = 'bike-friends'
date = '2026-12-14T20:05:00+08:00'
image = 'family.jpg'
categories = ['Game Development']
tags = ['Prototype', '3D', 'Blender', 'Godot', 'Cycling', 'Character']
+++

> This translation is an AI draft and may read a little awkwardly.

Yesterday I let the little girl ride a bike on the island at hayama.one. Today I went the other way: **no island this time. I brought the bike back to her own empty test scene.**

Riding alone is a bit lonely, though, so I found her a few friends while I was at it.

![Four friends, two bikes](family.jpg)

## A big bike and a small one

I handed over a picture of a bike and said I wanted to ride it around the test scene, **in both a big size and a small size**. The friends come in different heights, after all. I couldn't make everyone squeeze onto one kids' bike.

Like the girl, the bike is "written" in Blender with Python, little front basket included. To raise or lower the saddle or handlebars, you just change two numbers.

The riding pose isn't a pre-made animation either. It's calculated every frame: hands stay on the handlebars, feet follow the pedals, and the body leans when the bike turns.

## Controls

- **T** switch character
- **B** get on / get off
- **W** pedal, **S** brake, **A D** steer
- **Shift** ride faster

![Riding the bike](bike_ride.jpg)

## Butt on the saddle, please

While playing, I noticed something: **as soon as the bike stopped, her butt left the saddle.** She'd stand next to the bike with a foot down and her hands still on the handlebars, like a kid who has just learned to ride and doesn't quite dare to sit on it yet.

Cute, but wrong. So now:

- She stays sitting on the saddle.
- The bike tilts a little to one side.
- One foot reaches out to touch the ground.

That's the "just waiting at a red light" look.

Fixing that created a new problem: on the big bike, her foot couldn't reach the ground. The fix was the same as yesterday. Instead of stretching the rider, I **lowered the saddle**.

## What the friends look like

I picked the friends' looks after lining up several versions side by side and actually running around with them. One wears a striped top, another a T-shirt with a dice print. Standing together, they finally look like a bunch of kids who met up to go riding.

## Not done yet

- Some early test models aren't used anymore. I'll decide later whether to clean them up.
- There's also a small feature on a key that I didn't touch today. I'll pick it up later.

Today's progress: she doesn't have to ride alone anymore 🚲
