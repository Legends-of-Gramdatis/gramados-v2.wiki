# Greenfield Island GeoPres - Island-Wide Presentation

> Maintained island-wide presentation for Greenfield Island. Custom Town Hall welcomes are separate entry points, but each one leads to the same reusable subject selection. The backend term `GeoPres` must never appear in player-facing text.

# Structure

| Component | Pages | Purpose |
|---|---|---|
| Reusable island guide | `GF.H0` | Common destination reached after every Greenfield Town Hall's local welcome |
| Island introduction | `GF.I0 → GF.I1 → GF.I2 → GF.I3` | Presents the island's identity, geography, economy, and broad property market |
| Island topics | `GF.T0` | Opens infrastructure, history, settlements, landmarks, or jobs |
| Infrastructure | `GF.INF0 → GF.INF1 → GF.INF2` | Presents roads, the bridge to Gramados Island, the airport, and Springfield Port |
| History and character | `GF.L0` with `GF.L1` to `GF.L4` | Presents Greenfield's established public history without inventing an unsupported chronology |
| Settlements | `GF.S0` | Selects Springfield or Blockingham |
| Landmarks | `GF.LM0` with `GF.LM1` to `GF.LM4` | Selects major island-wide landmarks and destinations |
| Jobs and opportunities | `GFJ.0` | Opens the maintained Greenfield Island jobs dialogue |

The local Town Hall welcome establishes where the player is standing, then opens `GF.H0`. No branch returns to a settlement-specific welcome. The reusable guide is therefore independent of every special entry point.

---

# Reusable Island Guide

## GF.H0 - Greenfield Island Guide

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Greenfield island/99.json -->
**Dialogue ID:** `99`
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

From here, I can introduce Greenfield Island itself, its settlements, or its local work and business opportunities.

These subjects are shared by the island's Town Hall guides, so you can continue exploring them regardless of which settlement brought you here. What would you like to discover?

**Player Input Options**

* Tell me about Greenfield Island itself.
  → **GF.I0 - The Rural Island** (`100`)
* Introduce me to its settlements.
  → **GF.S0 - Settlements of Greenfield Island** (`104`)
* What jobs and opportunities are available?
  → **GFJ.0 - Jobs and Opportunities on Greenfield Island** (`111`), maintained in `GeoPres - Greenfield Jobs.md`
* That is all I needed, thank you.
  → **Closes the dialogue**

---

# Island Introduction

## GF.I0 - The Rural Island

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Greenfield island/100.json -->
**Dialogue ID:** `100`
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

Greenfield Island is a rural part of the Gramados archipelago, best known for agriculture and forestry. Its farms, woodland, and two principal settlements offer a quieter alternative to the dense industry and urban life found elsewhere.

The island is productive rather than isolated: its fields, workshops, roads, port, and airport all connect that countryside to the wider country.

**Player Input Options**

* What is the island's landscape like?
  → **GF.I1 - Fields, Forests, and Winding Roads** (`102`)

---

## GF.I1 - Fields, Forests, and Winding Roads

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Greenfield island/102.json -->
**Dialogue ID:** `102`
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

Greenfield is shaped by open farmland, scattered farmsteads, stretches of woodland, and settlements separated by countryside. Fields and agricultural properties form a patchwork across much of the island.

Its local roads are often narrow and winding, reflecting the rural landscape. Smaller vehicles are generally easier to handle here than large trucks or heavy road equipment.

**Player Input Options**

* How does Greenfield make its living?
  → **GF.I2 - A Working Countryside** (**Unassigned dialogue ID**)

---

## GF.I2 - A Working Countryside

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

Agriculture and timber form the foundation of Greenfield's economy. Farms supply crops, fruit, and other produce, while Timber Creek supports the island's lumber trade.

Small-scale brewing and processing add value to what the land provides. Springfield and Blockingham support that rural economy through shops, transport, public services, vehicle repair, and other local businesses.

**Player Input Options**

* What is it like to purchase property here?
  → **GF.I3 - Property on Greenfield Island** (**Unassigned dialogue ID**)

---

## GF.I3 - Property on Greenfield Island

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

Greenfield offers homes, farms, fields, garages, and rural properties across a wide area. Ordinary housing is generally more accessible than property in the central parts of Gramados City, although large farms and well-equipped workplaces can still require a substantial investment.

Facilities and usable land vary from one property to another, so compare what each region includes before buying.

**Player Input Options**

* What else can I discover about the island?
  → **GF.T0 - Exploring Greenfield Island** (**Unassigned dialogue ID**)

