# Greenfield Island GeoPres - Blockingham

> Maintained Town Hall entry and settlement presentation for Blockingham. The Town Hall welcome leads to the reusable Greenfield Island guide; the town presentation is selected separately from the island's settlements page.

# Structure

| Component | Pages | Purpose |
|---|---|---|
| Blockingham Town Hall entry | `BHE.0` | Welcomes players beginning the island presentation in Blockingham |
| Reusable subject choice | `GF.H0` | Shared island, settlements, and jobs selection maintained in `GeoPres - Greenfield Island.md` |
| Blockingham presentation | `BH.0 → BH.1 → BH.2` | Introduces the town's rural setting, practical services, and relationship with the countryside |

The Town Hall entry establishes the player's location, then hands off to the reusable island guide. Blockingham's presentation is selected separately from the Greenfield Island settlements page. Its final page can return to that settlement selection, return to the general island guide, or close.

---

# Blockingham Town Hall Entry

## BHE.0 - Welcome to Blockingham Town Hall

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Blockingham`

**NPC Text**

Welcome to Blockingham Town Hall. You are in Greenfield Island's smaller principal settlement, surrounded by the farmland, woodland, and rural roads that define much of the island.

Blockingham is modest, but it provides a useful local centre for people living and working in this part of Greenfield.

**Player Input Options**

* What can you help me discover?
  → **GF.H0 - Greenfield Island Guide** (`99`)

---

# Blockingham Presentation

## BH.0 - Blockingham

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Blockingham`

**NPC Text**

Blockingham is a compact inland town shaped by its place in Greenfield's countryside. It does not have Springfield's port or range of businesses, but it gives the surrounding rural area a recognisable civic centre.

Its smaller scale keeps daily life close to the farms, roads, and working landscape beyond the town itself.

**Player Input Options**

* What can people find in the town?
  → **BH.1 - Practical Local Services** (**Unassigned dialogue ID**)

---

## BH.1 - Practical Local Services

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Blockingham`

**NPC Text**

Blockingham concentrates a small but practical set of services. Town Hall provides its civic presence, while the fuel station, repair shop, parking, and multi-service facility support residents and people travelling through the surrounding countryside.

The town is best understood as a local service point rather than a major commercial centre.

**Player Input Options**

* How does Blockingham fit into Greenfield Island?
  → **BH.2 - A Town for the Countryside** (**Unassigned dialogue ID**)

---

## BH.2 - A Town for the Countryside

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Blockingham`

**NPC Text**

Blockingham gives Greenfield's more distant farms and rural properties a nearby place for essential services, vehicle support, and civic matters. Its value comes from serving that wider landscape without trying to become another Springfield.

For visitors, it also offers a quieter view of Greenfield: a small town whose purpose is closely tied to the countryside around it.

**Player Input Options**

* Tell me about another settlement.
  → **GF.S0 - Settlements of Greenfield Island** (`104`)
* What else can you tell me about Greenfield Island?
  → **GF.H0 - Greenfield Island Guide** (`99`)
* Thank you. I understand Blockingham much better now.
  → **Closes the dialogue**

---

# Backend Integration Notes

These notes are not player-facing dialogue.

## Entry Wiring

| Origin | Target |
|---|---|
| Blockingham Town Hall NPC | `BHE.0 - Welcome to Blockingham Town Hall` (**Unassigned dialogue ID**) |
| `BHE.0` completion | `GF.H0 - Greenfield Island Guide` (`99`) |
| `GF.S0 - Settlements of Greenfield Island` option **Blockingham** | `BH.0 - Blockingham` (**Unassigned dialogue ID**) |
| `BH.2` option **another settlement** | `GF.S0 - Settlements of Greenfield Island` (`104`) |
| `BH.2` option **something else on the island** | `GF.H0 - Greenfield Island Guide` (`99`) |

All four Blockingham pages are new and require dialogue IDs. Create them in a new `GeoPres - Blockingham` source group, then replace the unassigned targets in this document and in `GeoPres - Greenfield Island.md`.

## Content Boundaries

* Only services confirmed by the current map data are named: Town Hall, fuel station, repair shop, parking, and multi-service facility.
* No unsupported founding date, event, historical figure, industry, landmark, or property-value claim is introduced.
* Specific jobs are not assigned to Blockingham; island-wide job mechanics remain in `GeoPres - Greenfield Jobs.md`.
* `BH.0` through `BH.2` form one uninterrupted linear presentation. There are no shortcuts within it.
* `BH.2` must not return to the Blockingham Town Hall welcome.
