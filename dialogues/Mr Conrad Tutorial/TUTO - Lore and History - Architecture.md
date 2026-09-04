# TUTO - Lore and History - Dialogue Architecture

This document defines the complete structure and navigation of Mr. Comrade's **Lore and History** tutorial branch. It intentionally contains no NPC dialogue text.

## Structural Rules

- Every dialogue page has no more than six player choices.
- The main Lore and History page uses all six choices and therefore has no **Back to Tutorial Overview** option.
- Players can close the dialogue normally and reopen Mr. Comrade when needed.
- Every secondary hub includes a route back to **Lore and History**.
- Every leaf page includes a route back to its local hub.
- A leaf may also include one related cross-link, a route back to **Lore and History**, and **Thank you!** where space permits.
- Mr. Comrade provides orientation rather than reproducing every wiki article or revealing every quest discovery.
- The Gramados Era calendar is used by default. No page states a hardcoded current year.
- Old-calendar dates appear only when explaining an old plaque, book, record, or other pre-GE source.
- Spoiler-sensitive subjects are excluded from the public tree and unlocked through discoveries.

---

## p0 - Lore and History

| Choice | Target |
| --- | --- |
| What is Gramados today? | p1 |
| Tell me about the islands and their people. | p2.0 |
| What are the major events in Gramados history? | p3 |
| How does the Gramados calendar work? | p4 |
| What beliefs, legends, and traditions exist? | p5 |
| How can I discover lore myself? | p6 |

There is deliberately no route from this page back to the Tutorial Overview.

---

# Branch 1 - Gramados Today

## p1 - Gramados Today

| Choice | Target |
| --- | --- |
| What exactly is Gramados? | p1.1 |
| Tell me about Gramados City. | p1.2 |
| How are the islands connected? | p1.3 |
| How does modern Gramados society work? | p1.4 |
| How does Gramados preserve its past? | p1.5 |
| Back to Lore and History | p0 |

## p1.1 - Country, Archipelago, and Era

Purpose:

- Distinguish the country, archipelago, island, and capital that share the Gramados name.
- Establish the modern Gramados era.
- Explain that each island retains a distinct identity.
- Provide the basic setting without recounting the full historical timeline.

Navigation:

- Related topic: How are the islands connected? → p1.3
- Back to Gramados Today → p1
- Back to Lore and History → p0

## p1.2 - Gramados City

| Choice | Target |
| --- | --- |
| Town Hall and City Center | p1.2.1 |
| Citrus Alley | p1.2.2 |
| Drabus Strip | p1.2.3 |
| Minchaly Block | p1.2.4 |
| Billionaire's Mount | p1.2.5 |
| Back to Gramados Today | p1 |

### p1.2.1 - Town Hall and City Center

- Capital and administrative centre
- Newcomer arrival point
- Commercial and civic identity
- Cross-link to Getting Started where appropriate

### p1.2.2 - Citrus Alley

- Citrus-growing origins
- Surviving historic fabric
- Present commercial and repair identity
- Link to the citrus collapse under p3.3.1

### p1.2.3 - Drabus Strip

- Working-class and industrial origins
- Airport construction and physical division
- Decline, workshops, and surviving community
- Quest-sensitive local stories remain undisclosed

### p1.2.4 - Minchaly Block

- Civic and institutional identity
- Relationship with the expanding city centre
- Relevant services and landmarks

### p1.2.5 - Billionaire's Mount

- Wealth and elite development
- Contrast with older or declining districts
- Role in modern urban inequality and gentrification

## p1.3 - The Connected Archipelago

Purpose:

- Inter-island travel and trade
- Cultural and political differences
- Regional specialisation
- Shared institutions and modern identity
- Route into the island directory

Navigation:

- Explore the islands → p2.0
- Back to Gramados Today → p1
- Back to Lore and History → p0

## p1.4 - Modern Gramados Society

| Choice | Target |
| --- | --- |
| Economy and banking | Existing Economy and Banking branch |
| Jobs and industries | Existing Jobs and Professions branch |
| Property and businesses | Existing Real Estate branch |
| Automobiles and transport | Existing Automobile branch |
| Back to Gramados Today | p1 |
| Back to Lore and History | p0 |