---

# Island Topics

## GF.T0 - Exploring Greenfield Island

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

That is Greenfield Island in broad terms, but its transport links, rural history, settlements, working places, and landmarks each reveal something different about life here.

What would you like to explore in greater detail?

**Player Input Options**

* What infrastructure connects the island?
  → **GF.INF0 - Travelling Across Greenfield Island** (**Unassigned dialogue ID**)
* Tell me about the island's history and character.
  → **GF.L0 - History and Character of Greenfield Island** (**Unassigned dialogue ID**)
* Introduce me to its settlements.
  → **GF.S0 - Settlements of Greenfield Island** (`104`)
* Which landmarks should I visit?
  → **GF.LM0 - Landmarks of Greenfield Island** (`103`)
* What jobs and opportunities are available?
  → **GFJ.0 - Jobs and Opportunities on Greenfield Island** (`111`)
* Return to the general island guide.
  → **GF.H0 - Greenfield Island Guide** (`99`)

---

# Infrastructure

## GF.INF0 - Travelling Across Greenfield Island

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

Greenfield's road network links Springfield, Blockingham, the surrounding farms, Timber Creek, and other rural properties. These routes make the island practical to explore by car, but many are narrower and more sharply curved than roads in major urban areas.

Plan large deliveries carefully, particularly when taking trucks through the countryside or into compact service areas.

**Player Input Options**

* Is Greenfield connected to another island by road?
  → **GF.INF1 - The Bridge to Gramados Island** (**Unassigned dialogue ID**)

---

## GF.INF1 - The Bridge to Gramados Island

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

A road bridge connects Greenfield Island directly with Gramados Island. It gives residents, visitors, and commercial traffic an overland route to the country's main island and its capital.

For Greenfield's farms and businesses, that crossing is especially important: produce, timber, supplies, and vehicles can move between the rural island and the archipelago's largest urban market.

**Player Input Options**

* What about travel by air and sea?
  → **GF.INF2 - Airport and Maritime Access** (**Unassigned dialogue ID**)

---

## GF.INF2 - Airport and Maritime Access

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

Greenfield Airport provides the island with a modest air connection. Its smaller scale suits light aircraft better than the largest planes serving Gramados International Airport.

Springfield Port provides maritime access for travellers, trade, and local boating. Together with the bridge, these facilities give Greenfield road, sea, and air links to the rest of the archipelago.

**Player Input Options**

* What else can you tell me about Greenfield Island?
  → **GF.H0 - Greenfield Island Guide** (`99`)
* Thank you. That explains the island's connections.
  → **Closes the dialogue**

---

# Island History and Character

## GF.L0 - History and Character of Greenfield Island

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

The history currently preserved about Greenfield is found primarily in the land itself: generations of farming, managed woodland, local processing, and settlements built to serve a working countryside.

Which part of that story would you like me to explain?

**Player Input Options**

* How did farming shape the island?
  → **GF.L1 - Fields and Farmsteads** (**Unassigned dialogue ID**)
* What role has timber played?
  → **GF.L2 - Timber and Timber Creek** (**Unassigned dialogue ID**)
* Tell me about estates and brewing.
  → **GF.L3 - Estates and Small-Scale Brewing** (**Unassigned dialogue ID**)
* How does that history shape Greenfield today?
  → **GF.L4 - A Rural Identity** (**Unassigned dialogue ID**)
* Return to the general island guide.
  → **GF.H0 - Greenfield Island Guide** (`99`)
* That is all I needed, thank you.
  → **Closes the dialogue**

---

## GF.L1 - Fields and Farmsteads

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

Farms have long defined Greenfield's inhabited landscape. Homes, gardens, fields, orchards, and working buildings developed as connected parts of the same rural economy rather than as extensions of a large city.

That pattern remains visible today. Many properties still combine a residence with productive land, and nearby fields allow established farms to expand beyond their original boundaries.

**Player Input Options**

* Tell me about another part of Greenfield's history.
  → **GF.L0 - History and Character of Greenfield Island**
* Return to the general island guide.
  → **GF.H0 - Greenfield Island Guide** (`99`)
* Thank you. That is all for now.
  → **Closes the dialogue**

---

## GF.L2 - Timber and Timber Creek

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

Forestry developed alongside agriculture as one of Greenfield's defining trades. Timber Creek became the island's organised centre for lumber work, bringing together its worksite, office, equipment, lumberyard, and warehouse.

The trade depends on maintaining the woodland as well as harvesting it. Different tree species also give the island's lumber market a varied and distinctly local character.

