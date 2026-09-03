# Dialogue - Phonebooth

> Generated from the live CustomNPCs data at main-repository revision `962d385`.
> Page IDs, links, quest triggers, locks, and commands are retained for maintenance.

## pb_first_1

<!-- Source: world/customnpcs/dialogs/Phonebooth dialogs/95.json -->
**Dialogue ID:** `95`
**Source group:** `Phonebooth dialogs`

**Page Behavior**

* Sound: `ivv:phone.business.ringtone`

**Availability**

* Dialogue **pb_first_3** (`153`) must be not yet seen (Before).
* Faction condition: mode `2`, faction `6`, stance `2`.

**NPC Text**

*RING RING, RING RING, RING RING...*

**Player Input Options**

* *pick up* (quests) — opens **pb_first_2** (`151`)
* *pick up* (quests) — opens **pb_first_2_alt** (`152`)
* *ignore* (close)

---

## pb_menu_1

<!-- Source: world/customnpcs/dialogs/Phonebooth dialogs/96.json -->
**Dialogue ID:** `96`
**Source group:** `Phonebooth dialogs`

**Page Behavior**

* Sound: `ivv:computer.button`

**NPC Text**

*RING RING, RING- click* Welcome back @p, I may have some more errands for you to run...

**Player Input Options**

* *No player options are configured.*

---

## pb_first_2

<!-- Source: world/customnpcs/dialogs/Phonebooth dialogs/151.json -->
**Dialogue ID:** `151`
**Source group:** `Phonebooth dialogs`

**Page Behavior**

* Sound: `ivv:computer.button`

**Availability**

* Dialogue **pb_first_2** (`151`) must be not yet seen (Before).
* Dialogue **pb_first_3** (`153`) must be not yet seen (Before).

**NPC Text**

*click* Why, hello there... I doubt you know who I am, but I most certainly know a lot about you, @p... not that I intend on ratting you out or sending harm your way. No, let's just say there's a business opportunity for you, one that I'm sure you'll find most lucrative...

**Player Input Options**

* Oh? Tell me more (cont.) — opens **pb_first_3** (`153`)
* What!? No way, I don't know what you're talking about! *hang up* (cancel)

---

## pb_first_2_alt

<!-- Source: world/customnpcs/dialogs/Phonebooth dialogs/152.json -->
**Dialogue ID:** `152`
**Source group:** `Phonebooth dialogs`

**Page Behavior**

* Sound: `ivv:computer.button`

**Availability**

* Dialogue **pb_first_2** (`151`) must be already seen (After).
* Dialogue **pb_first_3** (`153`) must be not yet seen (Before).

**NPC Text**

*click* Welcome back @p, have you reconsidered this business opportunity yet? I assure you that it pays well, if you can manage it without dying that is...

**Player Input Options**

* Oh fine, tell me more (cont.) — opens **pb_first_3** (`153`)
* *hang up* (close)

---

## pb_first_3

<!-- Source: world/customnpcs/dialogs/Phonebooth dialogs/153.json -->
**Dialogue ID:** `153`
**Source group:** `Phonebooth dialogs`

**NPC Text**

Good, good... remember, you're the one in public, so it's in your best interests to keep it subtle.

You're going to start small, and if you finish this task properly, I'll have more rewarding tasks in store for you... but I know the type of person you are.

You'll see it through to its end.

Down the road you'll find city hall - lavish at the taxpayer's expense. You will be searching through the desks of a few officials' desks for a document that will help... a friend of ours, so to speak. I want it brought safely and intact to my drop point at the Ghetto.

Don't mess this up, unless you want to find yourself losing your head.

*click- buzz... buzz... buzz...*

> Starts quest: **Paper Requisition (search)** (`156`).

**Player Input Options**

* *hang up* (close)
