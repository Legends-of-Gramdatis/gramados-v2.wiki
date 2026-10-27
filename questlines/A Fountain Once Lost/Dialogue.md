# Dialogue - A Fountain Once Lost

> Generated from the live CustomNPCs data at main-repository revision `8b58c03`.
> Page IDs, links, quest triggers, locks, and commands are retained for maintenance.

## start_talk_ernesto

<!-- Source: world/customnpcs/dialogs/A Fountain Once Lost/469.json -->
**Dialogue ID:** `469`
**Source group:** `A Fountain Once Lost`

**Availability**

* Quest **Repair the Fountain** (`126`) must be not finished (Before).

**NPC Text**

Do you hear that? Exactly - nothing. The fountain’s gone quiet again. I swear this town’s charm is dying drop by drop. If you’re any good with your hands, maybe you could go take a look? It’s probably just some blockage or a busted valve.

> Starts quest: **Investigate the Silent Fountain** (`124`).

**Player Input Options**

* I'll check it out.

---

## closure_ernesto_toolbox

<!-- Source: world/customnpcs/dialogs/A Fountain Once Lost/470.json -->
**Dialogue ID:** `470`
**Source group:** `A Fountain Once Lost`

**Availability**

* Quest **Repair the Fountain** (`126`) must be finished (After).
* Dialogue **start_talk_ernesto** (`469`) must be already seen (After).

**NPC Text**

Ah, look at that! The water’s flowing like it did when I was a kid. You’ve got a good eye and a steady hand - not everyone would’ve noticed the misaligned pipe.

Here, take this. I don’t really need it anymore, but it’s helped me fix more things than I can count. Consider it a thank-you - and maybe a bit of luck.

**Player Input Options**

* Thanks, Ernesto.

---

## default_talk_ernesto

<!-- Source: world/customnpcs/dialogs/A Fountain Once Lost/471.json -->
**Dialogue ID:** `471`
**Source group:** `A Fountain Once Lost`

**Availability**

* Quest **Report Back to Ernesto** (`127`) must be finished (After).

**NPC Text**

Every time I hear the fountain now, I remember there’s still good folks in this town.

**Player Input Options**

* See you around.
