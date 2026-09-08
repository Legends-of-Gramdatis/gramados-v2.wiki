# Gramados Island GeoPres - Island-Wide Presentation

> Maintained island-wide presentation for Gramados Island. Custom Town Hall welcomes are separate entry points, but each one leads to the same reusable subject selection. The backend term `GeoPres` must never appear in player-facing text.

# Structure

| Component | Pages | Purpose |
|---|---|---|
| Reusable island guide | `GI.H0` | Common destination reached after every Town Hall's local welcome |
| Island introduction | `GI.I0 → GI.I1 → GI.I2 → GI.I3` | Presents the island's place, geography, economy, and broad property market |
| Island topics | `GI.T0` | Opens infrastructure, history, settlements, landmarks, or jobs |
| Infrastructure | `GI.INF0 → GI.INF1 → GI.INF2` | Presents roads, island connections, airport, port, and marina |
| Island history | `GI.L0` with `GI.L1` to `GI.L4` | Offers public island history by subject |
| Settlements | `GI.S0` | Selects Gramados City, Blackrode, or Petrolton |
| Landmarks | `GI.LM0` with `GI.LM1` to `GI.LM5` | Selects major island-wide landmarks and destinations |
| Jobs and opportunities | `GIJ.0` | Opens the maintained Gramados Island jobs dialogue |

The local Town Hall welcome establishes where the player is standing, then opens `GI.H0`. No branch returns to a settlement-specific welcome. The reusable guide is therefore independent of every special entry point.

---

# Reusable Island Guide

## GI.H0 - Gramados Island Guide

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Gramados Island/115.json -->
**Dialogue ID:** `115`
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

From here, I can introduce Gramados Island itself, its settlements, or its local work and business opportunities.

These subjects are shared by the island's Town Hall guides, so you can continue exploring them regardless of which settlement brought you here. What would you like to discover?

**Player Input Options**

* Tell me about Gramados Island itself.
  → **GI.I0 - The Main Island** (`117`)
* Introduce me to its settlements.
  → **GI.S0 - Settlements of Gramados Island** (`122`)
* What jobs and opportunities are available?
  → **GIJ.0 - Jobs and Opportunities on Gramados Island** (`123`), maintained in `GeoPres - Jobs.md`
* That is all I needed, thank you.
  → **Closes the dialogue**

---

# Island Introduction

## GI.I0 - The Main Island

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Gramados Island/117.json -->
**Dialogue ID:** `117`
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

Gramados Island is the main island of the country and home to Gramados City, its national capital. It combines the archipelago's densest urban centre with forests, hills, industrial land, working infrastructure, and settlements with very different identities.

Its importance comes not from one resource or landscape, but from the concentration of people, trade, services, and connections found here.

**Player Input Options**

* What is the island's landscape like?
  → **GI.I1 - Landscapes of Gramados Island** (`118`)

---

## GI.I1 - Landscapes of Gramados Island

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Gramados Island/118.json -->
**Dialogue ID:** `118`
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

Much of Gramados Island is flat or gently rolling, although hills and stony highlands break up the terrain. Gramados City occupies much of the north, while former orchard land and surviving cottages extend westward.

Pinoros Forest covers the south, and the island's eastern side becomes hillier, more wooded, and increasingly shaped by extraction and industry.

**Player Input Options**

* How has that landscape shaped the economy?
  → **GI.I2 - An Economy in Layers** (`119`)

---

## GI.I2 - An Economy in Layers

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Gramados Island/119.json -->
**Dialogue ID:** `119`
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

Citrus growing and maritime trade shaped the island's early prosperity. Industrialisation later brought factories, worker housing, timber production, construction materials, freight, and automobile businesses.

Today, administration and services are just as important, especially around the capital. Working industries stand beside converted buildings and abandoned sites, making economic change visible throughout the island.

**Player Input Options**

* What is it like to purchase property here?
  → **GI.I3 - Property Across the Island** (`120`)

---

## GI.I3 - Property Across the Island

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Gramados Island/120.json -->
**Dialogue ID:** `120`
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

Gramados Island has a broad property market. Prices generally range from moderate to high because of its central position and developed infrastructure. Gramados City contains several high-value districts, especially near major services and desirable coastlines.

Outer areas vary considerably. Industrial surroundings, forest edges, and towns such as Blackrode can provide more affordable choices, while large workplaces require much greater investment.

**Player Input Options**

* What else can I discover about the island?
  → **GI.T0 - Exploring Gramados Island** (`121`)

---

# Island Topics

## GI.T0 - Exploring Gramados Island

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Gramados Island/121.json -->
**Dialogue ID:** `121`
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

That is the island in broad terms, but its roads, history, settlements, industries, and landmarks each tell a different part of the story.

