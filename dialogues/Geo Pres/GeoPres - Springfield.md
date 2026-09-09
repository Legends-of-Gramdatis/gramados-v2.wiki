# Greenfield Island GeoPres - Springfield

> Maintained Town Hall entry and settlement presentation for Springfield. The Town Hall welcome leads to the reusable Greenfield Island guide; the town presentation is selected separately from the island's settlements page.

# Structure

| Component | Pages | Purpose |
|---|---|---|
| Springfield Town Hall entry | `SFE.0` | Welcomes players beginning the island presentation in Springfield |
| Reusable subject choice | `GF.H0` | Shared island, settlements, and jobs selection maintained in `GeoPres - Greenfield Island.md` |
| Springfield presentation | `SF.0 → SF.1 → SF.2 → SF.3` | Introduces the town's role, services, workplaces, waterfront, and newcomer facilities |

The Town Hall entry establishes the player's location, then hands off to the reusable island guide. Springfield's presentation is selected separately from the Greenfield Island settlements page. Its final page can return to that settlement selection, return to the general island guide, or close.

---

# Springfield Town Hall Entry

## SFE.0 - Welcome to Springfield Town Hall

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Springfield/98.json -->
**Dialogue ID:** `98`
**Source group:** `GeoPres - Springfield`

**NPC Text**

Welcome to Springfield Town Hall. You are in Greenfield Island's principal service town, where the surrounding countryside meets shops, public services, local industry, and the waterfront.

From here, I can help you understand Springfield, Greenfield Island, and the opportunities available across it.

**Player Input Options**

* What can you help me discover?
  → **GF.H0 - Greenfield Island Guide** (`99`)

---

# Springfield Presentation

## SF.0 - Springfield

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Springfield/105.json -->
**Dialogue ID:** `105`
**Source group:** `GeoPres - Springfield`

**NPC Text**

Springfield is Greenfield Island's main service town. Farms and woodland surround it, but within the town you will find civic buildings, shops, workplaces, and transport facilities serving residents from across the island.

It is compact compared with Gramados City, yet it concentrates much of what people need for daily life and business on Greenfield.

**Player Input Options**

* What services can I find here?
  → **SF.1 - Services and Daily Life** (`106`)

---

## SF.1 - Services and Daily Life

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Springfield/106.json -->
**Dialogue ID:** `106`
**Source group:** `GeoPres - Springfield`

**NPC Text**

Springfield brings many everyday services together. Its bank, post office, market, shops, fuel station, parking, and multi-service facility make it a practical base for residents of the town and nearby farms.

These services give Greenfield a local centre of its own, reducing the need to travel to Gramados City for every purchase, errand, or administrative task.

**Player Input Options**

* What kind of work takes place around Springfield?
  → **SF.2 - Work and Industry** (`108`)

---

## SF.2 - Work and Industry

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Springfield/108.json -->
**Dialogue ID:** `108`
**Source group:** `GeoPres - Springfield`

**NPC Text**

Springfield supports several parts of Greenfield's economy. Timber Creek Sawmill organises the island's lumber trade near the town's eastern entrance, while local shops supply farms and households.

The Springfield Garage and nearby junkyard also support vehicle work, giving qualified Mechanics access to repairs, parts, and salvage without leaving the island.

**Player Input Options**

* What should a newcomer know about the waterfront?
  → **SF.3 - Port, Beach, and Newcomers** (**Unassigned dialogue ID**)

---

## SF.3 - Port, Beach, and Newcomers

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Springfield`

**NPC Text**

Springfield Port gives the town access to maritime travel and trade, with boat services, parking, and the beach close by. The waterfront is both useful infrastructure and one of the town's more relaxed public areas.

Newcomers can also stay at The Green Stay while they begin exploring Greenfield and decide where to settle or work.

**Player Input Options**

* Tell me about another settlement.
  → **GF.S0 - Settlements of Greenfield Island** (`104`)
* What else can you tell me about Greenfield Island?
  → **GF.H0 - Greenfield Island Guide** (`99`)
* Thank you. I understand Springfield much better now.
  → **Closes the dialogue**

---

# Backend Integration Notes

These notes are not player-facing dialogue.

## Entry Wiring

| Origin | Target |
|---|---|
| Springfield Town Hall NPC | `SFE.0 - Welcome to Springfield Town Hall` (`98`) |
| `SFE.0` completion | `GF.H0 - Greenfield Island Guide` (`99`) |
| `GF.S0 - Settlements of Greenfield Island` option **Springfield** | `SF.0 - Springfield` (`105`) |
| `SF.3` option **another settlement** | `GF.S0 - Settlements of Greenfield Island` (`104`) |
| `SF.3` option **something else on the island** | `GF.H0 - Greenfield Island Guide` (`99`) |

The old two-choice welcome is replaced by the direct hand-off from `SFE.0` to `GF.H0`. No separate local subject selector is required.

## Existing Page Reuse

| Dialogue ID | New page |
|---|---|
| `98` | `SFE.0 - Welcome to Springfield Town Hall` |
| `105` | `SF.0 - Springfield` |
| `106` | `SF.1 - Services and Daily Life` |
| `108` | `SF.2 - Work and Industry` |

`SF.3 - Port, Beach, and Newcomers` is new and requires a dialogue ID in the `GeoPres - Springfield` source group.

## Content Boundaries

* Springfield is presented as Greenfield's principal service town without comparing exact population or property values.
* The town presentation mentions services by category rather than attempting to document every business.
* Detailed island transport belongs to the Greenfield Island infrastructure pages.
* Detailed Timber Creek and port presentations belong to the island's landmarks pages.
* Job mechanics and application routes belong to `GeoPres - Greenfield Jobs.md`.
* `SF.0` through `SF.3` form one uninterrupted linear presentation. There are no shortcuts within it.
* `SF.3` must not return to the Springfield Town Hall welcome.