**Player Input Options**

* Tell me about another part of Greenfield's history.
  → **GF.L0 - History and Character of Greenfield Island**
* Return to the general island guide.
  → **GF.H0 - Greenfield Island Guide** (`99`)
* Thank you. That is all for now.
  → **Closes the dialogue**

---

## GF.L3 - Estates and Small-Scale Brewing

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

Greenfield's harvests have also supported small-scale processing and brewing. Some farms and estates include specialised facilities such as greenhouses, tanks, or cellars, allowing their owners to turn local produce into more valuable goods.

Greenfield Castle, a Victorian manor associated with a former fine-wine brewery owner, is the island's clearest surviving symbol of that prosperous estate tradition.

**Player Input Options**

* Tell me about another part of Greenfield's history.
  → **GF.L0 - History and Character of Greenfield Island**
* Return to the general island guide.
  → **GF.H0 - Greenfield Island Guide** (`99`)
* Thank you. That is all for now.
  → **Closes the dialogue**

---

## GF.L4 - A Rural Identity

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

Modern Greenfield still reflects the relationship between land, work, and settlement. Farms and woodland remain central, while Springfield and Blockingham provide the services, transport, and repair work that keep the countryside connected.

New equipment and businesses have changed how people work, but the island has retained a quieter, more practical identity than the industrial and metropolitan centres elsewhere in Gramados.

**Player Input Options**

* Tell me about another part of Greenfield's history.
  → **GF.L0 - History and Character of Greenfield Island**
* Return to the general island guide.
  → **GF.H0 - Greenfield Island Guide** (`99`)
* Thank you. That is all for now.
  → **Closes the dialogue**

---

# Settlements

## GF.S0 - Settlements of Greenfield Island

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Greenfield island/104.json -->
**Dialogue ID:** `104`
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

Greenfield Island has two principal settlements. Springfield is the island's main service town, with its port, shops, civic services, and several important workplaces. Blockingham is a smaller inland town serving the surrounding countryside.

Each has its own presentation. Which one would you like to discover?

**Player Input Options**

* Tell me about Springfield.
  → **SF.0 - Springfield** (`105`), maintained in `GeoPres - Springfield.md`
* Tell me about Blockingham.
  → **BH.0 - Blockingham** (**Unassigned dialogue ID**), maintained in `GeoPres - Blockingham.md`
* What is the difference between a town, village, and city?
  → **s0 - Understanding Settlements** (`711`), maintained in `GeoPres - Settlement Types.md`
* Return to the general island guide.
  → **GF.H0 - Greenfield Island Guide** (`99`)
* That is all I needed, thank you.
  → **Closes the dialogue**

---

# Landmarks

## GF.LM0 - Landmarks of Greenfield Island

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Greenfield island/103.json -->
**Dialogue ID:** `103`
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

Greenfield's best-known destinations reflect the island's rural economy and its links with the rest of the archipelago. They include a historic estate, the centre of its lumber trade, and the transport facilities that connect its countryside to other islands.

Which place would you like to hear about?

**Player Input Options**

* Tell me about Greenfield Castle.
  → **GF.LM1 - Greenfield Castle** (**Unassigned dialogue ID**)
* Tell me about Timber Creek Sawmill.
  → **GF.LM2 - Timber Creek Sawmill** (**Unassigned dialogue ID**)
* Tell me about Greenfield Airport.
  → **GF.LM3 - Greenfield Airport** (**Unassigned dialogue ID**)
* Tell me about Springfield Port.
  → **GF.LM4 - Springfield Port** (**Unassigned dialogue ID**)
* Return to the general island guide.
  → **GF.H0 - Greenfield Island Guide** (`99`)
* That is all I needed, thank you.
  → **Closes the dialogue**

---

## GF.LM1 - Greenfield Castle

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

Greenfield Castle is not a fortress in the usual sense, but a grand Victorian manor set within the island's rural landscape. Its history is associated with a former owner of a fine-wine brewery.

The estate represents the wealth that agriculture and specialised production could create on Greenfield, and it remains one of the island's most distinctive properties.

**Player Input Options**

* Tell me about another landmark.
  → **GF.LM0 - Landmarks of Greenfield Island** (`103`)
* Return to the general island guide.
  → **GF.H0 - Greenfield Island Guide** (`99`)
* Thank you. That is all for now.
  → **Closes the dialogue**

---

## GF.LM2 - Timber Creek Sawmill

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

Timber Creek Sawmill stands near the eastern entrance of Springfield and serves as Greenfield's centre for organised lumber work. Its office supplies tools and saplings, while the worksite and lumberyard support harvesting and replanting.