What would you like to explore in greater detail?

**Player Input Options**

* What infrastructure connects the island?
  → **GI.INF0 - Travelling Across Gramados Island** (**Unassigned dialogue ID**)
* Tell me about the island's history.
  → **GI.L0 - History of Gramados Island** (**Unassigned dialogue ID**)
* Introduce me to its settlements.
  → **GI.S0 - Settlements of Gramados Island** (`122`)
* Which landmarks should I visit?
  → **GI.LM0 - Landmarks of Gramados Island** (**Unassigned dialogue ID**)
* What jobs and opportunities are available?
  → **GIJ.0 - Jobs and Opportunities on Gramados Island** (`123`)
* Return to the general island guide.
  → **GI.H0 - Gramados Island Guide** (`115`)

---

# Infrastructure

## GI.INF0 - Travelling Across Gramados Island

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

Gramados Island has an extensive road network linking Gramados City with Blackrode, Petrolton, Pinoros Forest, and the island's industrial and coastal areas.

The capital contains the broadest and busiest roads. Beyond it, routes become smaller and more rural, but the principal settlements and major workplaces remain accessible by road.

**Player Input Options**

* How is the island connected to its neighbours?
  → **GI.INF1 - Bridges to Neighbouring Islands**

---

## GI.INF1 - Bridges to Neighbouring Islands

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

Road bridges connect Gramados Island directly with Greenfield Island to the northeast and Monsalac Island to the west.

These crossings carry residents, visitors, commercial traffic, and freight between the islands. They also make Gramados Island an important overland link between neighbouring parts of the archipelago.

**Player Input Options**

* What about air and maritime travel?
  → **GI.INF2 - Airport and Maritime Access**

---

## GI.INF2 - Airport and Maritime Access

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

Gramados International Airport stands east of the capital and serves as one of the country's principal air gateways. On the northern coast, Gramados Port handles maritime traffic and continues the island's long relationship with trade.

The nearby marina provides another point of access to the water, while Blackrode's truck stop supports the island's road-freight network.

**Player Input Options**

* What else can you tell me about Gramados Island?
  → **GI.H0 - Gramados Island Guide** (`115`)
* Thank you. That explains the island's connections.
  → **Closes the dialogue**

---

# Island History

## GI.L0 - History of Gramados Island

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

Gramados Island's history is a story of orchards and ports giving way to factories, expanding settlements, major infrastructure, decline, and repeated reinvention.

Which part of that history would you like me to explain?

**Player Input Options**

* Tell me about the agricultural island.
  → **GI.L1 - Orchards, Timber, and Maritime Trade**
* How did industrialisation change the island?
  → **GI.L2 - The Industrial Transformation**
* What caused industries and communities to decline?
  → **GI.L3 - Collapse and Reinvention**
* How does that history shape the island today?
  → **GI.L4 - A Layered Island**
* Return to the general island guide.
  → **GI.H0 - Gramados Island Guide** (`115`)
* That is all I needed, thank you.
  → **Closes the dialogue**

---

## GI.L1 - Orchards, Timber, and Maritime Trade

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

Before heavy industry dominated the island, citrus orchards, timber, and coastal trade supported its communities. Fruit moved through Gramados City and its port, while smaller settlements depended on nearby farms and forests.

Surviving cottages, old routes, former orchard land, and preserved industrial conversions still reveal the agricultural economy beneath the modern island.

**Player Input Options**

* Tell me about another period of the island's history.
  → **GI.L0 - History of Gramados Island**
* Return to the general island guide.
  → **GI.H0 - Gramados Island Guide** (`115`)
* Thank you. That is all for now.
  → **Closes the dialogue**

---

## GI.L2 - The Industrial Transformation

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

Industrialisation drew factories, workshops, workers, and investment to Gramados Island. Gramados City expanded into a dense industrial capital, while Blackrode grew around the enormous Twingo Juice Factory.

Concrete, terracotta, timber, automobile work, freight, and military production reshaped both the economy and the landscape. Housing and roads often followed industry rather than any single plan.

**Player Input Options**

* Tell me about another period of the island's history.
  → **GI.L0 - History of Gramados Island**
* Return to the general island guide.
  → **GI.H0 - Gramados Island Guide** (`115`)
* Thank you. That is all for now.
  → **Closes the dialogue**

---

## GI.L3 - Collapse and Reinvention

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

Growth did not continue without interruption. The Citrus Fall marked the collapse of an older trading order in Gramados City. Later automation emptied much of Blackrode, while new infrastructure displaced homes and workshops elsewhere.

The island repeatedly answered decline through rebuilding, conversion, transport projects, and new industries. Those efforts preserved some communities, but also erased parts of their earlier character.

