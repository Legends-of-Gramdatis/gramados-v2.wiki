### How to Edit the Stock Value JSON

This page will guide you through the process of editing the stock value JSON, which controls the pricing, quantity, and other stock-related variables in the game. It is vital to follow the structure closely to ensure the system functions as intended.

---

#### JSON Structure

The JSON file is structured around various industries and regions. Each entry includes several key attributes that define the behavior of items, including their price, sales data, and regional stock management rules. Below is an explanation of each part of the JSON:

---

### Industry-Specific Stock Entries

Each industry is represented as a key in the JSON object, which contains individual item entries. Here’s a breakdown of the typical structure for an item:

#### Example Item Entry:

```json
"harvestcraft:lemonitem:0": {
    "display_name": "Lemon",
    "reference_price": 20,
    "current_price": 13,
    "min_price": 5,
    "max_price": 100,
    "quantity_sold": 0,
    "last_sold_time": 0,
    "quantity_factor": 300
}
```

#### Field Breakdown:
- **`display_name`**: The user-facing name of the item.
- **`reference_price`**: The default price of the item used for calculations.
- **`current_price`**: The current market price of the item.
- **`min_price`**: The minimum price the item can drop to, preventing the market from crashing completely.
- **`max_price`**: The maximum price cap for the item to avoid infinite inflation.
- **`quantity_sold`**: The amount of this item sold. Helps track demand.
- **`last_sold_time`**: The timestamp of when the item was last sold.
- **`quantity_factor`**: Determines how sensitive the price is to changes in quantity sold. Higher values make the item more stable, while lower values make the price fluctuate more based on sales.

---

### Regional and General Stock Modifiers

The **Region Generals** section contains the overarching variables that influence stock behaviors for various industries within specific regions. It introduces an additional factor called **variety_bonus**, which impacts earnings when selling multiple types of products in the same industry.

#### Example Regional Stock Modifiers:

```json
"Greenfield Farming": {
    "stock_multiplier": 1,
    "stock_flexibility": 1,
    "variety_bonus": 0.25
}
```

#### Field Breakdown:
- **`stock_multiplier`**: Multiplier applied to stock earnings or expenses. A value of `1` means no change, while higher values increase earnings.
- **`stock_flexibility`**: Governs how flexible the stock prices are. A value of `1` represents default flexibility.
- **`variety_bonus`**: This value determines how earnings are affected by the diversity of items sold. Positive values increase earnings for selling a variety of items (e.g., in polyculture-focused industries like **Greenfield Farming**), while negative values encourage selling a single item type (e.g., monoculture-focused regions like **Farmiston**).

---

### Editing the JSON

1. **Locate the Section**: First, find the section for the industry or region you want to edit. For example, if you're editing items in **Gramados Farming**, locate that key.
   
2. **Modify Item Values**: Edit the values as needed. Ensure that the changes make sense for the game's balance. For example, if adjusting **current_price**, consider the **min_price** and **max_price** to avoid imbalances.

   - When editing the **quantity_factor**, keep in mind that this affects how sensitive the item’s price is to quantity sold. Higher numbers mean more stability, while lower numbers lead to more volatility.

3. **Adjust Variety Bonus**: For industries where selling a variety of items should reward players more (polyculture), increase the **variety_bonus**. In regions that reward monoculture, like **Farmiston**, lower or negative values should be set for **variety_bonus** to penalize diversity and encourage single-item sales.

---

### Example of Editing a JSON

If you want to update the prices and variety bonus for **Farmiston** farmers focusing on monoculture, you could change the **variety_bonus** to a more negative value and fine-tune prices:

```json
"Farmiston": {
    "stock_multiplier": 1,
    "stock_flexibility": 1,
    "variety_bonus": -0.25  // Penalizes diversity more strongly
}
```

---

### Key Notes:
- Always ensure that **min_price** and **max_price** values make logical sense relative to the **reference_price**.
- Be careful when adjusting **quantity_factor**. A very low number can lead to rapid price swings, while a very high number can make prices stagnant.

--- 

Following this guide will help you maintain the integrity of the stock system, ensuring balanced gameplay while offering strategic depth based on regional and industry-specific dynamics.