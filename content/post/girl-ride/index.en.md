+++
title = "Yesterday's Girl Goes Bike Riding on the hayama.one Island"
description = 'I put the twin-tailed girl I built with code yesterday on the bike on the hayama.one island: hands on the handlebars, feet on the pedals, a foot down when she stops, and pigtails flying behind her. For now it only runs on my own computer.'
slug = 'girl-ride'
date = '2026-12-13T17:50:00+08:00'
image = 'girl_ride.jpg'
categories = ['Game Development']
tags = ['Prototype', '3D', 'Blender', 'hayama.one', 'Cycling', 'Character']
+++

> This translation is an AI draft and may read a little awkwardly.

My usage quota is almost out today, so I only did one thing, and a pretty self-indulgent one: **let the girl I built yesterday ride a bike.**

The island on hayama.one already has a bike you can ride. All I did was swap the rider for her.

![Riding the bike](girl_ride.jpg)

## What needs adjusting once she's on

- **Hands on the handlebars, feet on the pedals**: her feet have to turn with the pedals, or it looks like she's swimming in midair.
- **A foot down when she stops**: when the bike stops, she puts one foot on the ground instead of standing stiffly at attention with the bike.
- **Pigtails flying back**: ride a little faster and her twin tails swing out behind her.
- **She blinks**: a tiny detail, but without it she looks like a mannequin.

The sitting angle and height are all tuned in one place, so changing them is just a few numbers.

## Legs too short, so the bike shrank

She has chibi proportions, with short legs. The original bike was too big for her, and she couldn't reach the pedals.

In the end, instead of stretching her out, I scaled the bike down to 0.8x and shrank the seat along with it. A grown-up bike turned into a kid's bike, and it fits just right.

## Her face looked gray, because the sun was trying too hard

In the first version, her face looked grayish. The reason: she was being lit by the website's sunlight, which is different from the lighting in the game.

So I made her ignore the lighting and keep the flat, clean colors she has in the game. At night, she darkens along with everything else, so she isn't the only thing glowing in the dark. I liked that better, so I decided not to add light and shadow on the website either.

## Not done yet

This was only a test ride on my own computer. The real website hasn't changed yet. A few things are still in line:

- The dress-up panel on the left of the screenshot belongs to the website. The test version isn't hooked up to it yet, so you can't change her clothes.
- After shrinking the bike, the little gap above the ground is more noticeable.
- She hasn't tried "Challenge" mode yet.
- Because she ignores lighting, the streetlights don't light her up (at night she's in built-in low-profile mode).

That's it for today. Saving what's left of the quota. More tomorrow.