Across the road, the warehouse receives logs packed into crates, linking the island's forests directly to the Greenfield lumber market.

**Player Input Options**

* Tell me about another landmark.
  → **GF.LM0 - Landmarks of Greenfield Island** (`103`)
* Return to the general island guide.
  → **GF.H0 - Greenfield Island Guide** (`99`)
* Thank you. That is all for now.
  → **Closes the dialogue**

---

## GF.LM3 - Greenfield Airport

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

Greenfield Airport is the island's local airfield. It is smaller than the international airport on Gramados Island and is better suited to compact aircraft.

Its presence gives farms, residents, and visitors another way to reach the island without depending entirely on the bridge or the port, while preserving the modest scale expected of Greenfield's infrastructure.

**Player Input Options**

* Tell me about another landmark.
  → **GF.LM0 - Landmarks of Greenfield Island** (`103`)
* Return to the general island guide.
  → **GF.H0 - Greenfield Island Guide** (`99`)
* Thank you. That is all for now.
  → **Closes the dialogue**

---

## GF.LM4 - Springfield Port

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

Springfield Port is Greenfield Island's principal maritime access point. It connects the town and the surrounding countryside with travel and trade by sea.

The port sits close to Springfield's beach, parking, and boat services, making the waterfront useful to residents as well as visitors. It complements the island's road bridge and airport rather than replacing them.

**Player Input Options**

* Tell me about another landmark.
  → **GF.LM0 - Landmarks of Greenfield Island** (`103`)
* Return to the general island guide.
  → **GF.H0 - Greenfield Island Guide** (`99`)
* Thank you. That is all for now.
  → **Closes the dialogue**

---

# Backend Integration Notes

These notes are not player-facing dialogue.

## Existing Page Reuse

| Dialogue ID | New page |
|---|---|
| `99` | `GF.H0 - Greenfield Island Guide` |
| `100` | `GF.I0 - The Rural Island` |
| `102` | `GF.I1 - Fields, Forests, and Winding Roads` |
| `103` | `GF.LM0 - Landmarks of Greenfield Island` |
| `104` | `GF.S0 - Settlements of Greenfield Island` |

`GF.I2`, `GF.I3`, `GF.T0`, and all infrastructure, history, and individual landmark pages are new and require dialogue IDs. Create them in the `GeoPres - Greenfield island` source group, then replace the unassigned targets in this document.

Dialogues `111`, `112`, and `113` remain in the same source group but are repurposed by `GeoPres - Greenfield Jobs.md`.

## Shared Entry Contract

Every Greenfield Island Town Hall uses the following pattern:

`Settlement-specific welcome → GF.H0 - Greenfield Island Guide`

| Entry origin | Local welcome | Shared target |
|---|---|---|
| Springfield Town Hall | `SFE.0 - Welcome to Springfield Town Hall` (`98`) | `GF.H0` (`99`) |
| Blockingham Town Hall | `BHE.0 - Welcome to Blockingham Town Hall` (**Unassigned dialogue ID**) | `GF.H0` (`99`) |
| Future Greenfield Town Halls | Their own local welcome or welcome stick | `GF.H0` (`99`) |

## Return Contract

* Infrastructure, history, landmark, settlement, and job branches provide a route to `GF.H0`.
* Individual settlement presentations provide a route to `GF.S0` so the player can choose another settlement.
* No maintained page returns to a Town Hall's special welcome.
* The Greenfield Hiring Agency Hook is terminal because it starts the travel quest and closes.

## Settlement Targets

| Selection | Target |
|---|---|
| Springfield | `SF.0 - Springfield` (`105`) in `GeoPres - Springfield.md` |
| Blockingham | `BH.0 - Blockingham` (**Unassigned dialogue ID**) in `GeoPres - Blockingham.md` |
| Settlement types | `s0 - Understanding Settlements` (`711`) in `GeoPres - Settlement Types.md` |

## Content Boundaries

* Exact farm ratios, prices, wages, property averages, and market values are intentionally omitted.
* Greenfield's established lore is currently limited. The history pages preserve confirmed themes and places without inventing dates, rulers, wars, or named historical figures.
* Detailed settlement services belong to the Springfield and Blockingham presentations.
* Detailed job mechanics belong to `GeoPres - Greenfield Jobs.md`.
* The Greenfield Castle page retains the existing association with a former fine-wine brewery owner, but makes no unsupported claims about dates or ownership succession.
* Player-facing text does not use backend structural terminology.
