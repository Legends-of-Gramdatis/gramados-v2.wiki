# Gramados Island GeoPres - Blackrode

> Blackrode's maintained Town Hall entry and settlement presentation. The player-facing text never uses the backend terms `GeoPres`, `entry point`, `stick`, `node`, or `branch`.

# Structure

| Component | Pages | Purpose |
|---|---|---|
| Blackrode Town Hall entry | `BE.0` | Custom welcome for players beginning the island presentation in Blackrode |
| Reusable subject choice | `GI.H0` | Shared island, settlements, and jobs selection maintained in `GeoPres - Gramados Island.md` |
| Blackrode town presentation | `BT.0 → BT.1 → BT.2 → BT.3 → BT.4 → BT.5` | Linear presentation of Blackrode's identity and development |

The Town Hall entry establishes the player's location, then hands off to the reusable island guide. Blackrode's town presentation is selected separately from the Gramados Island settlements page. Its final page can return to that settlement selection, return to the general island guide, or close.

---

# Blackrode Town Hall Entry

## BE.0 - Welcome to Blackrode

**Dialogue ID:** `716`
**Source group:** `GeoPres - Blackrode`

**NPC Text**

Welcome to Blackrode. Few places on Gramados Island wear their history as openly as this town.

An old village survives beneath layers of worker housing, roadside development, empty plots, and reconstruction, all beneath the enormous Twingo Juice Factory. Blackrode has been rebuilt so many times that its mismatched appearance has become part of its identity.

**Player Input Options**

* What can you help me discover?
  → **GI.H0 - Gramados Island Guide** (`115`)

---

# Blackrode Town Presentation

## BT.0 - Blackrode Today

**Dialogue ID:** `718`
**Source group:** `GeoPres - Blackrode`

**NPC Text**

Blackrode is a town of contrasts. Small old houses and fragments of its former village stand beside later worker housing, modern roadside buildings, a vast truck stop, and one of the largest industrial facilities on the island.

It can appear disorderly, but every layer reflects a different attempt to keep the town alive.

**Player Input Options**

* What stood here before all of that?
  → **BT.1 - The Citrus Village** (`719`)

---

## BT.1 - The Citrus Village

**Dialogue ID:** `719`

**NPC Text**

Blackrode began as a pleasant village surrounded by citrus farms. Its homes were modest, its centre compact, and much of local life depended on the orchards and the trade they supported.

That quiet identity began to disappear when the Twingo Juice Factory established itself beside the village and expanded.

**Player Input Options**

* What changed when the factory arrived?
  → **BT.2 - Becoming a Factory Town** (`720`)

---

## BT.2 - Becoming a Factory Town

**Dialogue ID:** `720`

**NPC Text**

As the factory grew, Blackrode had to house a rapidly expanding workforce. Older buildings were altered or demolished, new homes were added wherever space allowed, and the village spread around the needs of industrial life.

The factory brought work and population, but it also reshaped Blackrode faster than the town could develop a consistent character.

**Player Input Options**

* What happened when the factory needed fewer workers?
  → **BT.3 - Automation and Decline** (`721`)

---

## BT.3 - Automation and Decline

**Dialogue ID:** `721`

**NPC Text**

Over time, increasing automation reduced the factory's workforce. Many former workers left Blackrode, and as the population declined, residents whose livelihoods depended on those workers also moved away.

Shops closed, houses emptied, and neglected buildings fell into ruin. The town that had expanded for the factory no longer had enough people or activity to sustain itself.

**Player Input Options**

* Was anything done to revive the town?
  → **BT.4 - The Freight Revival** (`722`)

---

## BT.4 - The Freight Revival

**Dialogue ID:** `722`

**NPC Text**

During the 680s GE, a large part of Blackrode was demolished to make room for a giant truck stop. The plan was to use freight traffic to bring business and activity back to the struggling town.

It helped create a new roadside economy, but much of Blackrode's historic centre was lost in the process. A project intended to revive the town also erased much of what remained of its original heart.

**Player Input Options**

* What is Blackrode like now?
  → **BT.5 - A Town of Many Layers** (`723`)

---

## BT.5 - A Town of Many Layers

**Dialogue ID:** `723`

**NPC Text**

Blackrode is now economically stable, though it never regained a single clear identity. Homes have been demolished, abandoned, repaired, rebuilt, and replaced throughout its history, leaving affordable housing from many periods and architectural styles side by side.

For people who can accept its industrial surroundings and irregular streets, Blackrode remains one of the more accessible places to settle on Gramados Island.

**Player Input Options**

* Tell me about another settlement.
  → **GI.S0 - Settlements of Gramados Island** (`122`)
* What else can you tell me about Gramados Island?
  → **GI.H0 - Gramados Island Guide** (`115`)
* Thank you. I understand Blackrode much better now.
  → **Closes the dialogue**

---

# Backend Integration Notes

These notes are not player-facing dialogue.

## Entry Wiring

| Origin | Target |
|---|---|
| Blackrode Town Hall NPC | `BE.0 - Welcome to Blackrode` (`716`) |
| `BE.0` completion | `GI.H0 - Gramados Island Guide` (`115`) |
| `GI.S0 - Settlements of Gramados Island` option **Blackrode** | `BT.0 - Blackrode Today` (`718`) |
| `BT.5` option **another settlement** | `GI.S0 - Settlements of Gramados Island` (`122`) |
| `BT.5` option **something else on the island** | `GI.H0 - Gramados Island Guide` (`115`) |

Dialogue `717`, formerly `BE.1 - What Can I Present?`, is replaced by the shared `GI.H0` selector. Rename it **ZEPRECATED - BE.1 - What Can I Present?** and remove all inbound links.

## Content Boundaries

* The Twingo Juice Factory is acknowledged as the force that reshaped Blackrode, but its detailed presentation belongs to the island's Landmarks branch.
* Specific jobs are not listed here; they belong to the shared Gramados Island Jobs branch.
* Exact property prices are not hardcoded. Blackrode is described only as offering comparatively affordable housing.
* The truck stop is explained through its effect on Blackrode. Its detailed services and infrastructure can be added later if confirmed.
* All pages in the town presentation form a linear stick with one player continuation per page.
* `BT.5` must not return to the Blackrode Town Hall welcome. It may return only to the island-wide settlements selection, the reusable island guide, or close.
