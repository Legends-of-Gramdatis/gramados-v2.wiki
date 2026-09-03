# Dialogue - Petrolton

> Generated from the live CustomNPCs data at main-repository revision `962d385`.
> Page IDs, links, quest triggers, locks, and commands are retained for maintenance.

## elzou_start

<!-- Source: world/customnpcs/dialogs/Petrolton dialog stuffs/69.json -->
**Dialogue ID:** `69`
**Source group:** `Petrolton dialog stuffs`

**Page Behavior**

* Sound: `minecraft:entity.villager.no`

**Availability**

* Quest **Fishy Situation** (`14`) must be available to start (Can Start).
* Faction condition: mode `2`, faction `2`, stance `2`.

**NPC Text**

This is horrible, there's no fish left in the back freezer! I won't be able to make my famous Fish Delish dish...

**Player Input Options**

* I can get some fish for you! (quest) — opens **elzou_fish** (`70`)
* Sucks for you! (close)

---

## elzou_fish

<!-- Source: world/customnpcs/dialogs/Petrolton dialog stuffs/70.json -->
**Dialogue ID:** `70`
**Source group:** `Petrolton dialog stuffs`

**Page Behavior**

* Sound: `minecraft:entity.villager.yes`

**NPC Text**

Oh, thank you! I'll need 7x Raw Fish, 5x Raw Salmon and 3 Raw Bass.

> Starts quest: **Fishy Situation** (`14`).

**Player Input Options**

* I'll get right on it! (close)

---

## elzou_getlost

<!-- Source: world/customnpcs/dialogs/Petrolton dialog stuffs/73.json -->
**Dialogue ID:** `73`
**Source group:** `Petrolton dialog stuffs`

**Availability**

* Faction condition: mode `1`, faction `2`, stance `2`.

**NPC Text**

Get out of here, dirty crook! I don't need you ruining my restaurant's reputation with your criminal ways.

**Player Input Options**

* Alright, I'm going! (close)

---

## hobo_takethis

<!-- Source: world/customnpcs/dialogs/Petrolton dialog stuffs/77.json -->
**Dialogue ID:** `77`
**Source group:** `Petrolton dialog stuffs`

**Page Behavior**

* Sound: `customnpcs:human.male.heroic.attack`

**Availability**

* Dialogue **hobo_takethis** (`77`) must be not yet seen (Before).

**NPC Text**

Here... *hic* I found this somewhere... it's scary, I don't want it.

*You've been given some sort of ID card, it's thick and has lots of strange writing on it - there's also IVLABS printed on the back.*

**Player Input Options**

* Thanks..? Oh, wait! The ID Card! (close) — runs `give @dp mts:ivv.idcard_cowboycosmic`

---

## hobo_beg

<!-- Source: world/customnpcs/dialogs/Petrolton dialog stuffs/78.json -->
**Dialogue ID:** `78`
**Source group:** `Petrolton dialog stuffs`

**Page Behavior**

* Sound: `customnpcs:human.male.heroic.attack`

**Availability**

* Quest **Cardly Valuable** (`16`) must be not active.

**NPC Text**

I'm hungry... could you spare me some food?

**Player Input Options**

* I could find something to feed you (quest) — opens **hobo_bread** (`79`)
* Sorry, I don't have anything right now... (close)

---

## hobo_bread

<!-- Source: world/customnpcs/dialogs/Petrolton dialog stuffs/79.json -->
**Dialogue ID:** `79`
**Source group:** `Petrolton dialog stuffs`

**Page Behavior**

* Sound: `customnpcs:human.male.heroic.attack`

**NPC Text**

I'd love bread... I miss bread... *hic*

> Starts quest: **Brot's to give** (`172`).

**Player Input Options**

* I'll be back (close)

---

## quest_test_ff

<!-- Source: world/customnpcs/dialogs/Petrolton dialog stuffs/213.json -->
**Dialogue ID:** `213`
**Source group:** `Petrolton dialog stuffs`

**NPC Text**

Help! The firefreaks are nearby

**Player Input Options**

* On it (quest) — opens **quest_test_ff_accept** (`214`)
* No way! (close)

---

## quest_test_ff_accept

<!-- Source: world/customnpcs/dialogs/Petrolton dialog stuffs/214.json -->
**Dialogue ID:** `214`
**Source group:** `Petrolton dialog stuffs`

**NPC Text**

Thank you!

> Starts quest: **Dousing Evil** (`53`).

**Player Input Options**

* *No player options are configured.*
