# Dialogue - Gun Tokens

> Generated from the live CustomNPCs data at main-repository revision `962d385`.
> Page IDs, links, quest triggers, locks, and commands are retained for maintenance.

## 1

<!-- Source: world/customnpcs/dialogs/Gun Licenses/31.json -->
**Dialogue ID:** `31`
**Source group:** `Gun Licenses`

**NPC Text**

Hello @p! Welcome! Have a seat. So, if I am correct you are here to get yourself a gun license? Or are you here just to understand how it works?

**Player Input Options**

* Yes — opens **1:1** (`32`)
* I'm here to get more info — opens **1:2** (`36`)
* No, sorry.

---

## 1:1

<!-- Source: world/customnpcs/dialogs/Gun Licenses/32.json -->
**Dialogue ID:** `32`
**Source group:** `Gun Licenses`

**Page Behavior**

* Uses the dialogue-choice wheel.
* Hides the NPC while this page is displayed.

**NPC Text**

Ok great! Just so you know: it isn't an easy thing to get. First, I must know you faction level, and I think you are clean on that part of the test. You need Civility-neutral faction to get a pistol license, Civility-neutral faction and Criminality-neutral or below faction for light-rifle, and Civility-friendly faction for shotguns.

What license do you need?

**Player Input Options**

* Pistol — opens **1:1:pistol** (`33`)
* Light-Rifle — opens **1:1:light-rifle** (`34`)
* Shotgun — opens **1:1:shotgun** (`35`)

---

## 1:1:pistol

<!-- Source: world/customnpcs/dialogs/Gun Licenses/33.json -->
**Dialogue ID:** `33`
**Source group:** `Gun Licenses`

**NPC Text**

Great. Now if your faction reputation fits in the rules, you should have your pistol license next time you enter this room.

**Player Input Options**

* *No player options are configured.*

---

## 1:1:light-rifle

<!-- Source: world/customnpcs/dialogs/Gun Licenses/34.json -->
**Dialogue ID:** `34`
**Source group:** `Gun Licenses`

**NPC Text**

Great. Now if your faction reputation fits in the rules, you should have your light-rifle license next time you enter this room.

**Player Input Options**

* *No player options are configured.*

---

## 1:1:shotgun

<!-- Source: world/customnpcs/dialogs/Gun Licenses/35.json -->
**Dialogue ID:** `35`
**Source group:** `Gun Licenses`

**NPC Text**

Great. Now if your faction reputation fits in the rules, you should have your shotgun license next time you enter this room.

**Player Input Options**

* *No player options are configured.*

---

## 1:2

<!-- Source: world/customnpcs/dialogs/Gun Licenses/36.json -->
**Dialogue ID:** `36`
**Source group:** `Gun Licenses`

**NPC Text**

Let me explain briefly how it works. When you have your license, you'll need to come to the token distribution service (in the center of the second floor in this same town hall) and there you'll be able to ask for your gun tokens. They should be free.

**Page Effects**

* Faction `3`: +5 points

**Player Input Options**

* Ok thank you!

---

## token giveaway

<!-- Source: world/customnpcs/dialogs/Gun Licenses/37.json -->
**Dialogue ID:** `37`
**Source group:** `Gun Licenses`

**Page Behavior**

* Uses the dialogue-choice wheel.
* Hides the NPC while this page is displayed.

**NPC Text**

Hello, I bet you are here for guns or ammo, right?

What token do you need?

**Player Input Options**

* Pistol Tokens — opens **Token Givaway - pistol** (`38`)
* Light-Rifle Tokens — opens **Token Givaway - light-rifle** (`39`)
* Shotgun Tokens — opens **Token Givaway - shotgun** (`40`)
* None

---

## Token Givaway - pistol

<!-- Source: world/customnpcs/dialogs/Gun Licenses/38.json -->
**Dialogue ID:** `38`
**Source group:** `Gun Licenses`

**NPC Text**

Sure, bring me your license and I'll give you 1 gun token and 5 ammo tokens.

> Starts quest: **Pistol Token** (`8`).

**Player Input Options**

* *No player options are configured.*

---

## Token Givaway - light-rifle

<!-- Source: world/customnpcs/dialogs/Gun Licenses/39.json -->
**Dialogue ID:** `39`
**Source group:** `Gun Licenses`

**NPC Text**

Sure, bring me your license and I'll give you 1 gun token and 5 ammo tokens.

> Starts quest: **Light-Rifle Token** (`9`).

**Player Input Options**

* *No player options are configured.*

---

## Token Givaway - shotgun

<!-- Source: world/customnpcs/dialogs/Gun Licenses/40.json -->
**Dialogue ID:** `40`
**Source group:** `Gun Licenses`

**NPC Text**

Sure, bring me your license and I'll give you 1 gun token and 5 ammo tokens.

> Starts quest: **Shotgun Token** (`10`).

**Player Input Options**

* *No player options are configured.*
