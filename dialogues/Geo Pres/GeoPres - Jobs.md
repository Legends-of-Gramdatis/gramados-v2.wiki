# Gramados Island GeoPres - Local Starter Jobs

> Maintained local jobs presentation for Gramados Island. It introduces the three Starter Jobs handled by the Gramados Island Hiring Agency and uses the shared hiring hook for every application route.

# Structure

| Component | Page | Purpose |
|---|---|---|
| Local jobs selection | `GIJ.0` | Presents the three Starter Jobs available through the island's Hiring Agency |
| Royal Lumberjack | `GIJ.1` | Gives a short introduction to the island's forestry job |
| Concrete Factory Worker | `GIJ.2` | Gives a short introduction to concrete production |
| Terracotta Factory Worker | `GIJ.3` | Gives a short introduction to terracotta production |
| Shared application hook | Dialogue `623` | Starts the travel quest, unlocks the Hiring Agency, and closes the presentation |

`GIJ.0` can be reached from every Gramados Island Town Hall entry or from the island opportunities section. Each job page either leads to the shared Hiring Agency hook or ends with a natural closing phrase. There is no shortcut back to the selection page.

---

# Local Jobs Selection

## GIJ.0 - Starter Jobs on Gramados Island

<!-- Replaces: world/customnpcs/dialogs/GeoPres - Gramados Island/123.json -->
**Dialogue ID:** `123`
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

Gramados Island offers three Starter Jobs for people who want to earn their first income without purchasing a workplace: Royal Lumberjack, Concrete Factory Worker, and Terracotta Factory Worker.

The island also has professions tied to privately owned farms, garages, and other properties, but those follow a different path. Which Starter Job would you like to hear about?

**Player Input Options**

* Tell me about the Royal Lumberjack job.
  → **GIJ.1 - Gramados Royal Lumberjack**
* Tell me about concrete work.
  → **GIJ.2 - Concrete Factory Worker**
* Tell me about terracotta work.
  → **GIJ.3 - Terracotta Factory Worker**
* How do I apply for one of these jobs?
  → **Gramados Hiring Agency Hook** (`623`)
* That is all I needed, thank you.
  → **Closes the dialogue**

---

# Job Presentations

## GIJ.1 - Gramados Royal Lumberjack

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Jobs/110.json -->
**Dialogue ID:** `110`
**Source group:** `GeoPres - Jobs`

**NPC Text**

The Gramados Royal Lumberjack works from the Royal Sawmill in Pinoros Forest. Lumberjacks harvest trees from the designated worksite and deliver their logs into the island's timber market.

Different species carry different values, and varied deliveries are generally worth more than relying on a single kind of wood. The job requires little equipment, making it well suited to newcomers.

**Player Input Options**

* How do I apply for this job?
  → **Gramados Hiring Agency Hook** (`623`)
* Thank you. I know what to expect now.
  → **Closes the dialogue**

---

## GIJ.2 - Concrete Factory Worker

<!-- Rewrites and consolidates: world/customnpcs/dialogs/GeoPres - Jobs/130.json and 131.json -->
**Dialogue ID:** `130`
**Source group:** `GeoPres - Jobs`

**NPC Text**

Concrete Factory Workers produce construction materials at the Gramados Concrete Factory in Gramados City. Workers obtain sand, gravel, and clay, operate the factory's production machinery, then deliver the finished concrete through its export market.

The factory provides the costly industrial equipment, though workers must still manage their supply of raw materials and choose production according to demand.

**Player Input Options**

* How do I apply for this job?
  → **Gramados Hiring Agency Hook** (`623`)
* Thank you. I know what to expect now.
  → **Closes the dialogue**

---

## GIJ.3 - Terracotta Factory Worker

<!-- Rewrites and consolidates: world/customnpcs/dialogs/GeoPres - Jobs/132.json and 133.json -->
**Dialogue ID:** `132`
**Source group:** `GeoPres - Jobs`

**NPC Text**

Terracotta Factory Workers continue one of Gramados City's older industries. They obtain clay, fuel, and mortar, then use the factory to produce bricks, pots, and other terracotta goods for export.

The work offers several possible products rather than one fixed output, allowing workers to adapt their production to available materials and changing demand.

**Player Input Options**

* How do I apply for this job?
  → **Gramados Hiring Agency Hook** (`623`)
* Thank you. I know what to expect now.
  → **Closes the dialogue**

---

# Backend Integration Notes

These notes are not player-facing dialogue.

## Entry Wiring

| Origin | Target |
|---|---|
| Gramados City Town Hall entry — **The Jobs** | `GIJ.0 - Starter Jobs on Gramados Island` (`123`) |
| Blackrode Town Hall entry — **The Jobs** | `GIJ.0 - Starter Jobs on Gramados Island` (`123`) |
| Future Gramados Island Town Hall entries — **The Jobs** | `GIJ.0 - Starter Jobs on Gramados Island` (`123`) |
| Gramados Island opportunities section | `GIJ.0 - Starter Jobs on Gramados Island` (`123`) |

## Hook Wiring

Every **How do I apply?** option targets **Gramados Hiring Agency Hook** (`623`), maintained in:

`dialogues/Hiring Agency/HIRE AGENCY - Gramados Hook.md`

Opening dialogue `623` must:

* start **Gramados Hiring Agency** quest `115`;
* unlock the main Gramados Island Hiring Agency dialogue;
* close without returning to `GIJ.0`.

## Reused and Retired Pages

| Dialogue ID | Treatment |
|---|---|
| `123` | Rewritten as `GIJ.0` |
| `110` | Rewritten as `GIJ.1` |
| `130` | Rewritten and shortened as `GIJ.2` |
| `132` | Rewritten and shortened as `GIJ.3` |
| `114` | Rename **ZEPRECATED - HTGAJ - Farmer** and retire the old generic Farmer application page |
| `124` | Rename **ZEPRECATED - HTGAJ - Gramados Citrus Farmer** and retire it; citrus farming is an Advanced property-based profession |
| `131` | Rename **ZEPRECATED - HTGAJ - Concrete Factory - Gramados - p2** and retire it after consolidation into **Concrete Factory Worker** |
| `133` | Rename **ZEPRECATED - HTGAJ - Terracotta Factory - p2** and retire it after consolidation into **Terracotta Factory Worker** |

`ZEPRECATED` is the intentional maintenance prefix used to sort retired pages at the end of the CustomNPCs dialogue list.

## Content Boundaries

* This branch presents only the Starter Jobs directly managed by the Gramados Island Hiring Agency.
* Gramados Island currently permits up to two simultaneous Starter Jobs, but the exact limit is not stated in the presentation pages so configuration can change without making the guide obsolete.
* Citrus Farmer and Mechanic are Advanced professions unlocked through qualifying property ownership or trusted access. They are acknowledged but not presented as Hiring Agency jobs.
* Exact wages, prices, stock values, production recipes, and job limits are intentionally omitted.
* Detailed worksite tours remain in the dedicated Starter Jobs Tour questline.
* Player-facing text does not use backend structural terminology.
