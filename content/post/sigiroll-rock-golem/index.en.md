+++
title = 'Dev Log: The Rock Monster Was Reborn Three Times and Became a Golem'
description = 'The skeleton now falls apart into a pile of bones, and the flytrap on its head runs away on its own. The four treants turn into four kinds of trees with slow, tree-like moves. And the rock monster goes from a pink mochi to lava and lightning golems in a single day.'
slug = 'sigiroll-rock-golem'
date = '2026-12-10T19:00:00+08:00'
image = 'rock_fire_thunder_v2.jpg'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', '3D', 'Blender', 'Low Poly', 'Shader']
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making. The previous entry: [The Mimic Goes Posh, and the Goblin Finally Gets Angry](/en/p/sigiroll-new-tricks/).

Today got a little out of hand. In the morning I set up a whiteboard listing every 3D monster that still needs work: 8 done, 28 not yet converted to low poly, and a handful that are done but still have small issues. One look at that "28" and I knew I couldn't stop at one monster today.

Today's three stars:

- **The skeleton**, who learned how to die dramatically.
- **The treants**, who went from "moving tree trunks" to actual trees.
- **The rock monster**, who was reborn three times in one day, from pink mochi to lava golem.

## Skeleton: the flower on its head is the real boss

### Falling apart into a pile of bones

Until now, when the skeleton died, its flower mouth just opened wide and then it shrank away in a puff of smoke like every other monster. I asked for it to "fall down and scatter into a pile of bones."

The new death (2.6 seconds): a rattly shake → thighs, shins, pelvis, ribs and both arms drop to the ground one piece at a time, each one bouncing as it lands → the skull pops up and rolls off to the back right → everything lies there for a moment → blinks out. The skull rolls to the back on purpose: it's big, and in front it would hide the whole bone pile.

![Skeleton death: a pile of bones](skeleton_die.jpg)

### From man-eating flower to flytrap, and it's alive

Next, I had opinions about the flower on its head. It was too round, and the flower is supposed to be alive, but it looked more like a helmet. Claude offered a few directions, and I picked "**flytrap mouth + the flower is the boss**": the skeleton is just a body the flower is steering.

