# Dialogue - Of Mice and Flour

> Generated from the live CustomNPCs data at main-repository revision `8b58c03`.
> Page IDs, links, quest triggers, locks, and commands are retained for maintenance.

## Welcome to Moulin-Fournelet

<!-- Source: world/customnpcs/dialogs/Of Mice and Flour/476.json -->
**Dialogue ID:** `476`
**Source group:** `Of Mice and Flour`

**Availability**

* Quest **Report Back to Julien** (`131`) must be not finished (Before).

**NPC Text**

Oh-bonjour! You must be new in town. I'm Julien Fournelet, baker and mill-keeper of this... remarkable building. It’s seen better days, but she still bakes a good loaf!

Listen, I wouldn’t usually ask a newcomer, but... we’ve got a bit of a rodent-or rather, Granivole-problem in the storage.

Nasty little things. They’ve chewed straight through sacks of grain. I spotted five of them just this morning. If you can help, I’ll toss you some of the good stuff from today’s batch.

**Player Input Options**

* I'll do it. But do you have anything I could use against them? - opens **Pitchfork Offer** (`477`)
* This place looks ancient. What’s its story? - opens **Story of the Mill p1** (`478`)

---

## Pitchfork Offer

<!-- Source: world/customnpcs/dialogs/Of Mice and Flour/477.json -->
**Dialogue ID:** `477`
**Source group:** `Of Mice and Flour`

**Availability**

* Quest **Granivole Trouble** (`129`) must be not finished (Before).

**NPC Text**

There should be an old pitchfork left in the mill room, behind the counter. Go grab it, and then go wild on those flour-thieves. Just don’t poke any sacks by mistake.

> Starts quest: **Tools of the Trade** (`130`).

**Player Input Options**

* *No player options are configured.*

---

## Story of the Mill p1

<!-- Source: world/customnpcs/dialogs/Of Mice and Flour/478.json -->
**Dialogue ID:** `478`
**Source group:** `Of Mice and Flour`

**NPC Text**

Ah, this place… the Moulin-Fournelet. It started life as a fortified farm centuries ago. The square tower you see now? That used to be the lookout post. The farmers built high - back then, raids and beasts were a real concern.

**Player Input Options**

* Fortified farm? Interesting. - opens **Story of the Mill p2** (`480`)

---

## Back in Action

<!-- Source: world/customnpcs/dialogs/Of Mice and Flour/479.json -->
**Dialogue ID:** `479`
**Source group:** `Of Mice and Flour`

**Availability**

* Quest **Under Pressure** (`154`) must be finished (After).
* Quest **Granivole Trouble** (`129`) must be available to start (Can Start).

**NPC Text**

Hey again! Thanks to you, the old Trin boiler’s hissing like new. But the Granivoles? Hah-those pests don’t give up. I saw some scurry upstairs again.

**Player Input Options**

* I meant to ask: what’s the story of this place? - dialogue

---

## Story of the Mill p2

<!-- Source: world/customnpcs/dialogs/Of Mice and Flour/480.json -->
**Dialogue ID:** `480`
**Source group:** `Of Mice and Flour`

**NPC Text**

Over the years, it was turned into a proper working farm. They built up the west side, raised a two-floor barn in a traditional Foréval rural style. Upstairs was grain storage, and downstairs, the cows. They even dug a dirt ramp for carts to unload at the upper gate.

**Player Input Options**

* That sounds like a well-oiled system. - opens **Story of the Mill p3** (`481`)

---

## Story of the Mill p3

<!-- Source: world/customnpcs/dialogs/Of Mice and Flour/481.json -->
**Dialogue ID:** `481`
**Source group:** `Of Mice and Flour`

**NPC Text**

For a long time, a little stream powered everything. The water wheel you saw outside used to turn the grindstone down below. Wheat came in upstairs, dropped down the chute, and came out as flour in the backroom.

But by the time industry hit Trignat-en-Traume - textile works, redirection canals, the whole shebang - the stream dried up. And that’s when things got… complicated.

**Player Input Options**

* So what happened next? - opens **Story of the Mill p4** (`482`)

---

## Story of the Mill p4

<!-- Source: world/customnpcs/dialogs/Of Mice and Flour/482.json -->
**Dialogue ID:** `482`
**Source group:** `Of Mice and Flour`

**NPC Text**

We couldn’t afford to shut the place down. So we looked for alternatives. A steam boiler was added upstairs, third floor under the roof. It powers the mill below through belts and shafts now.

Coal deliveries come in from the side, and the whole west wall's full of lifts and old crane hooks. It’s a patchwork system, but it works.

