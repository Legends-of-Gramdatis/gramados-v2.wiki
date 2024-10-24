### JSON Editing Guidelines for Gramados Stock Exchange

This page will guide you through editing the stock exchange data for Gramados. The stock data is stored in JSON format, and you can find the original JSON file in this repository: [Stock Exchange JSON Data](https://github.com/Legends-of-Gramdatis/gramados-v2/blob/main/world/customnpcs/scripts/stock_exchange_data.json).

### JSON Structure

Here’s an overview of the JSON structure:

```json
{
  "Region Name": {
    "item_name:id": {
      "display_name": "Item Display Name",
      "reference_price": 100,           // Original price of the item
      "current_price": 90,              // Current price of the item (will fluctuate)
      "min_price": 10,                  // Minimum price it can reach
      "max_price": 200,                 // Maximum price it can reach
      "quantity_sold": 0,               // Amount of this item sold in the market
      "last_sold_time": 0,              // Timestamp of when the item was last sold
      "quantity_factor": 200            // Factor used to determine market influence
    }
  },
  "Region Generals": {
    "Region Name": {
      "stock_multiplier": 1,            // Multiplier for stock price
      "stock_flexibility": 1,           // Flexibility in stock price variation
      "variety_bonus": 0.1              // Bonus or penalty for having a variety of goods
    }
  }
}
```

### Key Sections

1. **Item Information**:
   - **`reference_price`**: The base price of the item.
   - **`current_price`**: The fluctuating price; it starts equal to the `reference_price`.
   - **`min_price`**: The lowest possible price.
   - **`max_price`**: The highest possible price.
   - **`quantity_sold`**: Amount of the item sold in the marketplace.
   - **`last_sold_time`**: The timestamp when the item was last sold. **New entries should set this to `0`**.
   - **`quantity_factor`**: A value that affects how quickly the stock price changes based on sales.

2. **Region Generals** (Optional):
   - **`stock_multiplier`**: Influences how stock prices behave across the entire region.
   - **`stock_flexibility`**: Adjusts how flexible the prices are in response to sales and trends.
   - **`variety_bonus`**: Adds a bonus or penalty for having a diverse stock.

### Guidelines for Adding New Entries

1. **Price Consistency**: 
   - When adding a new item, **ensure that the `current_price` matches the `reference_price`**. This helps maintain a stable starting point for new items in the marketplace.
   
2. **Sales Time Initialization**: 
   - Always set **`last_sold_time` to `0`** when adding new items. This ensures that the item is not mistakenly counted in stock scripts before it's actually sold. The item’s price will still fluctuate with market randomness, but it will not increase unnecessarily.

3. **Region Generals**: 
   - These settings are **optional** and not required for every region. However, they can provide more dynamic control over stock fluctuations if used.

### Example of a New Entry

```json
{
  "Gramados Farming": {
    "forestry:blueberryitem:0": {
      "display_name": "Blueberry",
      "reference_price": 30,
      "current_price": 30,      // Must match reference_price
      "min_price": 10,
      "max_price": 150,
      "quantity_sold": 0,
      "last_sold_time": 0,      // Must be set to 0 for new entries
      "quantity_factor": 200
    }
  }
}
```

For more details and the original file, you can visit the repository [here](https://github.com/Legends-of-Gramdatis/gramados-v2/blob/main/world/customnpcs/scripts/stock_exchange_data.json).

Happy editing!