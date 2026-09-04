## p0 -  Introduction to Gramados Economy

**Dialogue ID:** `394`

**NPC Text**

Gramados has a dynamic economy where Grons and cents are the lifeblood of your journey. Money management is crucial! Here, you'll learn about how to handle your finances, open bank accounts, take loans, and even navigate the simulated stock market.

**Player Input Options**

* Tell me about money commands!
  → **395 — p1 - Money Commands Tutorial**
* What about banks?
  → **396 — p2 - Banking System**
* How do loans work?
  → **397 — p3 - Loans**
* What's this stock market you mentioned?
  → **398 — p4 - Stock Market**
* What's the deal with banks as structures?
  → **399 — p5 - Banks and Structures**
* I've heard enough for now.
  → **349 — p0.4**

---

## p1 - Money Commands Tutorial

**Dialogue ID:** `395`

**NPC Text**

Managing your money efficiently is key. Your pouch holds Grons and cents, but you'll also find money in physical forms. Here's what you can do with commands:

- !mymoney: Check your current balance.
- !deposit: Move money from your main hand into your pouch.
- !depositall: Transfer all money items in your inventory to your pouch.
- !withdraw: Take money out of your pouch in specific denominations. Want 40 bills of 10g? Try !withdraw 10g 40.

**Player Input Options**

* What happens if I die while holding money?
  → **400 — p1.1 - Money on death**
* Go back to main menu.
  → **394 — p0 -  Introduction to Gramados Economy**

---

## p2 - Banking System

**Dialogue ID:** `396`

**NPC Text**

Banks are invaluable! While your pouch is handy, creating a bank account opens up new possibilities.

- It costs 20,000g to create a bank account using !bank make <name>.

- You can deposit and withdraw funds using !myBank deposit or !myBank withdraw.

- Freeze your account for profit! For example:
  - 1 week IRL = 4% interest
  - 2 weeks IRL = 9% interest
  - 1 month IRL = 14% interest
  - 2 months IRL = 20% interest
  - 3 months IRL = 24% interest

Run !bank freeze <code> <freezePlan> to lock in your earnings. To collect your profits, use !bank collect <code>.

**Player Input Options**

* What happens if I want to remove or rename my bank?
  → **401 — p2.1 - Remove or rename bank**
* What else can I do with banks?
  → **402 — p2.2 - Banks Autopay**
* What about loans?
  → **397 — p3 - Loans**
* Go back to main menu.
  → **394 — p0 -  Introduction to Gramados Economy**

---

## p3 - Loans

**Dialogue ID:** `397`

**NPC Text**

Need quick money? Take out a loan using !loan take <amount>. But remember, loans come with 12.5% interest, and you must repay them using !loan pay <amount> within the agreed time.

Failing to repay your loan has consequences:

- Your criminality score increases, making you more likely to be arrested by the Gramados Police or swatted by the SPO.

Loans are powerful tools but carry significant risks if misused.

**Player Input Options**

* How does criminality work?
  → **405 — p3.1 - Criminality**
* Go back to main menu.
  → **394 — p0 -  Introduction to Gramados Economy**

---

## p4 - Stock Market

**Dialogue ID:** `398`

**NPC Text**

The stock market in Gramados simulates real-world supply and demand. Wholesales adjust their buy prices based on market conditions:

- Frequent sales: Lower prices.
- Rare items: Higher prices.

