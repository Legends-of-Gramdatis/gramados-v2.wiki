# Quests - A Fountain Once Lost

> Generated from the live CustomNPCs data at main-repository revision `8b58c03`.
> Source paths and IDs are retained so this page can be maintained against the game files.

## Investigate the Silent Fountain

<!-- Source: world/customnpcs/quests/A Fountain Once Lost/124.json -->
**Quest ID:** `124`
**Source group:** `A Fountain Once Lost`

**Quest Log**

The fountain at the south end of Paseo Caldero has stopped working. I should go examine it to see what’s wrong.

**Objective**

* Travel to **Fuente de los Ecos**.

**Completion**

* Mode: Automatic.
* Completer: **Ernesto Ramiros**.

**On Completion**

I found a damaged valve and some lodged debris - it looks fixable with basic tools and a new part.

**Reward**

* Items (one selected at random):
  * 1 × `minecraft:tallgrass` (damage/meta `1`)
  * 1 × `minecraft:stick`
* XP: 0

**Repeatability**

* Not repeatable

> Completion triggers **Get a Replacement Valve** (`125`).

---

## Get a Replacement Valve

<!-- Source: world/customnpcs/quests/A Fountain Once Lost/125.json -->
**Quest ID:** `125`
**Source group:** `A Fountain Once Lost`

**Quest Log**

The old valve is cracked. I’ll need a replacement. Perhaps Ferretería, the local hardware shop south of town, might have one.

**Objective**

* Collect 1 × `engineersdecor:straight_pipe_valve`
* Required items are kept when the quest completes.
* Item damage/meta is ignored for matching.
* Item NBT is ignored for matching.

**Completion**

* Mode: Automatic.
* Completer: **Fuente de los Ecos**.

**On Completion**

I bought the new valve. Time to install it and see if this does the trick.

**Reward**

* Items: None
* XP: 0

**Repeatability**

* Not repeatable

> Completion triggers **Repair the Fountain** (`126`).

---

## Repair the Fountain

<!-- Source: world/customnpcs/quests/A Fountain Once Lost/126.json -->
**Quest ID:** `126`
**Source group:** `A Fountain Once Lost`

**Quest Log**

With the new valve in hand, I should return to the fountain and install it.

**Objective**

* Collect 1 × `engineersdecor:straight_pipe_valve`
* Required items are consumed when the quest completes.
* Item damage/meta is ignored for matching.
* Item NBT is ignored for matching.

**Completion**

* Mode: Turn in to an NPC or scripted target.
* Completer: **Fuente de los Ecos**.

**On Completion**

The water is flowing again! That should cheer up Ernesto.

**Reward**

* Items:
  * 1 × `variedcommodities:lead_pipe`
  * 1 × `minecraft:iron_nugget`
* XP: 20

**Repeatability**

* Not repeatable

> Completion triggers **Report Back to Ernesto** (`127`).

---

## Report Back to Ernesto

<!-- Source: world/customnpcs/quests/A Fountain Once Lost/127.json -->
**Quest ID:** `127`
**Source group:** `A Fountain Once Lost`

**Quest Log**

The fountain’s fixed. I should go tell Ernesto the good news.

**Objective**

* Complete dialogue **closure_ernesto_toolbox** (`470`).

**Completion**

* Mode: Automatic.
* Completer: **Fuente de los Ecos**.

**On Completion**

I told Ernesto the fountain’s working again. He seemed genuinely touched - maybe this little act meant more than I thought.

**Reward**

* Items:
  * 1 × `mts:mtsofficialpack.repairkit` - **Tinker’s Toolbox** - A well-worn kit filled with spare parts, old bolts, and Ernesto’s favorite screwdriver. It’s not fancy, but it gets the job done - just like him.
* XP: 0

**Repeatability**

* Not repeatable
