# Gramados Island GeoPres - Gramados City

> Maintained city-wide presentation for Gramados City. This document contains the main city presentation and the district-selection page only. Each district presentation is maintained as a separate linear dialogue.

# Structure

| Component | Pages | Purpose |
|---|---|---|
| Gramados City presentation | `GC.0 → GC.1 → GC.2 → GC.3 → GC.4` | Gives a concise city-wide introduction without replacing the district presentations |
| District selection | `GC.D0` | Lets the player choose one of the city's five established district presentations or close the dialogue |

The city presentation may be entered from the Gramados City Town Hall introduction or from the Gramados Island settlements selection. It is always read linearly and leads to the district selection only after the city-wide presentation is complete.

---

# Gramados City Presentation

## GC.0 - The Capital

**Dialogue ID:** *Unassigned*  
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

Gramados City is the largest city on Gramados Island and the capital of the country of Gramados. For many newcomers, its Town Hall is their first point of arrival, but the city stretches far beyond this civic centre.

It is a layered metropolis shaped by trade, industry, migration, and generations of rebuilding.

**Player Input Options**

* How did the city begin?
  → **GC.1 - A City Rooted in Citrus**

---

## GC.1 - A City Rooted in Citrus

**Dialogue ID:** *Unassigned*

**NPC Text**

Gramados City began as a trading settlement closely tied to the island's citrus groves. Fruit passed through its warehouses and markets before leaving through the nearby port, drawing merchants, workers, and new residents.

That early trade shaped the city's northern coast and identity, even after citrus ceased to dominate its economy.

**Player Input Options**

* What replaced the citrus economy?
  → **GC.2 - Industry and Expansion**

---

## GC.2 - Industry and Expansion

**Dialogue ID:** *Unassigned*

**NPC Text**

Industry transformed both the scale and rhythm of Gramados City. Factories, workshops, worker housing, commercial buildings, and public institutions spread across what had once been a much smaller settlement.

The city did not grow according to one plan. Each generation built for different needs, creating neighbourhoods with sharply different forms and ways of life.

**Player Input Options**

* Did that growth continue smoothly?
  → **GC.3 - Loss and Reinvention**

---

## GC.3 - Loss and Reinvention

**Dialogue ID:** *Unassigned*

**NPC Text**

No. The decline of citrus trade and the tragedy remembered as the Citrus Fall ended one chapter of the city's history. Later industrial changes and major transport projects reshaped other neighbourhoods, sometimes through demolition or abandonment.

Some places recovered through reinvention, while others still carry the scars of lost industries, displaced communities, and unfinished renewal.

**Player Input Options**

* What kind of city emerged from all of that?
  → **GC.4 - A City of Contrasts**

---

## GC.4 - A City of Contrasts

**Dialogue ID:** *Unassigned*

**NPC Text**

Modern Gramados City is a major centre of administration, commerce, services, industry, and transport. Civic towers, factories, workshops, dense housing, coastal destinations, and hillside estates all belong to the same city.

Its brick, wood, iron, and glass architecture is often called Gramadosian, but no single style defines it. The contrast between its districts is the clearest expression of its character.

**Player Input Options**

* Could you introduce me to those districts?
  → **GC.D0 - Districts of Gramados City**

---

# District Selection

## GC.D0 - Districts of Gramados City

**Dialogue ID:** *Unassigned*

**NPC Text**

Each district preserves a different part of Gramados City's development. You can begin with its civic heart, follow the legacy of citrus trade, visit neighbourhoods shaped by industry and mass housing, or discover the estates above the city.

Which district would you like to hear about?

**Player Input Options**

* Tell me about Town Hall and City Center.
  → **GC-DISTRICT-CENTER - Reserved district presentation**
* Tell me about Citrus Alley.
  → **GC-DISTRICT-CITRUS - Reserved district presentation**
* Tell me about Drabus Strip.
  → **GC-DISTRICT-DRABUS - Reserved district presentation**
* Tell me about Minchaly Block.
  → **GC-DISTRICT-MINCHALY - Reserved district presentation**
* Tell me about Billionaire's Mount.
  → **GC-DISTRICT-BILLIONAIRES - Reserved district presentation**
* That is enough for now, thank you.
  → **Closes the dialogue**

---

# Backend Integration Notes

These notes are not player-facing dialogue.

## Entry Wiring

| Origin | Target |
|---|---|
| Gramados City Town Hall introduction — **The Town** | `GC.0 - The Capital` |
| Gramados Island settlements selection — **Gramados City** | `GC.0 - The Capital` |
| `GC.4 - A City of Contrasts` | `GC.D0 - Districts of Gramados City` |

## District Wiring

| District option | Reserved target |
|---|---|
| Town Hall and City Center | `GC-DISTRICT-CENTER` |
| Citrus Alley | `GC-DISTRICT-CITRUS` |
| Drabus Strip | `GC-DISTRICT-DRABUS` |
| Minchaly Block | `GC-DISTRICT-MINCHALY` |
| Billionaire's Mount | `GC-DISTRICT-BILLIONAIRES` |

The five targets remain reserved until their dedicated district presentations are rewritten. Each district presentation must end with a natural closing choice rather than returning to `GC.D0`, because a district may later have its own local entry.

## Content Boundaries

* The city-wide presentation establishes Gramados City's identity, broad development, present role, and architectural character.
* Detailed district histories, landmarks, streets, services, businesses, local warnings, and named redevelopment projects belong to the relevant district presentations.
* Jobs and their mechanics remain in the Gramados Island Jobs presentation.
* The Citrus Fall is acknowledged as a city-defining event, but its date, victims, locations, and reconstruction belong to the Citrus Alley presentation.
* Airport-related redevelopment is referenced only as a major transport project; its local consequences belong to Drabus Strip.
* `Industrial West` appears as a work location in gameplay documentation but is not added to the district selection because it is not part of the five established district presentations.
* The city presentation contains no exact dates, prices, or claims that would require routine updates.
* `GC.0` through `GC.4` form one uninterrupted linear presentation. There are no shortcuts within it.
* `GC.D0` has six choices: five district presentations and one closing phrase.
