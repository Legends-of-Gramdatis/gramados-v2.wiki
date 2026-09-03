# Dialogue - Old Seagull Road Restorer

> Generated from the live CustomNPCs data at main-repository revision `962d385`.
> Page IDs, links, quest triggers, locks, and commands are retained for maintenance.

## p1 - Intro Gate

<!-- Source: world/customnpcs/dialogs/Old Seagull Road Restorer/4.json -->
**Dialogue ID:** `4`
**Source group:** `Old Seagull Road Restorer`

**NPC Text**

Hey there. Careful with the doorway - the place still sheds bricks when the wind picks up.

I bought this old ruin recently and I'm trying to restore it myself.

**Player Input Options**

* What happened to the house? — opens **p2 - Story Storm** (`5`)
* I didn’t know someone lived here. — opens **p2 - Story Storm** (`5`)

---

## p2 - Story Storm

<!-- Source: world/customnpcs/dialogs/Old Seagull Road Restorer/5.json -->
**Dialogue ID:** `5`
**Source group:** `Old Seagull Road Restorer`

**NPC Text**

Storm rolled through a few weeks ago.

A tree came down right on the roof. The city cleared the street, but the house was already fragile… so it took the worst of it.

**Player Input Options**

* Is this place important to you? — opens **p3 - Story History** (`609`)
* Why repair it? It looks beyond saving. — opens **p3 - Story History** (`609`)

---

## p6 - Offer Choices

<!-- Source: world/customnpcs/dialogs/Old Seagull Road Restorer/6.json -->
**Dialogue ID:** `6`
**Source group:** `Old Seagull Road Restorer`

**NPC Text**

Two things mainly.

Good spruce logs for rebuilding the roof beams, and proper hand-crafted glass for the windows. I refuse to put cheap factory panes in a house this old.

**Player Input Options**

* I could bring spruce logs. — opens **p6.1.1 - Accept Spruce Offer** (`7`)
* I could bring proper glass. — opens **p6.2.1 - Accept Glass Offer** (`613`)

---

## p6.1.1 - Accept Spruce Offer

<!-- Source: world/customnpcs/dialogs/Old Seagull Road Restorer/7.json -->
**Dialogue ID:** `7`
**Source group:** `Old Seagull Road Restorer`

**Availability**

* Quest **Rebuild the Roof Frame** (`1`) must be available to start (Can Start).

**NPC Text**

Spruce would be perfect.

The lumberjack crews usually bring some through the markets, so it shouldn't be too hard to find.

Bring me 12 Spruce Logs, and I'll give you a bundle of scrap I salvaged from the house.

**Player Input Options**

* Alright, I'll bring the logs. — opens **p6.1.2 - Start Spruce Quest** (`612`)

---

## p6.2.2 - Start Glass Quest

<!-- Source: world/customnpcs/dialogs/Old Seagull Road Restorer/8.json -->
**Dialogue ID:** `8`
**Source group:** `Old Seagull Road Restorer`

**NPC Text**

Perfect.

With real glass, these windows might actually survive the next storm.

> Starts quest: **Restore the Windows** (`2`).

**Player Input Options**

* Alright! — disabled

---

## p3 - Story History

<!-- Source: world/customnpcs/dialogs/Old Seagull Road Restorer/609.json -->
**Dialogue ID:** `609`
**Source group:** `Old Seagull Road Restorer`

**NPC Text**

Very.

This house stands on Old Seagull Road, one of the oldest streets in this part of the city. Before that giant four-lane road out there, this was where people walked, traded, and argued.

**Player Input Options**

* So you're restoring it for the history? — opens **p4 - Story Motivation** (`610`)
* That sounds like a lot of work. I wish you good luck. — opens **p4 - Story Motivation** (`610`)

---

## p4 - Story Motivation

<!-- Source: world/customnpcs/dialogs/Old Seagull Road Restorer/610.json -->
**Dialogue ID:** `610`
**Source group:** `Old Seagull Road Restorer`

**NPC Text**

Exactly.

Everyone remembers the highway, but few remember what stood here before it. I want to bring at least one piece of it back.

**Player Input Options**

* Can I help somehow? — opens **p5 - Offer Help Intro** (`611`)

---

## p5 - Offer Help Intro

<!-- Source: world/customnpcs/dialogs/Old Seagull Road Restorer/611.json -->
**Dialogue ID:** `611`
**Source group:** `Old Seagull Road Restorer`

**NPC Text**

Actually… yes.

I've been salvaging what I can from the ruins, but I keep running short on materials.

If you bring me supplies, I can keep the restoration moving.

**Player Input Options**

* What materials do you need? — opens **p6 - Offer Choices** (`6`)

---

## p6.1.2 - Start Spruce Quest

<!-- Source: world/customnpcs/dialogs/Old Seagull Road Restorer/612.json -->
**Dialogue ID:** `612`
**Source group:** `Old Seagull Road Restorer`

**NPC Text**

Great. Those beams will help me rebuild the roof frame.

I'll be here when you return.

> Starts quest: **Rebuild the Roof Frame** (`1`).

**Player Input Options**

* *No player options are configured.*

---

## p6.2.1 - Accept Glass Offer

<!-- Source: world/customnpcs/dialogs/Old Seagull Road Restorer/613.json -->
**Dialogue ID:** `613`
**Source group:** `Old Seagull Road Restorer`

**Availability**

* Quest **Restore the Windows** (`2`) must be available to start (Can Start).

**NPC Text**

For the windows, I want proper artisan glass.

There's a glassmaker on Feldpard - Atelier de la Verrière. Their panes are strong and clear, just like the old ones.

Bring me 15 Hand-crafted Glass Panes - the dungeon ones, and I'll trade you some of the valuable scrap I've recovered.

**Player Input Options**

* I will visit the glassmaker. — opens **p6.2.2 - Start Glass Quest** (`8`)

---

## pp1 - Post Quest Repeat

<!-- Source: world/customnpcs/dialogs/Old Seagull Road Restorer/614.json -->
**Dialogue ID:** `614`
**Source group:** `Old Seagull Road Restorer`

**Availability**

* Quest **Rebuild the Roof Frame** (`1`) must be finished (After).
* Quest **Restore the Windows** (`2`) must be finished (After).

**NPC Text**

Good to see you again.

This old house still has a long way to go. If you happen to bring more supplies, I can always put them to good use.

**Player Input Options**

* What materials do you need now? — opens **p6 - Offer Choices** (`6`)
