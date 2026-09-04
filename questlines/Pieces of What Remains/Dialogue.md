# Dialogue - Pieces of What Remains

> Generated from the live CustomNPCs data at main-repository revision `8b58c03`.
> Page IDs, links, quest triggers, locks, and commands are retained for maintenance.

## Marcel Intro

<!-- Source: world/customnpcs/dialogs/Pieces of What Remains/450.json -->
**Dialogue ID:** `450`
**Source group:** `Pieces of What Remains`

**Availability**

* Quest **Ashes of a Song** (`123`) must be not finished (Before).

**NPC Text**

...She’s not much to look at, I know. But she’s mine. Only thing left that’s still mine.

**Player Input Options**

* What happened to her? — opens **Marcel Memory Lane** (`451`)

---

## Marcel Memory Lane

<!-- Source: world/customnpcs/dialogs/Pieces of What Remains/451.json -->
**Dialogue ID:** `451`
**Source group:** `Pieces of What Remains`

**NPC Text**

Tire blew out three winters ago. Haven’t had the means to fix it. Boombox gave out a bit later. Used to sit in the backseat, play tapes, watch the light shift over Drabus roofs...

Now it's just wind and sirens.

**Player Input Options**

* I could help you fix it. — opens **Marcel Request 1** (`452`)

---

## Marcel Request 1

<!-- Source: world/customnpcs/dialogs/Pieces of What Remains/452.json -->
**Dialogue ID:** `452`
**Source group:** `Pieces of What Remains`

**NPC Text**

...You would? Damn. I won’t forget that.

Start with the tire. I heard there’s a van parked by the old general store down Drabus Street. Whitewall, just like mine. Might be your best shot.

> Starts quest: **The First Piece** (`121`).

**Player Input Options**

* I'll check it out.

---

## Remy Intro

<!-- Source: world/customnpcs/dialogs/Pieces of What Remains/453.json -->
**Dialogue ID:** `453`
**Source group:** `Pieces of What Remains`

**Availability**

* Quest **The First Piece** (`121`) must be active.
* Dialogue **Remy Wrench Return 1** (`456`) must be not yet seen (Before).

**NPC Text**

Well well, fresh shoes on Drabus clay. What brings ya to this corner of the city's spine?

**Player Input Options**

* Marcel said you might have a whitewall I could use. — opens **Remy Reaction** (`454`)

---

## Remy Reaction

<!-- Source: world/customnpcs/dialogs/Pieces of What Remains/454.json -->
**Dialogue ID:** `454`
**Source group:** `Pieces of What Remains`

**NPC Text**

Marcel still kickin’ around that rust bucket, huh? Heh... Knew that man’d rather breathe fumes than give up on her.

Yeah, I’ve got the wheel. Salvaged it off a junker long ago. Still holds air, I think. But I don’t just hand over memories like that.

**Player Input Options**

* What do you want for it? — opens **Remy Request 1** (`455`)

---

## Remy Request 1

<!-- Source: world/customnpcs/dialogs/Pieces of What Remains/455.json -->
**Dialogue ID:** `455`
**Source group:** `Pieces of What Remains`

**NPC Text**

Used to work that garage right behind us, before the bank took it and the roof caved in.

In my old locker — green one, near the back wall — I had a wrench. Custom, marked with my name. Still dream about the weight of it in my hand.

Bring that wrench back to me, and the wheel’s yours. Fair?

> Starts quest: **One Last Fix** (`122`).

**Player Input Options**

* Fair enough. I'll find it.

---

## Remy Wrench Return 1

<!-- Source: world/customnpcs/dialogs/Pieces of What Remains/456.json -->
**Dialogue ID:** `456`
**Source group:** `Pieces of What Remains`

**Availability**

* Quest **One Last Fix** (`122`) must be finished (After).
* Quest **Ashes of a Song** (`123`) must be not finished (Before).
* Dialogue **Remy Wrench Return 1** (`456`) must be not yet seen (Before).

**NPC Text**

...Well I’ll be damned. That’s her. Still got the little dent from when she fell under the lift, see?

Didn’t think you’d actually find it. Most folks don’t bother with a place that’s already been left behind.

This wrench’s fixed more than engines. Held my whole damn shop together once. Feels good to hold it again, even just for a bit.

You’re helpin’ more than you know, kid. Not just Marcel and his old clunker… This street needs folks who still care.

Take the wheel. One of the last I had in decent shape. Marcel’s right to trust you. Go put it to use.

> Runs page command: `/give @dp mts:ivv.normaltireworn_whitewall 1`

