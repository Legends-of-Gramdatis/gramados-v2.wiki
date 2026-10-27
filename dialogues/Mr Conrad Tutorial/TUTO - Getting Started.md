## p0.0 - Welcome

**Dialogue ID:** `345`

**NPC Text**

Welcome to Gramados! You've just arrived in a land rich with opportunity, where every corner holds the promise of adventure or enterprise. Here in Gramados, the monarchy has established a thriving system that you'll soon get to explore. Whether you're here to earn a fortune, discover forgotten lore, or settle down in a house of your own, Gramados has something for everyone.

Before you start, let me guide you through some basics so you can get the most out of your journey here.

**Player Input Options**

* What's special about Gramados commands?
  → **346 - p0.1**
* I would like to ask about something more specific.
  → **349 - p0.4**

---

## p0.1

**Dialogue ID:** `346`

**NPC Text**

Gramados uses a unique command system based on '!' rather than the usual '/'. This makes things simpler for the backend. For example, type !help to see a list of all available commands or !menu to browse the main features. You'll also use these commands to manage your money, communicate, and more.

**Player Input Options**

* What is the Town Hall and where am I?
  → **347 - p0.2**

---

## p0.2

**Dialogue ID:** `347`

**NPC Text**

This Town Hall is the heart of Gramados City, and it's where every new arrival first lands. It serves as a central hub of information, law, and order. Here you'll find guidance for any path you wish to take. Think of it as your starting point.

**Player Input Options**

* How can I learn more about specific systems here?
  → **348 - p0.3**

---

## p0.3

**Dialogue ID:** `348`

**NPC Text**

I can help you with that! Gramados has a range of systems, and I can direct you to resources for each one. Just choose a branch below, and I'll point you to the best place to start learning.

**Player Input Options**

* I'm ready to get started!
  → **349 - p0.4**

---

## p0.4

**Dialogue ID:** `349`

**NPC Text**

Great! Here's how this works: You can choose any of the six branches below to dive into different aspects of life in Gramados. Each branch contains a set of tutorials and instructions tailored to help you understand that system.

**Player Input Options**

* Jobs and Professions
  → **356 - p0.0 - Jobs and Professions Branch**
* Automobiles
  → **386 - p0 - Automobile**
* Economy and Banking
  → **394 - p0 -  Introduction to Gramados Economy**
* Other Currencies
  → **350 - p1.0 - Other Currencies**
* Real Estate and Housing
  → **Unlinked target (`Dialog: -1`)**
* Lore and History
  → **Unlinked target (`Dialog: -1`)**

---

## p1.0 - Other Currencies

**Dialogue ID:** `350`

**NPC Text**

Special currencies like Arcade Money, Vote Money, and Shop Money play unique roles in Gramados. Each one can be earned or spent in different ways, and they add variety to how you can engage with the economy here.

To get started, let's go over each type and how you can make the most of them.

**Player Input Options**

* Tell me about Vote Money.
  → **351 - p1.1 - Vote money**
* What can I do with Arcade Money?
  → **352 - p1.2 - Arcade Money**
* How does Shop Money work?
  → **353 - p1.3 - Shop Money**
* Can I exchange these currencies for Grons?
  → **354 - p1.4 - Exchange For Grons**
* Can I lose these currencies if I die?
  → **355 - p1.5 - Loss on Death**
* I have more questions.
  → **349 - p0.4**

---

## p1.1 - Vote money

**Dialogue ID:** `351`

**NPC Text**

Vote Money is a currency you earn by supporting Gramados through voting for the server on various Minecraft server listing sites. Each vote helps Gramados gain visibility, and in return, you'll receive Vote Money as a reward.

You can use Vote Money to get exclusive items, participate in events, or access certain areas on the map. It's a way for Gramados to thank players for supporting the community.

NOTE: THIS SYSTEM IS OUTDATED
It is planned to update this system.

**Player Input Options**

* I have more questions.
  → **350 - p1.0 - Other Currencies**
* Thank you !
  → **Closes the dialogue**

---

## p1.2 - Arcade Money

**Dialogue ID:** `352`

**NPC Text**

