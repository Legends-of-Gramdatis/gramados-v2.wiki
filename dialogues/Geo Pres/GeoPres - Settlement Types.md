# Shared Dialogue - Settlement Types

> This island-neutral dialogue explains the settlement categories used throughout GeoPres. It is a **stick**: every page has one immersive continuation, there are no shortcuts within it, and the final page closes the dialogue.

## s0 - Understanding Settlements

**Dialogue ID:** *Unassigned*  
**Proposed source group:** `GeoPres - Settlement Types`

**NPC Text**

Not every inhabited place in Gramados is organized on the same scale. Some are little more than a handful of neighbours, while others contain entire districts and serve thousands of people.

For local presentations, settlements are grouped into four broad types: hamlets, villages, towns, and cities.

**Player Input Options**

* What is the smallest kind of settlement?
  → **s1 - Hamlets**

---

## s1 - Hamlets

**Dialogue ID:** *Unassigned*

**NPC Text**

A hamlet is a small cluster of homes, farms, workshops, or other workplaces. It may have a name and a clear local identity, but it does not have its own Town Hall.

When an island has several hamlets, a local guide will usually present them together rather than listing each one alongside the island’s larger settlements.

**Player Input Options**

* When does a hamlet become a village?
  → **s2 - Villages**

---

## s2 - Villages

**Dialogue ID:** *Unassigned*

**NPC Text**

A village is a larger and more established community. It has enough homes, services, or workplaces to form a recognizable local centre, and it has its own Town Hall.

The Town Hall gives visitors a place to learn about both the village and the wider island around it.

**Player Input Options**

* What distinguishes a town from a village?
  → **s3 - Towns**

---

## s3 - Towns

**Dialogue ID:** *Unassigned*

**NPC Text**

A town is larger and more complex than a village. It usually has several internal streets, a wider range of services, and one or more notable landmarks.

A town may be divided into named zones, but those areas are not substantial enough to be treated as full districts.

**Player Input Options**

* And what makes a place a city?
  → **s4 - Cities**

---

## s4 - Cities

**Dialogue ID:** *Unassigned*

**NPC Text**

A city is a settlement on a much greater scale. It contains major avenues, distinct districts, extensive services and infrastructure, and several kinds of employment.

Its districts can have identities, landmarks, and opportunities of their own, so a city's local presentation may branch much more deeply than that of a village or town.

**Player Input Options**

* Thank you, that makes sense.
  → **Closes the dialogue**

---

# Backend Integration Notes

These notes are not player-facing dialogue.

* The settlement node of any island presentation may link an option such as **What do these settlement types mean?** to `s0`.
* The pages must remain a linear stick: `s0 → s1 → s2 → s3 → s4 → close`.
* Do not add a return-to-node option. The same shared stick may be entered from island presentations with different structures and entry points.
* Hamlets should appear beneath an island-specific secondary node when several exist; the shared dialogue only defines the category.
* This dialogue does not decide the category of any named settlement. Those classifications belong to each island's maintained GeoPres.