The two halves of the mouth went from round domes to angular shells, with a ring of long spikes along the edge (a flytrap's "eyelashes"). The shape took two tries: first it got stretched into a wide oval, which wasn't what I meant. I wanted it **long from front to back**, so it changed again. Once the mouth became an oval, the red light that runs along the mouth seam when the skeleton defends had to follow an oval path too, or it would drift off the seam at the sides.

![The long flytrap mouth (bottom row: side and back)](flytrap_long.jpg)

And if the flower is the boss, of course it runs when the body dies. After the bones fall into a pile, the flower wriggles on top of the skull and snaps its jaws → pops out with a big open mouth → looks around → turns its back to you and hops twice → ducks its head and burrows into the ground. What's left is a bald skull with X eyes, which drops back onto the bone pile and blinks away.

![The flower pops out of the bone pile and escapes](flower_escape.jpg)

Skeleton: so what am I, then?

## Treants: be a tree, not a bouncy log

### One move each

The treants used to have five moves between them, which felt like too many. Now it's **one move per treant**: the Treant heals, the Big Treant weakens, the Giant Treant does a heavy attack. The Elder Treant has moves of its own, but the rules aren't settled yet, so those stay secret for now 🤫

This round is animation only. The battle rules will change later, together with the "intent" system.

### Version one: too video-gamey

I wasn't happy with the first pass. The movements were too small to notice, they didn't feel like a tree, and every move looked the same. So we redid the small Treant first as a sample. Its face became a **tree-hollow face** (dark holes with a raised ring of bark around them and a green glow inside), and the heal got bigger: crouch, roots grip the ground, a magic circle lights up → sap rushes upward → the crown pops and blooms.

This version was the first time we used **shaders** for effects. Fun fact: the glowing motes, originally made with a particle system, were completely invisible in screenshots, so they became little squares whose positions we calculate ourselves. The effects also had to use normal blending instead of additive, or they'd vanish on the light background.

![Treant heal, version one: magic circle and glowing sap](treant_heal.jpg)

### Version two: stiff, and slowly growing

After seeing version one, I said three things:

1. The squishy, bouncy feel is a leftover from before. Trees don't do that. Remove it.
2. The moves should feel like **a stiff tree slowly growing**.
3. Magic circles and glowing sap are too "game." Use natural things instead.

So no treant squashes, stretches or hops while idle anymore. They just sway gently in the wind, and when they die they tip over sideways. The heal is now: bend down to drink → straighten up, lean back, reach up, and the crown slowly grows a size → 30 little pink and white flowers open one by one → settle back. The effects are water drops running across the ground into the roots, dappled light through leaves on the ground, and leaves drifting down from the crown.

We also tried a shaft of sunlight from above, but on the light background it turned into a gray smear, so it's gone.

![Treant heal, version two: drink, grow, bloom](treant_heal2.jpg)

Once the sample passed, the others were redone the same way:

- **Big Treant, weaken**: raises both arms → shoves them into the ground (shaking, flinging clods of dirt) → vines grow out of the ground on your side and curl up → it pulls down, and the ground cracks.
- **Giant Treant, heavy attack**: slowly leans back with both arms high → slams down faster and faster → the ground cracks, dust spreads out, and leaves get shaken off its crown.

![Big Treant weaken: vines growing out of the ground](treant_big_0_v2.jpg)
![Giant Treant heavy attack](treant_huge_0_v2.jpg)

### Four treants, four kinds of tree

With the moves done, another problem showed up: the four treants differed only in size, which made them hard to tell apart. I went with **different species**:

- Treant = **sapling**: thin trunk, small round crown, two fresh leaves on top.
- Big Treant = **oak**: short and stout, with a wide, flat crown and acorns hanging on both sides.
- Giant Treant = **pine**: three stacked cones, and each arm is a pine branch.
- Elder Treant = **weeping willow**: willow strands hanging down the sides and back but not over the face, plus a white beard and eyebrows.

![Sapling and oak](species_1.jpg)
![Pine and willow](species_2.jpg)

The pine's arms started as one big and one small cone stuck separately onto a bare branch, which looked odd, so they became three small cones stacked along the branch. Also, the trunk gets thinner toward the top, but the shoulder positions were hard-coded, so the pine had a gap between its arms and its body. Now the shoulders are placed based on how thick the trunk is at that height, and sink into it a little. No more detached arms on any of the four.

## Rock monster: reborn three times in one day

### Life one: pink mochi

With the treants wrapped up, next in map order was the rock monster. The old one was a soft round ball converted automatically by a script. Supposedly a rock, it actually looked more like pink mochi.

Version one turned it into a big chunky boulder with hard edges: a flat front with a carved face, two small stone fists and two flat stone feet. The Fire Rock got a ring of flames on its head, the Thunder Rock a little stone cloud, and the Colossus some moss.

![Rock monster, version one: a chunky boulder](rock_lowpoly.jpg)

### Life two: stacking stones

I still wasn't feeling it. The Fire Rock's flames looked off; it should be **lava**. The face, body, colors, hands and feet all needed work too. I picked: glowing slits for eyes, a body of stacked stones, two-tone shading, and big fists with short, thick legs.

There was a crash along the way: the head and body started out round with the front sliced flat, which turned the face into one big slanted triangle and the body into a flying saucer. Switching to beveled stone blocks, with the points nudged a bit off so they don't look like toy bricks, fixed it. The Fire Rock became black stone with glowing orange lava cracks. The blush is gone too. Rocks don't need to be shy.

![Rock monster and Fire Rock (lava)](rock_stacked.jpg)

### Life three: a golem

Then I found a reference image and said, "it should be like this": a golem built out of big chunks of rock. We took the feel of it and made our own version (pastel, black outlines, glowing yellow slits).

The chest is one big rock, wide at the top for shoulders and curved forward into a hunch. The head is small and tucked low in front of the chest, with two glowing slits under a heavy stone brow. The arms are long enough that the fists touch the ground, with elbows that bend. Its attack raises both arms overhead and slams them into the ground in front.

![Thunder Rock (golem)](rock_golem.jpg)
![Attack: arms overhead, then slam](rock_golem_attack.jpg)

### Fire and thunder: light through the cracks

For the Fire Rock and Thunder Rock I found one reference each (the thunder one was purple, and I wanted it yellow). What they had in common: **black rock in separate pieces, with light shining through the cracks**.

The trick is a set of glowing cores inside the rock, with each outer stone shrunk slightly toward its own center, so the gaps let the light through.

- **Fire Rock**: lava-orange cores, black spikes on its back and shoulders, and a glowing open mouth with rows of sharp teeth.
- **Thunder Rock**: yellow cores, big stone slabs hanging from its shoulders, glowing lines all over, glowing lower halves on its fists and feet, and a few rock fragments floating around. The cloud on its head is gone.

The shoulder slabs ended up tilted the wrong way twice before the screenshots set us straight. That's 3D for you: the left and right in your head are often not the left and right on the screen.

![Thunder Rock and Fire Rock](rock_fire_thunder_v2.jpg)

### A bit of shader on top

Then both got shaders on their bodies:

- **Fire Rock**: the light in the cracks becomes **flowing lava**, slowly rising in three bands of deep red, orange and yellow, with the whole thing glowing brighter and dimmer like it's breathing.
- **Thunder Rock**: the light in the cracks becomes **crackling electricity**, bright white arcs on a dark yellow base that jump 14 times a second, with the occasional full-body flash.

![Fire Rock: flowing lava](rock_fire_shader.jpg)
![Thunder Rock: jumping arcs (6 consecutive frames)](rock_thunder_shader.jpg)

### Moves

With the look settled, the moves were done the same way as the treants' (again, animation only; not hooked up in battle yet):

- **Guard** (all rock monsters): curls up with both arms in front of its face, and small stones fly in from the ground and stick to its body.
- **Heavy attack**: leans back, arms overhead → slams forward, and the ground cracks.
- **Shield** (Colossus): pounds the ground with both fists → three stone walls rise in front of it, the middle one lower so you can still see its face.
- **Reflect** (Fire Rock): curls up and holds its breath while the lava gets brighter and brighter → throws its arms wide and sprays sparks.
- **Double hit** (Thunder Rock): left fist, right fist, pounding the ground in turns, each hit bursting with electric sparks.

![Guard: small stones fly in and stick](rock_skill_guard.jpg)
![Heavy attack](rock_skill_heavy.jpg)
![Colossus shield: stone walls rise](rock_skill_shield.jpg)
![Fire Rock reflect](rock_skill_reflect.jpg)
![Thunder Rock double hit](rock_skill_double.jpg)

### Walking and dying

Last came walking and dying. My requests: "walk like the goblin, but much slower" and "when it dies, it breaks into rocks scattered on the ground, then disappears."

Walking: the two stubby legs take turns lifting and stomping forward at less than half the goblin's pace, and each step makes the body sink and lean to that side while the arms swing. Dying: a shake and a flickering glow → the light goes out and the whole thing shatters, each rock flying out, tumbling and bouncing when it lands → the pieces sink into the ground one by one.

The Fire Rock and Thunder Rock get one extra beat: when they shatter, the glowing cores fly out too and keep burning or sparking on the ground. After a moment the fire and electricity die out (one last puff of sparks), leaving plain gray rocks that then sink away.

![Rock monster walking](rock_walk.jpg)
![Fire Rock death: the lava goes out, leaving gray stone](rock_die_fire.jpg)

## Odds and ends: the mimic learns to hop

The mimic has no feet and doesn't walk (decided on 12/8). But when the front row dies and it has to move up, the whole chest just slid forward flat, which looked weird. I flagged it on the whiteboard and asked for **hopping**.

Three hops, moving forward only in the air, with a squishy *thunk* on each landing. In the air, the lid jolts open just a crack. No eyes, no tongue showing: it still looks like a perfectly ordinary, very energetic chest.

![The mimic hopping forward](mimic_hop.jpg)

In the evening I updated the whiteboard: the rock monster moved to "done," making 9 monsters total. (Along the way, a second whiteboard got created by accident. I caught it, and it's been deleted.)

## Today's decisions

- Skeleton death = scatter into a pile of bones. The flower on its head is now a flytrap mouth, long from front to back. The flower is the boss and escapes on its own when the body dies.
- One move per treant. Treants are stiff and don't bounce. Effects should be natural (water drops, light and shade, leaves), no magic circles.
- Four treants = four kinds of tree: sapling, oak, pine, weeping willow.
- The rock monster = a golem built from big chunks of rock. The Fire Rock is lava and the Thunder Rock is yellow electricity, both shining through the cracks.
- The mimic moves up by hopping.
- Development order: get the monsters' looks and animations to a good place → then the "intent" system (move rules) → then the map.

## Next up

- The treant and rock monster moves are animated, but they don't play in battle yet. They'll get hooked up with the intent system.
- The skeleton's flower only gets its moment when the skeleton dies. It doesn't react on its own yet while idle, attacking or getting hit.
- 8 regular monsters still need converting. My guess for the next one is the gargoyle.

As for the map, I already have a rough idea: walk around and run into monsters, and sometimes stumble into a group battle with a boss and its minions. But that's a long way off.

That's it for today. The rock monster was reborn three times, and honestly, so was I 🪨

---

You can try the game on itch.io: <https://hayamamkt.itch.io/sigiroll-chronicles>. The current demo is still the 2D version. The 3D work is a separate experiment and isn't in the game yet. If you play it, I'd love to hear what you think in [the survey](https://forms.gle/inYmWGE49dwsY4sH9) 🎲