This page contains cross-links only. Detailed mechanical explanations remain in their dedicated tutorials.

## p1.5 - Preserving the Past

Purpose:

- Historic buildings and restored sites
- Monuments and plaques
- Local archives, books, and records
- Oral history preserved by NPCs
- Route into the discovery branch

Navigation:

- How can I discover lore myself? → p6
- Back to Gramados Today → p1
- Back to Lore and History → p0

---

# Branch 2 - Islands and Their People

## p2.0 - Island Directory, Page 1

| Choice | Target |
| --- | --- |
| Gramados Island | p2.2 |
| Greenfield Island | p2.3 |
| Solterra Island | p2.4 |
| Allenis Island | p2.5 |
| More islands | p2.1 |
| Back to Lore and History | p0 |

## p2.1 - Island Directory, Page 2

| Choice | Target |
| --- | --- |
| Foréval Island | p2.6 |
| Monsalac Island | p2.7 |
| Farmiston and Rivetshore | p2.8 |
| Verdanite Island | p2.9 |
| Previous islands | p2.0 |
| Back to Lore and History | p0 |

## p2.2 - Gramados Island

| Choice | Target |
| --- | --- |
| Identity and geography | p2.2.1 |
| Gramados City | p1.2 |
| Historical development | p2.2.2 |
| Culture and modern identity | p2.2.3 |
| Industries and landmarks | p2.2.4 |
| Back to Island Directory | p2.0 |

### p2.2.1 - Gramados Island: Identity and Geography

- Central role in the country
- Regional layout
- Capital and surrounding developed areas

### p2.2.2 - Gramados Island: Historical Development

- Citrus beginnings
- Industrial arrival
- Urban expansion
- Link to p3.3 and p3.5

### p2.2.3 - Gramados Island: Culture and Modern Identity

- Cosmopolitan capital region
- Contrast between old neighbourhoods and new development
- Newcomer-facing role

### p2.2.4 - Gramados Island: Industries and Landmarks

- Major civic and industrial areas
- Airport and transport infrastructure
- Important urban landmarks
- Cross-links to practical tutorial branches where relevant

## p2.3 - Greenfield Island

Greenfield currently has a smaller established lore corpus, so its branch remains intentionally compact.

| Choice | Target |
| --- | --- |
| Identity and geography | p2.3.1 |
| Settlements and newcomer life | p2.3.2 |
| Forestry and agriculture | p2.3.3 |
| Places to explore | p2.3.4 |
| Back to Island Directory | p2.0 |

No detailed historical submenu should be added until stable Greenfield history exists.

## p2.4 - Solterra Island

| Choice | Target |
| --- | --- |
| Identity and geography | p2.4.1 |
| Historical development | p2.4.2 |
| The Holy Seagull and Six Winds | p5.1 |
| Caldero | p2.4.3 |
| Sacred places and pilgrimages | p2.4.4 |
| Back to Island Directory | p2.0 |

### p2.4.1 - Solterra: Identity and Geography

- Rural and spiritual character
- Terrain, settlements, and traditional economy

### p2.4.2 - Solterra: Historical Development

- Early settlement
- Development of the Six Winds tradition
- Twentieth-era industrial and social change expressed in GE dating

### p2.4.3 - Caldero

- Town identity
- Palacio de la Guardia
- Parroquia del Salvador
- Paseo Caldero
- Chapel-Garage

### p2.4.4 - Solterra: Sacred Places and Pilgrimages

- Bell of the Sixth Wind
- El Sendero Blanco
- Ermita del Silencio
- Montículo de Nareja
- Minor chapels and ritual sites

## p2.5 - Allenis Island

| Choice | Target |
| --- | --- |
| Identity and regions | p2.5.1 |
| Mining and the Soil Wars | p2.5.2 |
| Settlements, domains, and products | p2.5.3 |
| Plume and guardian traditions | p5.3 |
| Landmarks and restored landscapes | p2.5.4 |
| Back to Island Directory | p2.0 |

