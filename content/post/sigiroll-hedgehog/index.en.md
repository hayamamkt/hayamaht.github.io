+++
title = 'Dev Log: Squishing the Hedgehog into Mochi, and a Skeleton That Flopped'
description = "Polishing the 3D monsters one by one. I set five rules for what makes a monster look like it belongs in Sigiroll, turned the hedgehog into soft mochi that curls into a ball and has four expressions (after four tries at the legs), and built a skeleton holding a biting flower, whose first version was a total miss."
slug = 'sigiroll-hedgehog'
date = '2026-12-06T21:30:00+08:00'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', '3D', 'Blender']
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making. The previous entry: [Opening Blender and Replacing Every Monster and Background in One Evening](/en/p/sigiroll-blender/).

I spent the last two days in Taipei, [visiting G-EIGHT](/en/p/g-eight-2026/) and [cycling my way to Tamsui](/en/p/riverside-to-tamsui/). This morning I had breakfast, chatted with a friend for a while, then caught my ride. Two days of fun is enough. Time to get back to the game 🎲

In the last dev log, every monster got swapped for a Blender model. The swap was done, but every one of them still looked pretty "ordinary."

So starting today, I'm **polishing them one by one**. First up was the hedgehog, then the skeleton.

Spoiler: the hedgehog was a joy. The skeleton flopped 💀

## First, the Rules: What Is the "Sigiroll Style"?

Before polishing anything, I needed to know what I was polishing toward. The goal: anyone who sees one should think, "**that's a Sigiroll Chronicles monster.**"

I set five rules:

1. **Dice pips**: somewhere on the body there are dice pips, like a birthmark. The stronger the member of a family, the more pips.
2. **Eyes**: black bead eyes with a single white highlight.
3. **Big head, small body**, round and chubby.
4. **Color**: soft pastel bodies, with one bright color reserved for the monster's "signature feature."
5. **Everything is soft**, like mochi or soft vinyl. Three levels of softness: very soft (slimes, clouds, ghosts), normal soft, and a bit firm (stone monsters, skeletons, knights, mimics).

Plus one more rule: **every monster needs one eye-catching signature feature**, highlighted directly, by emphasizing what's around it, or by contrasting it with something completely unrelated.

## Monster #1: The Hedgehog

### Version 1: just a color swap

The hedgehog was the guinea pig. The first version simply followed the rules on color: bright orange spines, a lighter body, black bead eyes, and dice pips on the forehead.

Not enough. I found four hedgehog reference images to blend together, with the spines based on the third one.

### Rebuilt with a hand-written Blender script

This time the hedgehog was built from scratch with a hand-written Blender script:

- An egg-shaped body and little ears
- A big cream-yellow face with a zigzag edge, a red nose, and a smile
- Short little legs
- Thin, sharp spines
- Black bead eyes and dice pips on the forehead: Little Hedgehog 2, the alternate-color variant 3, Big Hedgehog 4, Hedgehog King 5

After looking at it, I changed two more things:

- **Removed the little front hands**: they looked like weird front legs.
- **No black outline around the nose**: there was a ring of dots around the nose, which turned out to be the outline poking into the face.

### A new move: Curl Up

The hedgehog got its own separate move: **Curl Up**. When it uses it, the whole body flips forward, the legs tuck in, every spine stands up, and it doesn't uncurl until the next turn.

### A window for spinning monsters around

I wanted to see the whole hedgehog from every angle, so I built a small viewer: drag with the mouse to rotate, zoom in, switch monsters, and play animations.

### Soft vinyl: part mochi, part jelly

Rule #5, "everything is soft," got its first test on the hedgehog.

- Shine: a large, soft highlight across the body. The highlight keeps the body's own color instead of washing out to white, and where light meets shadow it turns warm, as if light were glowing through.
- Motion: when idle, it squishes down like mochi. When hit, it jiggles a few times like jelly.

I also added a tuning panel to the viewer so I could adjust the softness myself. At first the range was too small, and no matter what I changed I couldn't see a difference, so the range got widened. In the end, **the numbers I tuned myself became the official settings**.

### Expressions: attacking, getting hit, and fainting

I wanted the eyes to change when it attacks, gets hurt, and goes down:

- Attacking: angry
- Getting hit: >_<
- Fainting: X X, with an open mouth

This also took two rounds of fixes:

- **The mouth looked smudged**: half of the smile line was sunk into the face. Now the lines float on top of the face.
- **"Angry" just looked "full of energy"**: I cut the top of the eyes at a slant, lowered the eyebrows, and turned the mouth down. Now it finally looks angry.

### The legs: four tries

The legs took more attempts than anything else today:

**Wooden sticks** → **socks** → **little paws** → **legs that grow out of the body**

The earlier versions looked like someone had "stuck four pieces of wood" under the body. The last version has the legs growing out of the body, and it finally looks natural. Once I said this version was OK, the hedgehog was done for now.

## Monster #2: The Skeleton (a Failed First Draft)

With the hedgehog done, on to the skeleton.

The skeleton's signature feature is **a pink man-eating flower in its hand**. I picked this contrast: a fierce skeleton holding a cute flower, except the flower is the one that bites.

- A big round skull, a small round ribcage body, and short bone legs
- The eye sockets are black bead eyes with white highlights, and the mouth is a stitched line
- Pink dice pips on the forehead: Soldier 2, Sergeant Major 3, Colonel 4, General 5
- Higher ranks wear more: the Sergeant Major has a red scarf, the Colonel a military cap, and the General a crown, a cape, and gold epaulettes
- Attack: raise the flower, the flower opens wider and wider, lunges forward to bite, then holds on and shakes twice
- Softness: "a bit firm"

My verdict after seeing it: **totally not working**.

So please read everything above as "the failed first draft." I'm redoing it tomorrow 💀

## Today's Decisions

- Five rules for the "Sigiroll style": dice pips, black bead eyes, big head and small body, pastels plus one bright signature color, and everything is soft.
- Every monster needs an eye-catching signature feature, brought out through emphasis or contrast.
- "Curl Up" is a separate move for the hedgehog.
- Get the monsters done first; the finer rule details can wait.

## Next Steps

- **Redo the skeleton** (tomorrow).
- I'm thinking of changing Curl Up so that hitting it reflects damage back at the player. To be discussed later.
- Bring the soft-vinyl look and softness levels to the other monsters.

---

You can play the game on itch.io: <https://hayamamkt.itch.io/sigiroll-chronicles>. The current demo is still the 2D version; the 3D work is a separate experiment and isn't in the game yet. After playing, I'd love your feedback via [this survey](https://forms.gle/inYmWGE49dwsY4sH9) 🎲
