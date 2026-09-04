# Dialogue - Military Warzone

> Generated from the live CustomNPCs data at main-repository revision `8b58c03`.
> Page IDs, links, quest triggers, locks, and commands are retained for maintenance.

## Mechanic_Bring_Materials_Quest

<!-- Source: world/customnpcs/dialogs/Military_Warzone_Dialouge_1/44.json -->
**Dialogue ID:** `44`
**Source group:** `Military_Warzone_Dialouge_1`

**Availability**

* Faction condition: mode `1`, faction `2`, stance `0`.

**NPC Text**

I'd really need some [insert item] to get the power production back and working, we will not be able to advance without it. I'm sure if you were to get some you would be rewarded.

[x] [insert item] should suffice.

**Player Input Options**

* >> Of course! [Quest] — opens **Mechanic_Quest_1_Accept** (`48`)
* Reather not..

---

## Mechanic_Base

<!-- Source: world/customnpcs/dialogs/Military_Warzone_Dialouge_1/45.json -->
**Dialogue ID:** `45`
**Source group:** `Military_Warzone_Dialouge_1`

**Availability**

* Faction condition: mode `1`, faction `2`, stance `0`.

**NPC Text**

Hey there pal. I'm just a mechanic keeping the wiring intact...

**Player Input Options**

* Would you need anything? — opens **Mechanic_Bring_Materials_Quest** (`44`)
* How is the status of the wiring? — dialogue

---

## Mechanic_Intro

<!-- Source: world/customnpcs/dialogs/Military_Warzone_Dialouge_1/46.json -->
**Dialogue ID:** `46`
**Source group:** `Military_Warzone_Dialouge_1`

**Page Behavior**

* Escape-to-close is disabled.

**NPC Text**

It's the military mechanic, he's tending to some wiring and barely noticing you..

**Player Input Options**

* x Talk to him [Req. Positive Military Rep.] — opens **Mechanic_Not_Possible** (`47`)
* ! Talk to Him [Req. Positive Military Rep] — opens **Mechanic_Base** (`45`)
* Leave

---

## Mechanic_Not_Possible

<!-- Source: world/customnpcs/dialogs/Military_Warzone_Dialouge_1/47.json -->
**Dialogue ID:** `47`
**Source group:** `Military_Warzone_Dialouge_1`

**Availability**

* Faction condition: mode `2`, faction `2`, stance `0`.

**NPC Text**

I really shouldn't talk to him right now, i would probably get attacked...

**Player Input Options**

* *No player options are configured.*

---

## Mechanic_Quest_1_Accept

<!-- Source: world/customnpcs/dialogs/Military_Warzone_Dialouge_1/48.json -->
**Dialogue ID:** `48`
**Source group:** `Military_Warzone_Dialouge_1`

**Page Behavior**

* Sound: `minecraft:block.note.pling`

**NPC Text**

Thanks... I really appreciate it. Come back when you have [1 Dirt]

> Starts quest: **Grab some Mechanical Components** (`13`).

**Player Input Options**

* *No player options are configured.*