**Player Input Options**

* Thanks my man. — disabled

---

## Marcel Wheel Return 1

<!-- Source: world/customnpcs/dialogs/Pieces of What Remains/457.json -->
**Dialogue ID:** `457`
**Source group:** `Pieces of What Remains`

**Availability**

* Quest **The First Piece** (`121`) must be finished (After).
* Dialogue **Marcel Cassette Return 1** (`461`) must be not yet seen (Before).

**NPC Text**

Well, would you look at that… that’s the right tire, alright. Whitewall and all.

It’s been years since I saw one that clean around here.

Remy let it go?

**Player Input Options**

* Yeah. Said you’d know what to do with it. And that some things still roll forward if you push 'em. — opens **Marcel Wheel Return 2** (`458`)

---

## Marcel Wheel Return 2

<!-- Source: world/customnpcs/dialogs/Pieces of What Remains/458.json -->
**Dialogue ID:** `458`
**Source group:** `Pieces of What Remains`

**NPC Text**

Heh… sounds like Remy, alright.

Back in the day, we’d fix up junkers like this with nothing but stubbornness and tape.

Now? Folks just let things rot.

You know, there was always music in the garage. Not from some fancy radio — just a cassette, always looping.

Kept the silence out. Made the rust feel like rhythm instead of decay.

**Player Input Options**

* Sounds like you’re missing more than just the car. Maybe I could find something that brings that feeling back? — opens **Marcel Wheel Return 3** (`459`)

---

## Marcel Wheel Return 3

<!-- Source: world/customnpcs/dialogs/Pieces of What Remains/459.json -->
**Dialogue ID:** `459`
**Source group:** `Pieces of What Remains`

**NPC Text**

Heh... I’m not picky. Doesn’t have to be the cassette — just something that sounds like back then.

Warm chords, soft vocals, a touch of longing. Something that remembers, you know?

...You know that burnt-out house past the corner of Drabus and Old Hay? The one barely standing?

Kid used to live there — maybe seventeen, tops. Always dragging that boombox around.

**Player Input Options**

* What happened to him? — opens **Marcel Wheel Return 4** (`460`)

---

## Marcel Wheel Return 4

<!-- Source: world/customnpcs/dialogs/Pieces of What Remains/460.json -->
**Dialogue ID:** `460`
**Source group:** `Pieces of What Remains`

**NPC Text**

He'd sit out on the steps in the evenings, playing tapes. Real quiet stuff. Dreamy, maybe a bit sad. But it fit.

Even when the wind carried the music crooked, it still sounded... whole.

One night the house caught fire. Never saw the kid again. Folks say he made it out, moved south. I dunno.

But part of me thinks the music’s still in there somewhere. Just stuck in the ashes.

> Starts quest: **Ashes of a Song** (`123`).

**Player Input Options**

* I'll see if I can find it.

---

## Marcel Cassette Return 1

<!-- Source: world/customnpcs/dialogs/Pieces of What Remains/461.json -->
**Dialogue ID:** `461`
**Source group:** `Pieces of What Remains`

**Page Behavior**

* Escape-to-close is disabled.

**Availability**

* Quest **Ashes of a Song** (`123`) must be finished (After).
* Dialogue **Marcel Cassette Return 1** (`461`) must be not yet seen (Before).

**NPC Text**

You know, it’s funny... It’s not about fixing things. It’s about remembering the parts of life that keep us going, even when we can't put everything back together. This tape... it’s more than just a song, it’s a piece of who we were.

Here. I’ve got a few things that might help you out. Don’t go thinking this means I’m done with you yet.

> Runs page command: `/give @p mts:ivv.enginemodlvl1 1`

**Player Input Options**

* Thanks, Marcel. I think I understand. You've got your way of holding on to the past, even if it's not easy. — opens **Marcel Cassette Return 2** (`462`)

---

## Marcel Cassette Return 2

<!-- Source: world/customnpcs/dialogs/Pieces of What Remains/462.json -->
**Dialogue ID:** `462`
**Source group:** `Pieces of What Remains`

**Page Behavior**

* Escape-to-close is disabled.

**NPC Text**

Take this with you. A repair kit. You never know when you'll need it. And this... It's a FRM Upgrade. Helps with your vehicle’s engine. Not much for a showy boost, but it’ll keep things running smoother when you need it.

Let’s keep ‘em all running, huh? Take care of yourself.

> Runs page command: `/give @p mts:ivv.repairkit_small 1`

**Player Input Options**

* I will. And Marcel... thanks for trusting me with this.
