+++
title = 'Experiment: Building Two Flower Shops in Code'
description = "Can a single picture become a 3D scene? First I built a corner flower shop from an illustration, then mixed it with the arcades and terrazzo walls of an old Kaohsiung street to make an old flower shop covered in bougainvillea. Along the way I made a box of reusable props."
slug = 'flower-shop-test'
date = '2026-12-21T20:30:00+08:00'
image = 'old_house_wide.jpg'
categories = ['Game Development']
tags = ['Experiment', '3D', 'Godot', 'Shader', 'Scene']
+++

> This translation is an AI draft and may read a little awkwardly.

Today I snuck off to play with something else again: **given one picture, can I turn it into a 3D scene you can walk around?**

## Shop one: the corner flower shop

I had an illustration of a corner flower shop: a second-floor balcony full of potted plants, a striped awning downstairs, and a row of clay pots by the door.

First I worked backward from the perspective lines in the illustration to figure out where the camera was and roughly how big the building is. Then I pieced together the walls, windows, balcony and awning in code, block by block, plus leaves, flowers and pots. I wrote the coloring myself too: warm sunlight, cool shadows, and a bit of grime on the walls so it doesn't look fresh from the factory.

![Turned to the same angle as the illustration](corner_same.jpg)

Once it was built, you can circle the building with the arrow keys, zoom in and out, and press Space to snap back to the illustration's angle. The moment it lines up is pretty satisfying.

## Shop two: an old Kaohsiung flower shop

Then I saw a photo of an old street in Kaohsiung and wondered: what if this flower shop moved to Kaohsiung?

So I borrowed the look of the old street houses: an arcade, terrazzo walls, a stepped parapet, louvered shutters, a metal gate, red-brick sidewalks, and the red line along the curb. The colors and lighting carry over from the corner shop: warm sun, cool shadows, flower pots, an awning, and lights on in the windows.

I dropped the red-tile roof and chimney from the illustration, since those feel too European, and swapped the flowers for bougainvillea, which you see everywhere on Taiwanese streets. It only borrows the style; there's no real address or shop name.

![The old Kaohsiung flower shop](old_house_wide.jpg)

![Rooftop garden: bougainvillea all over the parapet](old_house_roof.jpg)

In code it simply inherits from the corner shop and only swaps out the "what to build" part. The coloring gained two new materials: terrazzo and herringbone red brick.

## A box of props

While building, I noticed that potted plants, air conditioners, water tanks, window bars and scooters show up on every house. Instead of remaking them every time, I made a box of props: one line of code places one, and if I change it, every copy changes too.

![The props](props.jpg)

The box now holds dozens of things, from pots, air conditioners, roller shutters and power meters to scooters, bikes, small trucks and recycling bins. Each item is modeled once and drawn many times in one go, so even with more stuff on screen, it didn't get any slower.

## Still to do

- You can only look at both shops from the street; you can't walk inside yet.
- The old shop's air conditioners, flower boxes and awning still use the old method, not the props box.
- I haven't tried running it on a phone yet.

Today's lesson: building a house isn't the hard part. Making it look like someone has lived there is 🌺