### p2.5.1 - Allenis: Identity and Regions

- Amber Vale
- Keeper's Reach
- Allen Point
- Rural luxury and restored landscapes

### p2.5.2 - Allenis: Mining and the Soil Wars

- Coal-mining boom
- Damage to agricultural land
- Soil Wars
- Closure of the mine
- Environmental restoration

### p2.5.3 - Allenis: Settlements, Domains, and Products

- Allen Point
- Wine domains
- Terraced vineyards
- Meat and vintage-wine trade
- Prime Meat and Vintage Wine Market

### p2.5.4 - Allenis: Landmarks and Restored Landscapes

- Old coal mine
- Tour de Cimefoudre
- Roche des Chants
- Sanctuaire des Plumes
- Paths, forests, and guardian monuments

## p2.6 - Foréval Island

| Choice | Target |
| --- | --- |
| Identity and territories | p2.6.1 |
| The five noble houses | p2.6.2 |
| Conflicts and the Peace of the Three Bells | p2.6.3 |
| Settlements and landmarks | p2.6.4 |
| Industries and Trin Motors | p2.6.5 |
| Back to Island Directory | p2.1 |

### p2.6.1 - Foréval: Identity and Territories

- French-inspired regional identity
- Valdorne, Corsinet, Carral, Trilnor, and Krelmor territories
- Rural, artisan, mineral, and industrial character

### p2.6.2 - Foréval: Five Noble Houses

| Choice | Target |
| --- | --- |
| House Valdorne | p2.6.2.1 |
| House Corsinet | p2.6.2.2 |
| House Carral | p2.6.2.3 |
| House Trilnor | p2.6.2.4 |
| House Krelmor | p2.6.2.5 |
| Back to Foréval | p2.6 |

Each house page covers its territory, associated settlement, identity, historic role, and principal locations.

### p2.6.3 - Foréval: Conflicts and Peace

| Choice | Target |
| --- | --- |
| Rise of Foréval crystal | p2.6.3.1 |
| Adamar Valdorne and the Battle of the Betrayed | p2.6.3.2 |
| Shattered Accord and renewed conflicts | p2.6.3.3 |
| Three Days War | p2.6.3.4 |
| Peace of the Three Bells | p2.6.3.5 |
| Back to Foréval | p2.6 |

### p2.6.4 - Foréval: Settlements and Landmarks

| Choice | Target |
| --- | --- |
| Montaigarde and Valdorne territory | p2.6.4.1 |
| Corsinet territory and Les Courneilles | p2.6.4.2 |
| Carral territory | p2.6.4.3 |
| Trilnat Village and Trilnor territory | p2.6.4.4 |
| Highward and Krelmor territory | p2.6.4.5 |
| Back to Foréval | p2.6 |

### p2.6.5 - Foréval: Industries and Trin Motors

- Feldspar extraction
- Porcelain and artisan glass
- Agriculture and paper production
- Fishing around Highward
- Trin Motors and Trilnat
- Cross-link to the existing Automobile/Trin page

## p2.7 - Monsalac Island

| Choice | Target |
| --- | --- |
| Identity, terrain, and climate | p2.7.1 |
| Nobility and rebellions | p2.7.2 |
| Chaseals and Laressier | p2.7.3 |
| Castle Avencliff and Ashwick Manor | p2.7.4 |
| Modern restoration and island life | p2.7.5 |
| Back to Island Directory | p2.1 |

### p2.7.2 - Monsalac: Nobility and Rebellions

- Old noble order
- Grainfire Rebellion
- Workers' revolt
- Decline and later restoration

### p2.7.3 - Chaseals and Laressier

- Chaseals village
- Laressier creamery and cheese production
- Marquis Etienne Laressier
- Continuing industrial importance

### p2.7.4 - Castle Avencliff and Ashwick Manor

- Castle history
- Damage and abandonment
- Restoration
- Relationship with older island authority

## p2.8 - Farmiston and Rivetshore

