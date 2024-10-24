## **Stock Market System Guide**

The **Gramados Stock Market** is a dynamic economic system where players can sell items for the in-game currency, **Grons**, while influencing item prices through supply and demand. Prices fluctuate based on how frequently items are sold, how much time has passed since their last sale, and the variety of items being sold. This guide explains the mechanics of the stock market and how players can maximize their earnings by understanding the factors that affect it.

### **1. Stock Market Overview**

The stock market in Gramados consists of several regions, each with its own unique economic variables that affect item prices. These regions are governed by **Region Generals**, which determine how item prices behave based on regional traits.

- **Regions:** Different islands or areas represent distinct markets, each with unique **stock multipliers**, **stock flexibility**, and **variety bonuses**.
- **Stock Prices:** Every item in the stock market has a **current price** that fluctuates based on the number of sales, time since last sale, and regional factors.
- **Reference Price:** This is the baseline value for each item. Prices fluctuate above or below this value depending on market activity.

---

### **2. Factors Influencing Stock Prices**

Several key factors determine how item prices evolve within the Gramados stock market:

#### **A. Time Since Last Sale**
- The system tracks the **last sale time** of every item. If significant time passes without an item being sold, its price will increase due to scarcity.
- Conversely, frequent sales will lower the price of the item due to higher availability.

#### **B. Quantity Sold**
- Each item has a **quantity factor**, usually ranging between 100 and 300 items. The price decreases for every batch of items sold that exceeds this factor. For instance, if you sell a large amount of an item, the price will drop accordingly.
  
#### **C. Price Evolution Factor**
- The **Price Evolution Factor** controls how much a stock price changes with every sale (5%) or over time (0.5%). When items are sold, this factor decreases their price relative to the quantity sold. Items left unsold for long periods will experience price increases.

#### **D. Variety Bonus**
- Each region provides a **variety bonus** or malus, which is an extra incentive based on the diversity of items sold in a single delivery. This bonus affects the overall earnings of a sale.
  - **Polyculture (Bonus):** In some regions, such as the **Greenfield Farming Industry**, players are rewarded for selling a variety of goods at once. Selling a mix of crops will increase your total earnings due to the variety bonus.
  - **Monoculture (Malus):** Other regions, like **Farmiston**, prefer monoculture, where selling large quantities of a single item is more profitable than a diverse delivery. For example, selling crates of only wheat will yield better rewards than a mixed crate of wheat and chicken.

  The variety bonus only applies to **individual deliveries**. If you make multiple deliveries, each one is calculated separately. For instance, in **Farmiston**, if you sell one crate of wheat and then a separate crate of chicken, you will benefit more than if both crates contained a mix of wheat and chicken.

#### **E. Random Market Fluctuations**
- The stock market introduces randomness into the price changes to reflect real-world unpredictability. This randomness is influenced by whether the **current price** is above or below the **reference price**. When the price is lower than usual, there’s a higher chance for a price increase, and vice versa.

#### **F. Regional Effects**
- Each region has **general economic conditions** that include:
  - **Stock Multiplier:** A regional multiplier that directly affects the price of all items sold in that region.
  - **Stock Flexibility:** This determines how sensitive the region’s stock market is to fluctuations in price, either softening or amplifying the changes caused by sales.
  - **Variety Bonus:** As explained, this either incentivizes diversity in deliveries or rewards players for specializing in a single product, depending on the region.

---

### **3. How Item Prices Are Updated**

Stock prices are updated at specific moments: during **server restarts** and after **item sales**.

#### **A. Server Restarts**
At every server restart (which occurs four times a day), the system updates all stock prices based on the time elapsed since the last sale. Items that haven’t been sold for a while will see a **price increase** due to scarcity, while frequently sold items may experience **price decreases**.

#### **B. Item Sales**
When a player sells items to the stock market, prices are recalculated based on:
1. **Quantity Sold:** The more of an item you sell, the greater the price decrease.
2. **Regional Variety Bonus:** Depending on the region’s preference for polyculture or monoculture, your earnings are adjusted accordingly. This factor applies to single deliveries at a time, so planning your sales strategy can significantly boost your profits.
3. **Price Evolution Factor:** The system dynamically adjusts the prices based on the impact of your sale.

---

### **4. Selling Goods in Bulk**

Bulk sales allow you to move large quantities of items, but they will significantly impact the market price. Be mindful of how much you're selling at once, as the price will drop after large deliveries.

#### **A. Wholesale Deliveries**
When players sell crates full of items, the system processes these bulk deliveries and adjusts the price based on the **quantity factor**. For example, if the **quantity factor** of wheat is 150, selling more than 150 units will cause a noticeable price drop.

#### **B. Monoculture vs Polyculture**
For industries that value **monoculture** (like Farmiston), selling large quantities of a single item will maximize your profits. For industries that prefer **polyculture** (like Greenfield Farming), you’ll earn more by delivering a diverse range of products.

---

### **5. Earnings Multiplier and Variety Bonus**

When calculating your total earnings from a delivery, the system applies an **earnings multiplier** that can be influenced by the region’s **variety bonus**.

- The **earnings multiplier** starts at a base value of 1 and increases based on the diversity of items sold in the same delivery.
- In polyculture regions, having a variety of goods increases the multiplier, while in monoculture regions, focusing on one product will yield higher rewards.
  
For example, if you’re farming in **Greenfield** and deliver a mix of crops (like wheat, carrots, and potatoes), the variety bonus will boost your total earnings. Conversely, in **Farmiston**, selling a crate of just wheat will be more profitable than mixing in other products.

---

### **6. Tips for Using the Stock Market**

Here are some strategies to maximize your profits and influence stock prices:

- **Time Your Sales:** If an item hasn’t been sold in a while, its price will likely be higher due to scarcity. Hold onto goods and sell them when prices peak.
- **Sell in Bulk for Price Manipulation:** If you want to lower the price of an item, sell it in large quantities to flood the market.
- **Leverage Variety Bonuses:** In regions like Greenfield, aim to sell a variety of items at once to benefit from the variety bonus. In regions like Farmiston, focus on monoculture to maximize your gains.
- **Understand Regional Preferences:** Always pay attention to whether the region prefers polyculture or monoculture. This can drastically affect your earnings.

---

### **7. Conclusion**

The Gramados Stock Market is a robust system that rewards strategic selling. By understanding how time, sales volume, and regional effects influence prices, you can maximize your earnings and manipulate the market in your favor.

---

### **8. Editing the Stock Value JSON**

For server admins or contributors, you can [learn how to edit the stock value JSON here](StockValueJSONEditing) to manually adjust stock prices, quantities, and region-specific bonuses. This guide provides detailed instructions on how to update the stock market data to maintain balance and fun for players.