**Player Input Options**

* Tell me about another period of the island's history.
  → **GI.L0 - History of Gramados Island**
* Return to the general island guide.
  → **GI.H0 - Gramados Island Guide** (`115`)
* Thank you. That is all for now.
  → **Closes the dialogue**

---

## GI.L4 - A Layered Island

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

Modern Gramados Island carries all of those periods at once. Orchards survive beside suburbs, factories, abandoned structures, forest roads, civic institutions, and transport corridors.

The island remains the country's principal centre of population and commerce, yet its identity comes from constant adaptation rather than uninterrupted success. Its settlements preserve different consequences of the same economic changes.

**Player Input Options**

* Tell me about another period of the island's history.
  → **GI.L0 - History of Gramados Island**
* Return to the general island guide.
  → **GI.H0 - Gramados Island Guide** (`115`)
* Thank you. That is all for now.
  → **Closes the dialogue**

---

# Settlements

## GI.S0 - Settlements of Gramados Island

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Gramados Island/122.json -->
**Dialogue ID:** `122`
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

Gramados Island has three principal settlements. Gramados City is the national capital and the island's only city. Blackrode is an industrial town shaped by the Twingo Juice Factory and freight. Petrolton is a terraced south-western town known for automobile commerce and services.

Each has its own presentation. Which one would you like to discover?

**Player Input Options**

* Tell me about Gramados City.
  → **GC.0 - The Capital** (`724`), maintained in `GeoPres - Gramados City.md`
* Tell me about Blackrode.
  → **BT.0 - Blackrode Today** (`718`), maintained in `Blackrode.md`
* Tell me about Petrolton.
  → **PETROLTON-TOWN-PRESENTATION - Reserved target**
* What is the difference between a town, village, and city?
  → **s0 - Understanding Settlements** (`711`), maintained in `GeoPres - Settlement Types.md`
* Return to the general island guide.
  → **GI.H0 - Gramados Island Guide** (`115`)
* That is all I needed, thank you.
  → **Closes the dialogue**

---

# Landmarks

## GI.LM0 - Landmarks of Gramados Island

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

Gramados Island's best-known destinations range from vast industrial complexes to transport gateways, forests, and institutions. Some define the whole island, while others reveal how closely its landscape is tied to work and movement.

Which place would you like to hear about?

**Player Input Options**

* Tell me about the Twingo Plant.
  → **GI.LM1 - The Twingo Plant**
* Tell me about Gramados International Airport.
  → **GI.LM2 - Gramados International Airport**
* Tell me about Gramados Port and Marina.
  → **GI.LM3 - Gramados Port and Marina**
* Tell me about Pinoros Forest.
  → **GI.LM4 - Pinoros Forest**
* Tell me about the Gramados Royal Arsenal.
  → **GI.LM5 - Gramados Royal Arsenal**
* Return to the general island guide.
  → **GI.H0 - Gramados Island Guide** (`115`)

---

## GI.LM1 - The Twingo Plant

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

TJF Research Division Facility 07, better known as the Twingo Plant, towers over Blackrode. Its warehouses, chimneys, industrial tower, and immense production grounds make it one of the island's most imposing complexes.

The factory created Twingo Juice and transformed Blackrode by drawing in workers, housing, and freight before automation reduced its workforce.

**Player Input Options**

* Tell me about another landmark.
  → **GI.LM0 - Landmarks of Gramados Island**
* Return to the general island guide.
  → **GI.H0 - Gramados Island Guide** (`115`)
* Thank you. That is all for now.
  → **Closes the dialogue**

---

## GI.LM2 - Gramados International Airport

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

Gramados International Airport is the island's principal air gateway and one of the country's most important transport facilities. It stands immediately east of Gramados City and connects the capital with distant destinations.

Its construction also transformed the surrounding urban landscape, particularly what remained of the old Drabus district.

**Player Input Options**

* Tell me about another landmark.
  → **GI.LM0 - Landmarks of Gramados Island**
* Return to the general island guide.
  → **GI.H0 - Gramados Island Guide** (`115`)
* Thank you. That is all for now.
  → **Closes the dialogue**

---

## GI.LM3 - Gramados Port and Marina

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

Gramados Port developed alongside the capital's coastal trade. Citrus once passed through it in great quantities, and maritime commerce helped Gramados City grow from a settlement into the country's leading urban centre.

The port remains an important maritime connection, while the nearby marina reflects the northern coast's later shift toward services, leisure, and tourism.

**Player Input Options**

* Tell me about another landmark.
  → **GI.LM0 - Landmarks of Gramados Island**
* Return to the general island guide.
  → **GI.H0 - Gramados Island Guide** (`115`)