| Choice | Target |
| --- | --- |
| Their shared origins | p2.8.1 |
| Revolution and political change | p2.8.2 |
| Farmiston today | p2.8.3 |
| Rivetshore today | p2.8.4 |
| Industry, agriculture, and landmarks | p2.8.5 |
| Back to Island Directory | p2.1 |

### p2.8.1 - Shared Origins

- Historical relationship between the islands
- Aristocratic and agricultural foundations
- Growth of regional inequality

### p2.8.2 - Revolution and Political Change

- Communist movement
- Marshal Kolya Teranin
- Revolution and political transformation
- Long-term consequences

### p2.8.3 - Farmiston Today

- Agricultural identity
- Rural and political legacy
- Relationship with Rivetshore

### p2.8.4 - Rivetshore Today

- Heavy industry
- Working-class identity
- Communist and post-communist legacy

### p2.8.5 - Industry, Agriculture, and Landmarks

- Important industrial sites
- Agricultural regions
- Trade between the islands
- Surviving political and industrial monuments

## p2.9 - Verdanite Island

| Choice | Target |
| --- | --- |
| Identity and geography | p2.9.1 |
| Pre-Karnate history | p2.9.2 |
| The Stratokarnic period | p2.9.3 |
| Arganza and its institutions | p2.9.4 |
| Landmarks, ruins, and architecture | p2.9.5 |
| Back to Island Directory | p2.1 |

### p2.9.1 - Verdanite: Identity and Geography

- Distinct cultural and architectural identity
- Terrain and settlement pattern

### p2.9.2 - Verdanite: Pre-Karnate History

- Earlier inhabitants and settlements
- Surviving ruins
- Transition into the Karnate period

### p2.9.3 - Verdanite: Stratokarnic Period

- Political and architectural movement
- Transformation of the island
- Surviving influence

### p2.9.4 - Arganza and Its Institutions

- Capital identity
- Karnul Office
- Zarnivik Office
- Hotel Zarkazul

### p2.9.5 - Verdanite: Landmarks, Ruins, and Architecture

- Pre-Karnate ruins
- Zundral Hollow
- Institutional architecture
- Stratokarnist legacy

---

# Branch 3 - Major Historical Events

## p3 - Historical Periods

| Choice | Target |
| --- | --- |
| Old kingdoms and noble society | p3.1 |
| Regional conflicts and wars | p3.2 |
| Industrialization | p3.3 |
| Revolutions and political change | p3.4 |
| The emergence of modern Gramados | p3.5 |
| Back to Lore and History | p0 |

## p3.1 - Old Kingdoms and Noble Society

| Choice | Target |
| --- | --- |
| Verdonis and Lord Mathis Vernis | p3.1.1 |
| The old noble order | p3.1.2 |
| Early Solterra beliefs | p3.1.3 |
| Origins of the island identities | p3.1.4 |
| Decline of the old order | p3.1.5 |
| Back to Historical Periods | p3 |

## p3.2 - Regional Conflicts and Wars

| Choice | Target |
| --- | --- |
| Grainfire Rebellion | p3.2.1 |
| Foréval's conflicts and peace | p2.6.3 |
| Allenis Soil Wars | p3.2.2 |
| Monsalac workers' revolt | p3.2.3 |
| Road to the Farmiston-Rivetshore revolution | p3.2.4 |
| Back to Historical Periods | p3 |

## p3.3 - Industrialization

| Choice | Target |
| --- | --- |
| Gramados City and the citrus collapse | p3.3.1 |
| Allenis mining boom | p3.3.2 |
| Rivetshore's industrial expansion | p3.3.3 |
| Foréval industry and Trin Motors | p2.6.5 |
| Monsalac and Laressier | p2.7.3 |
| Back to Historical Periods | p3 |

## p3.4 - Revolutions and Political Change

| Choice | Target |
| --- | --- |
| Farmiston-Rivetshore revolution | p3.4.1 |
| Monsalac workers' revolt | p3.2.3 |
| Decline of aristocratic authority | p3.4.2 |
| New governments and institutions | p3.4.3 |
| Long-term social consequences | p3.4.4 |
| Back to Historical Periods | p3 |