Arcade Money is a fun currency that you can earn by participating in events, lotteries, and special activities. Think of it as Gramados' prize currency, available through mini-games and social events held around the islands.

With Arcade Money, you'll be able to buy rare cosmetics, enter special competitions, and sometimes unlock unique quests. It's a great currency to use if you enjoy community events and want a bit of friendly competition.

NOTE: This system still needs working on.

**Player Input Options**

* I have more questions.
  → **350 - p1.0 - Other Currencies**
* Thank you !
  → **Closes the dialogue**

---

## p1.3 - Shop Money

**Dialogue ID:** `353`

**NPC Text**

Shop Money is intended for aesthetics and customization only. Unlike Grons, it doesn't give you any direct economic advantage, but it does allow you to express your unique style in Gramados.

You'll be able to purchase items like chat colors, new emotes, and car skins using Shop Money. In the future, this currency will be available for purchase through micro-transactions.

**Player Input Options**

* I have more questions.
  → **350 - p1.0 - Other Currencies**
* Thank you !
  → **Closes the dialogue**

---

## p1.4 - Exchange For Grons

**Dialogue ID:** `354`

**NPC Text**

Good question! Currently, none of these special currencies-Vote Money, Arcade Money, or Shop Money-can be exchanged for Grons. They're meant to be used in their own unique ways and can't be transferred into the main economy.

This keeps each currency valuable in its own right and makes it easier to distinguish their purposes.

**Player Input Options**

* I have more questions.
  → **350 - p1.0 - Other Currencies**
* Thank you !
  → **Closes the dialogue**

---

## p1.5 - Loss on Death

**Dialogue ID:** `355`

**NPC Text**

No, you don't need to worry about losing these currencies on death. Unlike Grons, which can drop from your pouch, these special currencies are kept safe and secure, even if you encounter a bit of bad luck out there.

Whether you're carrying Vote Money, Arcade Money, or Shop Money, you can adventure freely without fear of losing them.

**Player Input Options**

* I have more questions.
  → **350 - p1.0 - Other Currencies**
* Thank you !
  → **Closes the dialogue**

---

## How to get started?

**Dialogue ID:** `407`

**NPC Text**

If you're looking for guidance on getting started, I recommend speaking with our onboarding specialist, Mr. Conrad. You'll find him inside, just through the door to the left of the main staircase here at the Town Hall. He has all the information you need to help you settle in, from job opportunities to basic survival tips. Go on, he's expecting you!

**Player Input Options**

*No player input options.*

---

---

<!-- BEGIN GENERATED LIVE SOURCE MAP -->
## Live Source Mapping

> Live CustomNPCs revision: `8b58c03`. The existing prose above is preserved as maintained wiki content.

| Dialogue ID | Live page title | Source |
|---:|---|---|
| `345` | p0.0 - Welcome | `world/customnpcs/dialogs/TUTO - Getting Started/345.json` |
| `346` | p0.1 | `world/customnpcs/dialogs/TUTO - Getting Started/346.json` |
| `347` | p0.2 | `world/customnpcs/dialogs/TUTO - Getting Started/347.json` |
| `348` | p0.3 | `world/customnpcs/dialogs/TUTO - Getting Started/348.json` |
| `349` | p0.4 | `world/customnpcs/dialogs/TUTO - Getting Started/349.json` |
| `350` | p1.0 - Other Currencies | `world/customnpcs/dialogs/TUTO - Getting Started/350.json` |
| `351` | p1.1 - Vote money | `world/customnpcs/dialogs/TUTO - Getting Started/351.json` |
| `352` | p1.2 - Arcade Money | `world/customnpcs/dialogs/TUTO - Getting Started/352.json` |
| `353` | p1.3 - Shop Money | `world/customnpcs/dialogs/TUTO - Getting Started/353.json` |
| `354` | p1.4 - Exchange For Grons | `world/customnpcs/dialogs/TUTO - Getting Started/354.json` |
| `355` | p1.5 - Loss on Death | `world/customnpcs/dialogs/TUTO - Getting Started/355.json` |
| `407` | How to get started? | `world/customnpcs/dialogs/TUTO - Getting Started/407.json` |
<!-- END GENERATED LIVE SOURCE MAP -->