Each island has unique demands. For example, in Greenfield Island, variety is king, while Farmiston rewards monoculture. Use the stock exchange dashboard (https://legends-of-gramdatis.com/gramados_era/stock-value.html) to track trends and maximize your profits!

**Player Input Options**

* What are wholesales?
  → **403 — p4.1 - Wholesales**
* Go back to main menu.
  → **394 — p0 -  Introduction to Gramados Economy**

---

## p5 - Banks and Structures

**Dialogue ID:** `399`

**NPC Text**

While bank accounts are managed entirely through commands, there are physical banks spread across Gramados. These structures play a role in criminal gameplay. Players who choose a criminal path can attempt to pillage them for high-risk, high-reward heists!

**Player Input Options**

* How does criminality work?
  → **405 — p3.1 - Criminality**
* Go back to main menu.
  → **394 — p0 -  Introduction to Gramados Economy**

---

## p1.1 - Money on death

**Dialogue ID:** `400`

**NPC Text**

In Gramados, you keep your inventory when you die, but money is an exception.

- Coins and bills will drop entirely on death, making them lootable by others.
- If you store money in your pouch, only 50% of the pouch's content will drop.

To minimize losses, always keep your funds in your pouch using !deposit or !depositall. This ensures that only part of your money is at risk during an untimely demise!

Perhaps, you could also store your money in a bank account, those are guaranteed safety.

**Player Input Options**

* Tell me more about banks.
  → **396 — p2 - Banking System**
* What about loans?
  → **397 — p3 - Loans**

---

## p2.1 - Remove or rename bank

**Dialogue ID:** `401`

**NPC Text**

Managing your bank account is simple:

- Use !bank remove <code> to delete a bank if it's no longer needed.
- Use !bank setDisplayName <code> <name> to give your bank a new name.
- Use !bank setDesc <code> <description> to add more details about your account.

**Player Input Options**

* What else can I do with banks?
  → **402 — p2.2 - Banks Autopay**
* What about loans?
  → **397 — p3 - Loans**
* Go back to main menu.
  → **394 — p0 -  Introduction to Gramados Economy**

---

## p2.2 - Banks Autopay

**Dialogue ID:** `402`

**NPC Text**

Banks have an autopay feature, great for regular payments. Here's how it works:

- Add someone to autopay with !myBank addAutopay <bank> <player> <amount>.
- Change the autopay amount with !myBank changeAutopayAmount <bank> <player> <amount>.
- Remove someone from autopay with !myBank removeAutopay <bank> <player>.

You can also collect accumulated autopay funds using !myBank collectAutopay <bank>.

**Player Input Options**

* How do loans work?
  → **397 — p3 - Loans**
* What's the stock market about?
  → **Unlinked target (`Dialog: -1`)**
* Go back to main menu.
  → **394 — p0 -  Introduction to Gramados Economy**

---

## p4.1 - Wholesales

**Dialogue ID:** `403`

**NPC Text**

There are two types of wholesales in Gramados:

- Resource Wholesales: Where you can buy raw materials like seeds, sand, or clay to fuel your job or industry.
- Export Wholesales: Where you sell your production. Prices vary based on supply and demand.

Remember, each island has specific demands, so adapt your production to the local market!

**Player Input Options**

* Can I track stock prices?
  → **404 — p4.1.1 - Track Stock Prices**
* Go back to main menu.
  → **394 — p0 -  Introduction to Gramados Economy**

---

## p4.1.1 - Track Stock Prices

**Dialogue ID:** `404`

**NPC Text**

Absolutely! The Stock Exchange Dashboard (https://legends-of-gramdatis.com/gramados_era/stock-value.html) shows live trends and price changes. Use it to monitor the demand for your products and plan your sales for maximum profit.

**Player Input Options**

* I'm ready to go back to the main menu.
  → **394 — p0 -  Introduction to Gramados Economy**

---

## p3.1 - Criminality

**Dialogue ID:** `405`

**NPC Text**

Criminality is a system tracking your illegal activities. If you rob banks or evade loans, your criminality score rises.

High scores can trigger police investigations, and if you're caught, you may face fines, arrests, or a SWAT raid by the SPO. Proceed carefully if you choose the criminal path!

**Player Input Options**

* What are the benefits of robbing banks?
  → **406 — p3.1.1 - Robbing Banks**
* I'm done with this topic.
  → **394 — p0 -  Introduction to Gramados Economy**

---

## p3.1.1 - Robbing Banks

**Dialogue ID:** `406`

**NPC Text**

Pillaging banks is dangerous but lucrative. Successfully robbing a bank can yield significant rewards, including Grons and rare items. However, the risks are high, and only the most daring criminals attempt it.

**Player Input Options**

* What else can I learn about Gramados?
  → **349 — p0.4**

---

---

<!-- BEGIN GENERATED LIVE SOURCE MAP -->
## Live Source Mapping

> Live CustomNPCs revision: `8b58c03`. The existing prose above is preserved as maintained wiki content.

| Dialogue ID | Live page title | Source |
|---:|---|---|
| `394` | p0 -  Introduction to Gramados Economy | `world/customnpcs/dialogs/TUTO - Economy and Banking/394.json` |
| `395` | p1 - Money Commands Tutorial | `world/customnpcs/dialogs/TUTO - Economy and Banking/395.json` |
| `396` | p2 - Banking System | `world/customnpcs/dialogs/TUTO - Economy and Banking/396.json` |
| `397` | p3 - Loans | `world/customnpcs/dialogs/TUTO - Economy and Banking/397.json` |
| `398` | p4 - Stock Market | `world/customnpcs/dialogs/TUTO - Economy and Banking/398.json` |
| `399` | p5 - Banks and Structures | `world/customnpcs/dialogs/TUTO - Economy and Banking/399.json` |
| `400` | p1.1 - Money on death | `world/customnpcs/dialogs/TUTO - Economy and Banking/400.json` |
| `401` | p2.1 - Remove or rename bank | `world/customnpcs/dialogs/TUTO - Economy and Banking/401.json` |
| `402` | p2.2 - Banks Autopay | `world/customnpcs/dialogs/TUTO - Economy and Banking/402.json` |
| `403` | p4.1 - Wholesales | `world/customnpcs/dialogs/TUTO - Economy and Banking/403.json` |
| `404` | p4.1.1 - Track Stock Prices | `world/customnpcs/dialogs/TUTO - Economy and Banking/404.json` |
| `405` | p3.1 - Criminality | `world/customnpcs/dialogs/TUTO - Economy and Banking/405.json` |
| `406` | p3.1.1 - Robbing Banks | `world/customnpcs/dialogs/TUTO - Economy and Banking/406.json` |
<!-- END GENERATED LIVE SOURCE MAP -->