**Player Input Options**

* And that’s when Trin stepped in? - opens **Story of the Mill p5** (`483`)

---

## Story of the Mill p5

<!-- Source: world/customnpcs/dialogs/Of Mice and Flour/483.json -->
**Dialogue ID:** `483`
**Source group:** `Of Mice and Flour`

**NPC Text**

Exactly. Seagull Trin - the Seagull himself - came by while testing early truck engines. Said he admired the stubbornness of the mill. Helped rig the boiler’s inner valves and replaced half the steam piping with parts from an old ceramic kiln.

He said this place didn’t deserve to die. That’s why I keep it running. With luck, and a little less granivole trouble, we’ll keep baking a while longer.

**Player Input Options**

* Thanks for the story.

---

## After Granivole Cleanup

<!-- Source: world/customnpcs/dialogs/Of Mice and Flour/484.json -->
**Dialogue ID:** `484`
**Source group:** `Of Mice and Flour`

**Availability**

* Quest **Granivole Trouble** (`129`) must be finished (After).

**NPC Text**

You’re back in one piece! And no flour cloud trailing you - that’s promising. Those granivoles won’t know what hit them.

Tell you what, you’ve earned a proper break. Anything you're curious about?

**Player Input Options**

* This place has so much character... mind telling me its history? - opens **Story of the Mill p1** (`478`)
* I’ve heard about that old boiler. Is it still giving trouble? - opens **Boiler Trouble Start** (`485`)

---

## Boiler Trouble Start

<!-- Source: world/customnpcs/dialogs/Of Mice and Flour/485.json -->
**Dialogue ID:** `485`
**Source group:** `Of Mice and Flour`

**Availability**

* Quest **Under Pressure** (`154`) must be not finished (Before).
* Dialogue **Story of the Mill p5** (`483`) must be already seen (After).

**NPC Text**

You're not wrong. She's working, sure, but the noises she makes lately... not the good kind. Whistles, sputters - and I swear I saw a puff of black soot indoors.

I’ve been meaning to look into it, but there’s only so much I can do while baking bread. Maybe you could give it a look - if you’re up for a bit more than just pest control.

> Starts quest: **Whispers in the Pipes** (`132`).

**Player Input Options**

* *No player options are configured.*

---

## First Time After Boiler Fixed

<!-- Source: world/customnpcs/dialogs/Of Mice and Flour/486.json -->
**Dialogue ID:** `486`
**Source group:** `Of Mice and Flour`

**NPC Text**

Just when I thought we had a moment of peace... guess who’s back? Granivoles. Probably smelled the new flour shipment.

You handled them well last time. Think you could give it another go? I’ll keep a loaf warm for you.

**Player Input Options**

* Sure, I’ll handle it. - opens **Accept Repeat Job** (`487`)
* Actually, I still want to hear about this mill’s history. - opens **Story of the Mill p1** (`478`)

---

## Accept Repeat Job

<!-- Source: world/customnpcs/dialogs/Of Mice and Flour/487.json -->
**Dialogue ID:** `487`
**Source group:** `Of Mice and Flour`

**Availability**

* Quest **Granivole Trouble** (`129`) must be available to start (Can Start).

**NPC Text**

Same drill. Five little critters. Try not to knock over any flour barrels this time.

**Player Input Options**

* *No player options are configured.*

---

## Accept Friendly Repeat

<!-- Source: world/customnpcs/dialogs/Of Mice and Flour/488.json -->
**Dialogue ID:** `488`
**Source group:** `Of Mice and Flour`

**Availability**

* Quest **Granivole Trouble** (`129`) must be available to start (Can Start).

**NPC Text**

Appreciate it as always. You’re practically family around here.

> Starts quest: **Granivole Trouble** (`129`).

**Player Input Options**

* *No player options are configured.*

---

## Back Again, Friend

<!-- Source: world/customnpcs/dialogs/Of Mice and Flour/489.json -->
**Dialogue ID:** `489`
**Source group:** `Of Mice and Flour`

**Availability**

* Quest **Granivole Trouble** (`129`) must be available to start (Can Start).
* Dialogue **Back in Action** (`479`) must be already seen (After).

**NPC Text**

Ah! My reliable pest expert. You’ve no idea how much easier the mornings are since you started helping out.

There’s scratching upstairs again. Think it’s time for another sweep?

**Player Input Options**

* Always happy to help. - opens **Accept Friendly Repeat** (`488`)
* Still curious about this old place. Got time to talk? - opens **Story of the Mill p1** (`478`)
