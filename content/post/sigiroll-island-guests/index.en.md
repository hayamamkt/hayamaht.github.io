+++
title = 'Dev Log: Three Monsters Get Ready to Move to the hayama.one Island'
description = "The Slime King, the Rock Monster and a Small Treant get exported as 3D files for my website, each with its own little act for the island (what they do is a surprise). In the evening, I overhauled the dice economy on the whiteboard."
slug = 'sigiroll-island-guests'
date = '2026-12-17T21:30:00+08:00'
image = 'island_slime_king_0.jpg'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', '3D', 'Blender', 'hayama.one']
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making. The previous entry: [New Monster? Don't Throw Every Die at Once](/en/p/sigiroll-first-look/).

My website [hayama.one](https://hayama.one/) has a little island on it. I [made it four times bigger](/en/p/tga-2026-hayama-one/) a while back, and the girl has already been there for a bike ride. Now that it's bigger, though, it feels a bit empty.

So today I found the island three tenants, all borrowed from *Sigiroll Chronicles*: **the Slime King, the Rock Monster and a Small Treant.**

## First, make them look just like in the game

The game is made in Godot and the website runs on Three.js, and the two don't eat the same food. So I used Blender to export the monsters as 3D files the website can read, and they had to **look exactly like they do in the game**: the same pastel colors, the same black outlines.

The outlines were the hardest part. In the game, only the outermost edge gets a line. That's a trick of the game's own, and other software doesn't know it. In the end I fused the parts into one piece and wrapped an "outline shell" around it. While I was at it I cut the outline down to about 8,000 faces, and the file went from 3.9 MB to 350 KB, much easier for the website to load.

![The Slime King: a see-through body and a crown](island_slime_king_0.jpg)

The Slime King's body is see-through with another layer inside, which is what makes it look like jelly.

![The Rock Monster](island_rock_0.jpg)

![The Small Treant](island_treant_50.jpg)

## Everyone gets their own act

Just standing around isn't much fun, so I worked out what each of them will do on the island. Their animations are already in the 3D files, and the website will play them.

As for what they do… **that's a surprise. Go find out on the island yourself** 🤫 All I'll say is that each of them has a strong personality: one carries itself like royalty, and one is very good at hiding.

### Pitfalls

While I was making the animations, the Rock Monster's feet wandered off at one point, and the website would read their positions completely wrong. There were two reasons:

- A newly added joint wasn't placed at the origin, so the website read the wrong starting position.
- Data that never moves gets dropped as redundant when exporting, which also threw the positions off. The fix is kind of funny: **make it move just a tiny bit every frame**, too small to see, but enough that the exporter can't cut corners.

## Not live yet

I've looked at all three files, approved them, and handed them over to the website side. So far I've only seen them in the game engine, not running on the website itself, and the code that brings them to life on the island hasn't been written yet. The island's plants were changed recently too, so their spots will be adjusted later.

So you won't find them on the island just yet. Hang tight 🏝️

## Evening: overhauling the rules on the whiteboard

In the evening I went through the dice economy on the whiteboard and settled it rule by rule, starting with the 2D version:

- **Only one kind of Shard**: Shards used to be split by material, with a separate exchange tab. Now they're all one kind. Shards in old saves are added up and converted automatically.
- **Materials have to be unlocked**: you can only forge dice of a material after you first defeat an enemy that drops it. Wood is available from the start.
- **Forging price depends only on the number of faces**: repairing one point costs half the forging price, and a full repair never costs more than a new die.
- **Dice are more fragile**: every material's maximum durability went down, so you'll be sending them in for repair after only a few uses.

Some materials and symbols also got new effects, but those are secret for now 🤫 There are also two bigger future directions written into the design doc. I'll talk about them once they actually exist.

## Not done yet

- A few numbers in the new rules aren't settled. I'll tune them tomorrow after seeing how the 2D version plays.
- 3D battles haven't been updated to the new rules.
- The website code for the island's three tenants.

I spent half of today as a real estate agent and the other half as an accountant. We'll see which one pays better tomorrow.
