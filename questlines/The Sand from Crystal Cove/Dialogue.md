# Dialogue - The Sand from Anse des Eaux-Claires

> Generated from the live CustomNPCs data at main-repository revision `8b58c03`.
> Page IDs, links, quest triggers, locks, and commands are retained for maintenance.

## Glass or Gossip?

<!-- Source: world/customnpcs/dialogs/The Sand from Crystal Cove/586.json -->
**Dialogue ID:** `586`
**Source group:** `The Sand from Crystal Cove`

**Availability**

* Quest **Deliver the Sand** (`161`) must be not finished (Before).

**NPC Text**

Ah, welcome! Here for fine glassware or idle talk?

*Her eyes twinkle.*

Both are free, but one costs more time.

**Player Input Options**

* I'd like to buy glassware. - role
* I'm curious about this place. - opens **Glass Roots** (`587`)

---

## Glass Roots

<!-- Source: world/customnpcs/dialogs/The Sand from Crystal Cove/587.json -->
**Dialogue ID:** `587`
**Source group:** `The Sand from Crystal Cove`

**NPC Text**

You're standing in what used to be a barn, believe it or not. We shaped it into this workshop bit by bit.

*She gestures around with a faint smile.*

Every pane, every shelf - handmade. And hot as a furnace in summer.

**Player Input Options**

* Why here, of all places? - opens **Rivaldarin's Edge** (`588`)
* Interesting. I'll look around. - disabled

---

## Rivaldarin's Edge

<!-- Source: world/customnpcs/dialogs/The Sand from Crystal Cove/588.json -->
**Dialogue ID:** `588`
**Source group:** `The Sand from Crystal Cove`

**NPC Text**

This ridge is the very border of Rivaldarin and Les Monts de Vermeil. The lands historically associated with Maison de Calminier end where the tree line fades.

*She taps the window.*

Everything here must be hauled in. That's why I make my own.

**Player Input Options**

* And the glass itself? - opens **A Secret Sand** (`589`)
* That's a long way. Maybe later. - disabled

---

## A Secret Sand

<!-- Source: world/customnpcs/dialogs/The Sand from Crystal Cove/589.json -->
**Dialogue ID:** `589`
**Source group:** `The Sand from Crystal Cove`

**NPC Text**

Not all sand is equal. I use what I can find nearby, but the purest comes from a far-off place...

*She hesitates, then lowers her voice.*

Anse des Eaux-Claires.

**Player Input Options**

* That name sounds magical. - opens **One Long Day** (`590`)

---

## One Long Day

<!-- Source: world/customnpcs/dialogs/The Sand from Crystal Cove/590.json -->
**Dialogue ID:** `590`
**Source group:** `The Sand from Crystal Cove`

**NPC Text**

Sometimes I make the trip - but it's far. You'd have to cross half the island, past Mont Florne, all the way to the southwestern coast.

*She exhales.*

It takes the car and most of the day. That's time I can't spend shaping glass or being with my family.

**Player Input Options**

* Would it help if I fetched some for you? - opens **No Sand Wasted** (`591`)
* Thanks for the story.

---

## No Sand Wasted

<!-- Source: world/customnpcs/dialogs/The Sand from Crystal Cove/591.json -->
**Dialogue ID:** `591`
**Source group:** `The Sand from Crystal Cove`

**Availability**

* Quest **Across the Island** (`159`) must be available to start (Can Start).

**NPC Text**

*Her eyes brighten.*

You'd really go? I need only a small amount - from the little dune in the lagoon itself.

*She leans closer.*

It glimmers in the light. You'll know it when you see it.

> Starts quest: **Across the Island** (`159`).

**Player Input Options**

* *No player options are configured.*

---

## Back Again?

<!-- Source: world/customnpcs/dialogs/The Sand from Crystal Cove/592.json -->
**Dialogue ID:** `592`
**Source group:** `The Sand from Crystal Cove`

**Availability**

* Quest **Return to the Atelier** (`160`) must be finished (After).

**NPC Text**

Ah, the dune-runner returns! Here to browse, chat, or take another scenic drive across Foréval?

**Player Input Options**

* I'd like to buy more glassware. - role
* Remind me of the story of this place. - opens **Glass Roots** (`587`)
* Need another batch of sand? - opens **No Sand Wasted** (`591`)