## p3.5 - Emergence of Modern Gramados

| Choice | Target |
| --- | --- |
| Gramados City's rebirth and expansion | p3.5.1 |
| Brutalist growth | p3.5.2 |
| Airport construction and rezoning | p3.5.3 |
| Restoration and preservation | p3.5.4 |
| Modern inter-island trade | p3.5.5 |
| Back to Historical Periods | p3 |

All historical leaf pages use GE dates. When a subject is tied to an old-dated plaque or book, the first relevant page may show both systems and link to p4.

---

# Branch 4 - Gramados Era Calendar

## p4 - Gramados Era Calendar

| Choice | Target |
| --- | --- |
| What is the Gramados Era? | p4.1 |
| How do I convert an old date? | p4.2 |
| Why do old plaques use different dates? | p4.3 |
| How does time advance in Gramados? | p4.4 |
| How are historical periods described? | p4.5 |
| Back to Lore and History | p0 |

## p4.1 - Basis of the Gramados Era

- Year 0 GE corresponds to old-calendar year 1300.
- GE is the official dating system used by Mr. Comrade.
- No hardcoded present-year value.

## p4.2 - Converting Dates

- Old date minus 1300 equals GE date.
- GE date plus 1300 equals old date.
- A small number of stable historical examples.

## p4.3 - Old Plaques and Records

- Many physical texts predate adoption of the GE calendar.
- Old dates are treated as legacy dating, not automatic errors.
- Dual dates appear only where players may directly compare sources.

## p4.4 - Passage of Time

- Gramados years progress alongside real-world years.
- Dialogue avoids naming the current year so annual maintenance is unnecessary.

## p4.5 - Historical Periods

- Use numerical GE ranges and decades.
- Prefer expressions such as “the 600s GE” over numbered centuries.
- Broad periods may overlap between islands.

---

# Branch 5 - Beliefs, Legends, and Traditions

## p5 - Beliefs, Legends, and Traditions

| Choice | Target |
| --- | --- |
| The Holy Seagull and the Six Winds | p5.1 |
| Solterra's sacred life | p5.2 |
| Allenis plume and guardian traditions | p5.3 |
| Foréval's ceremonies and pilgrimages | p5.4 |
| Other regional traditions | p5.5 |
| Back to Lore and History | p0 |

## p5.1 - Holy Seagull and Six Winds

| Choice | Target |
| --- | --- |
| The Holy Seagull | p5.1.1 |
| The Six Winds | p5.1.2 |
| Bell of the Sixth Wind | p5.1.3 |
| Pilgrimage and remembrance | p5.1.4 |
| Back to Beliefs and Traditions | p5 |

## p5.2 - Solterra's Sacred Life

| Choice | Target |
| --- | --- |
| Caldero's religious sites | p5.2.1 |
| Chapels and the Three Furnaces | p5.2.2 |
| El Sendero Blanco | p5.2.3 |
| Hermitages and places of silence | p5.2.4 |
| Back to Beliefs and Traditions | p5 |

## p5.3 - Allenis Plume and Guardian Traditions

| Choice | Target |
| --- | --- |
| Sanctuaire des Plumes | p5.3.1 |
| Guardian monuments | p5.3.2 |
| Paths and pilgrimages | p5.3.3 |
| Restoration as cultural memory | p5.3.4 |
| Back to Beliefs and Traditions | p5 |

## p5.4 - Foréval Ceremonies and Pilgrimages

| Choice | Target |
| --- | --- |
| Three Bells of Peace | p5.4.1 |
| Festival of the Fallen | p5.4.2 |
| Crystal Keepers' Market | p5.4.3 |
| Highward Pilgrimage | p5.4.4 |
| Noble houses and their symbols | p2.6.2 |
| Back to Beliefs and Traditions | p5 |

## p5.5 - Other Regional Traditions

| Choice | Target |
| --- | --- |
| Monsalac memory and restoration | p5.5.1 |
| Farmiston and Rivetshore worker memory | p5.5.2 |
| Verdanite and Stratokarnism | p5.5.3 |
| Gramados and Greenfield local identity | p5.5.4 |
| Back to Beliefs and Traditions | p5 |

