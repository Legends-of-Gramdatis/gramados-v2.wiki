# Dialogue - Harlow Weaponry Solutions

> Generated from the live CustomNPCs data at main-repository revision `8b58c03`.
> Page IDs, links, quest triggers, locks, and commands are retained for maintenance.

## p1.1 - Start

<!-- Source: world/customnpcs/dialogs/COMPANY - Harlow Weaponry Solutions/41.json -->
**Dialogue ID:** `41`
**Source group:** `COMPANY - Harlow Weaponry Solutions`

**Availability**

* Quest **Your Marksman License** (`112`) must be finished (After).
* Quest **Bandit Extermination: Desert Eagle Recovery** (`11`) must be not finished (Before).
* Faction condition: mode `2`, faction `6`, stance `0`.

**NPC Text**

Ah, you must be the one with the Marksman License I've heard about. I'm Clayton Harlow, owner of this place. Good timing too, because I've got a serious problem on my hands.

**Player Input Options**

* What's the issue? — opens **p1.2** (`335`)
* Not interested sorry. — disabled
* [Report Danniel to the Police] — disabled

---

## p1.2

<!-- Source: world/customnpcs/dialogs/COMPANY - Harlow Weaponry Solutions/335.json -->
**Dialogue ID:** `335`
**Source group:** `COMPANY - Harlow Weaponry Solutions`

**NPC Text**

We just had one of our delivery trucks ambushed by bandits while transporting a shipment of Desert Eagles and ammunition. Now, I'm left with a lot of missing goods and an even bigger headache. I can't let this slide, or they'll keep coming back.

**Player Input Options**

* So, what do you need from me? — opens **p1.3** (`336`)

---

## p1.3

<!-- Source: world/customnpcs/dialogs/COMPANY - Harlow Weaponry Solutions/336.json -->
**Dialogue ID:** `336`
**Source group:** `COMPANY - Harlow Weaponry Solutions`

**NPC Text**

I need someone with real skills to handle this. I want you to track down those bandits and take them out. I'm not talking about a simple scare, I want them gone. Kill at least 10 of them, and I'll make sure you're rewarded. You help me clean this up, and I'll pay you 10,000 grons for your trouble.

**Player Input Options**

* Consider it done. Where do I start? — opens **p1.4** (`337`)

---

## p1.4

<!-- Source: world/customnpcs/dialogs/COMPANY - Harlow Weaponry Solutions/337.json -->
**Dialogue ID:** `337`
**Source group:** `COMPANY - Harlow Weaponry Solutions`

**NPC Text**

Last we tracked them, they were camped out near Minchally Block. Be careful—these aren't amateurs, they know their way around weapons.

> Starts quest: **Bandit Extermination: Desert Eagle Recovery** (`11`).

**Player Input Options**

* I'll handle it. Anything else I need to know? — opens **p1.5** (`338`)

---

## p1.5

<!-- Source: world/customnpcs/dialogs/COMPANY - Harlow Weaponry Solutions/338.json -->
**Dialogue ID:** `338`
**Source group:** `COMPANY - Harlow Weaponry Solutions`

**NPC Text**

Just get the job done. And remember, the longer those bandits hold onto my weapons, the bigger the problem becomes. Return here once you've dealt with them.

**Player Input Options**

* I'll be back soon.

---

## p2 - Post-Completion

<!-- Source: world/customnpcs/dialogs/COMPANY - Harlow Weaponry Solutions/339.json -->
**Dialogue ID:** `339`
**Source group:** `COMPANY - Harlow Weaponry Solutions`

**Page Behavior**

* Escape-to-close is disabled.

**Availability**

* Quest **Bandit Extermination: Desert Eagle Recovery** (`11`) must be finished (After).
* Quest **Report to Clayton Harlow** (`113`) must be active.

**NPC Text**

Ah, you're back! Got those bandits sorted out?

**Player Input Options**

* Yes, I took down all 10 of them. The job's done. — opens **p2.1 - kill report** (`340`)
* I took down all 10 of them. And while I was there, I managed to recover some of the stolen cargo—3 Desert Eagles and ammo. — opens **p2.2 - kill and cargo report** (`341`)

---

## p2.1 - kill report

<!-- Source: world/customnpcs/dialogs/COMPANY - Harlow Weaponry Solutions/340.json -->
**Dialogue ID:** `340`
**Source group:** `COMPANY - Harlow Weaponry Solutions`

**NPC Text**

Good work. You've earned your pay. Here's the 10,000 Grons. Appreciate it.

**Player Input Options**

* *No player options are configured.*

---

## p2.2 - kill and cargo report

<!-- Source: world/customnpcs/dialogs/COMPANY - Harlow Weaponry Solutions/341.json -->
**Dialogue ID:** `341`
**Source group:** `COMPANY - Harlow Weaponry Solutions`

**NPC Text**

Oh? You got those guns back? That's more than I expected! You're going above and beyond, and I like that.

Tell you what, I'll bump up the reward to 15,000 Grons. And hey, I might need someone like you again. You stay in touch, alright?

> Starts quest: **Return the Cargo** (`114`).

**Player Input Options**

* Thanks. I'll keep in touch.

---

## p0 - Unavailable ML

<!-- Source: world/customnpcs/dialogs/COMPANY - Harlow Weaponry Solutions/447.json -->
**Dialogue ID:** `447`
**Source group:** `COMPANY - Harlow Weaponry Solutions`

**Availability**

* Quest **Your Marksman License** (`112`) must be not finished (Before).

**NPC Text**

Hold it right there. I don't do business with just anyone—especially not when it comes to firearms. You'll need an official Marksman License before we can talk. Get one, and maybe we'll have something to discuss.

**Player Input Options**

* *No player options are configured.*

---

## p0 - Unavailable Faction

<!-- Source: world/customnpcs/dialogs/COMPANY - Harlow Weaponry Solutions/448.json -->
**Dialogue ID:** `448`
**Source group:** `COMPANY - Harlow Weaponry Solutions`

**Availability**

* Faction condition: mode `1`, faction `6`, stance `0`.

**NPC Text**

I run a legitimate business, and I don't associate with criminals. Your record says otherwise. Clean up your act, and maybe—just maybe—we can talk.

**Player Input Options**

* *No player options are configured.*