* Thank you. That is all for now.
  → **Closes the dialogue**

---

## GI.LM4 - Pinoros Forest

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

Pinoros Forest covers the hilly south of Gramados Island. Its dense pine woodland provides a marked contrast with the capital and industrial areas farther north.

The forest contains routes for visitors, a rest area, a hunting hut, and the Royal Sawmill's designated lumber worksite. It is both a natural destination and a working landscape.

**Player Input Options**

* Tell me about another landmark.
  → **GI.LM0 - Landmarks of Gramados Island**
* Return to the general island guide.
  → **GI.H0 - Gramados Island Guide** (`115`)
* Thank you. That is all for now.
  → **Closes the dialogue**

---

## GI.LM5 - Gramados Royal Arsenal

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

The Gramados Royal Arsenal is a surviving centre of the island's military and industrial heritage. Its workshops reflect the period when large institutions and specialised production became central to Gramados Island's development.

Part of the complex also houses the Royal Arsenal War Museum, where visitors can learn more about the country's military and marksmanship history.

**Player Input Options**

* Tell me about another landmark.
  → **GI.LM0 - Landmarks of Gramados Island**
* Return to the general island guide.
  → **GI.H0 - Gramados Island Guide** (`115`)
* Thank you. That is all for now.
  → **Closes the dialogue**

---

# Backend Integration Notes

These notes are not player-facing dialogue.

## Existing Page Reuse

| Dialogue ID | New page |
|---|---|
| `115` | `GI.H0 - Gramados Island Guide` |
| `117` | `GI.I0 - The Main Island` |
| `118` | `GI.I1 - Landscapes of Gramados Island` |
| `119` | `GI.I2 - An Economy in Layers` |
| `120` | `GI.I3 - Property Across the Island` |
| `121` | `GI.T0 - Exploring Gramados Island` |
| `122` | `GI.S0 - Settlements of Gramados Island` |

All infrastructure, history, and landmark pages are new and require dialogue IDs. Create them in the `GeoPres - Gramados Island` source group, then replace the unassigned targets in this document.

## Shared Entry Contract

Every Gramados Island Town Hall uses the following pattern:

`Settlement-specific welcome → GI.H0 - Gramados Island Guide`

| Entry origin | Local welcome | Shared target |
|---|---|---|
| Gramados City Town Hall | `GCE.0 - Welcome to Gramados City Town Hall` (`730`) | `GI.H0` (`115`) |
| Blackrode Town Hall | `BE.0 - Welcome to Blackrode` (`716`) | `GI.H0` (`115`) |
| Future Petrolton Town Hall | `PETROLTON-ENTRY - Reserved target` | `GI.H0` (`115`) |
| Future Gramados Island Town Halls | Their own local welcome or welcome stick | `GI.H0` (`115`) |

The former local subject selectors `GCE.1` (`731`) and `BE.1` (`717`) are replaced by `GI.H0` and should be renamed with the intentional `ZEPRECATED` prefix.

## Return Contract

* Infrastructure, history, landmark, and job branches provide a route to `GI.H0`.
* A completed named-settlement presentation provides a route to `GI.S0` so the player can choose another settlement.
* Settlement presentations may additionally provide a route to `GI.H0` and a natural closing option when their choice limit permits.
* A branch must never return to `GCE.0`, `BE.0`, or another settlement-specific welcome.
* The shared Settlement Types dialogue remains island-neutral and closes normally because it cannot know which island-specific settlement selector opened it.
* The local presentation never links back into the Mr Conrad tutorial.

## Settlement Targets

| Settlement | Presentation target | Status |
|---|---|---|
| Gramados City | `GC.0 - The Capital` (`724`) | Existing city presentation |
| Blackrode | `BT.0 - Blackrode Today` (`718`) | Existing town presentation |
| Petrolton | `PETROLTON-TOWN-PRESENTATION` | Reserved until Petrolton's lore and dialogue are written |

Petrolton is the confirmed settlement name. Do not use **Petrolhead** or **Petrolhead Town**.

## Content Boundaries

* The Island introduction stays broad; detailed subjects begin only after `GI.T0`.
* Property values are qualitative and never hardcoded.
* The history branch contains public island-level history. District details remain in city and district presentations.
* The landmark branch excludes Citrus Alley and other district-scale destinations that belong to Gramados City's district dialogues.
* Exact infrastructure dimensions, proposed-but-unbuilt connections, secret research, and quest-sensitive history are omitted.
* Each linear introduction or infrastructure page contains one immersive continuation.
* Every selection page has no more than six choices.
* Player-facing text never uses the backend terms `GeoPres`, `entry point`, `stick`, `node`, or `branch`.