---

# Branch 6 - Discovering Lore

## p6 - Discovering Lore

| Choice | Target |
| --- | --- |
| Plaques, monuments, books, and records | p6.1 |
| Speaking with local inhabitants | p6.2 |
| Quests and discoveries | p6.3 |
| Exploring landmarks and buildings | p6.4 |
| Where should I begin? | p6.5 |
| Back to Lore and History | p0 |

## p6.1 - Written and Monumental Sources

- Plaques
- Memorials
- Books and archives
- Conflicting or legacy dates
- Difference between recorded history and local belief
- Link to calendar branch where appropriate

## p6.2 - Local Inhabitants

- NPCs as sources of personal and regional history
- Different witnesses may present different perspectives
- Repeat visits and post-quest dialogue
- Avoid treating every statement as objective truth

## p6.3 - Quests and Discoveries

| Choice | Target |
| --- | --- |
| Regional history quests | p6.3.1 |
| Personal stories | p6.3.2 |
| Industrial mysteries | p6.3.3 |
| Unusual discoveries | p7, conditional |
| Back to Discovering Lore | p6 |

## p6.4 - Landmarks and Buildings

- Historic structures
- Ruins and abandoned industries
- Religious sites
- Working factories with historical importance
- Environmental evidence and changed landscapes

## p6.5 - Suggested Starting Routes, Page 1

| Choice | Target |
| --- | --- |
| Gramados City districts | p1.2 |
| Caldero and Solterra | p2.4.3 |
| Allen Point and Allenis | p2.5.3 |
| Trilnat and Foréval | p2.6.4.4 |
| More routes | p6.5.1 |
| Back to Discovering Lore | p6 |

## p6.5.1 - Suggested Starting Routes, Page 2

| Choice | Target |
| --- | --- |
| Chaseals and Castle Avencliff | p2.7 |
| Farmiston and Rivetshore | p2.8 |
| Arganza and Verdanite | p2.9.4 |
| Greenfield | p2.3 |
| Previous routes | p6.5 |
| Back to Discovering Lore | p6 |

---

# Conditional Branch 7 - Unusual Discoveries

## p7 - Unusual Discoveries

This page is not visible from the public Lore and History tree until the player has made at least one qualifying discovery. Its individual choices should also be conditionally available.

| Conditional choice | Unlock source |
| --- | --- |
| Empire Block remnants | Relevant dialogue, location, or quest completion |
| Hidden Trin prototypes and records | Relevant Trin quest or discovered record |
| Gramthanix | Direct Gramthanix-related discovery |
| The rifts | Rift-related discovery |
| The Twingo Juice virus | Relevant Gramthanix record or quest |
| Back to Quests and Discoveries | p6.3 |

These pages must never reveal information beyond what the player's unlock condition establishes.

If CustomNPCs cannot conditionally hide individual wheel choices cleanly, each subject should instead be attached directly to the dialogue or quest that unlocks it rather than grouped under p7.

---

# Cross-Link Map

| Lore subject | Related tutorial branch |
| --- | --- |
| Modern economy and inter-island trade | Economy and Banking |
| Regional work and industries | Jobs and Professions |
| Domains, workshops, farms, garages, and other historic properties | Real Estate and Housing |
| Trin Motors and automobile culture | Automobile |
| Town Hall and newcomer role | Getting Started |

Cross-links should point directly to the relevant subject page when possible, not merely to the other tutorial's main menu.

---

# Implementation Order

1. p0 and Branch 1 - establish the setting.
2. p2.0 and p2.1 - create the island directory.
3. Build each island hub and its stable public pages.
4. Build Branch 3 using cross-links to avoid duplicating island history.
5. Build the calendar branch and convert all dialogue dates to GE.
6. Build belief and tradition pages from established island material.
7. Add the discovery branch and exploration routes.
8. Add conditional lore only after confirming the available unlock conditions.
9. Perform a final pass for page length, duplicated information, stale dates, and missing return paths.

