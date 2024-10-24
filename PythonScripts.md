# **Python Scripts: Stock Exchange Data Management**

The **Stock Exchange System** in Gramados relies heavily on Python scripts to manage data, update stock prices, and generate visual representations of market trends. This page explains the key functions of the stock exchange Python script, providing insights into its operation and integration with the server.

## **Overview**

The Python script automates the processing of stock market data from the server, ensuring that the stock prices are up-to-date and visually represented for players to analyze. It does this by:
1. **Reading data from JSON** files.
2. **Updating CSVs** with the latest stock prices.
3. **Generating visual plots** for regions, displaying item prices over time.

The script ensures that the stock data is accessible via the **Gramados website**, where players can view up-to-date stock prices in graph form.

---

## **Main Script Functions**

### 1. **`read_json(file_path)`**
This function reads and loads the JSON data containing stock information from the server. It serves as the primary data source for updating CSVs and generating plots.

### 2. **`update_csv(region, data, enable_plot)`**
This function:
- Reads the existing CSV file for a particular region (if it exists).
- Appends new stock prices with the current timestamp as a new column.
- If the CSV does not exist, it creates one and inserts the data from the JSON file.
- After updating the CSV, if enabled, it will call the `generate_region_plot` function to create a visual plot for that region.

**Key Features:**
- **Automatic CSV creation** if the file does not exist.
- Updates are made with the latest timestamp.
- Previous item data is maintained, and new items are added dynamically.

### 3. **`generate_region_plot(region, csv_file)`**
This function creates a visual plot for all items in a given region, displaying stock prices over time. It:
- Extracts timestamps and prices from the CSV file.
- Generates a line graph for each item, showing how the price has fluctuated over time.
- Orders items by their current price, displaying them from highest to lowest.
- Saves the plot as a PNG image, which is displayed on the **Gramados website** for players.

**Plot Features:**
- **Y-Axis Scaling**: Adjusts dynamically based on the highest price encountered.
- **Timestamp Management**: Limits the number of X-axis labels for clarity.
- **Legend Positioning**: Places the legend outside the graph to avoid clutter.
- **Automatic Image Saving**: The plot is saved in a specific directory for easy access.

### 4. **`main(enable_csv_update=True, enable_plot_creation=True)`**
This is the core function that orchestrates the entire process:
- It reads the stock data from the JSON file.
- For each region in the JSON, it updates the corresponding CSV file.
- Optionally, it generates a plot for each region.
- Skips over the "Region Generals" section as it is not used for plotting.

**Main Settings:**
- `enable_csv_update`: Controls whether the script should update CSVs.
- `enable_plot_creation`: Controls whether the script should generate plots for each region.

---

## **How the Script Works**

1. **Data Source**: The script reads stock data from a JSON file located at:
   ```
   /home/mouette/minecraft/gramados-v2/world/customnpcs/scripts/stock_exchange_data.json
   ```
   This file contains all the stock information for each region.

2. **CSV Management**: CSV files are updated for each region with the latest stock prices. If a region does not have a CSV, one is created.

3. **Plot Generation**: After updating the CSVs, the script generates plots that visually display stock price trends over time. The plots are saved as images in the following directory:
   ```
   /home/mouette/website/www/html/legends-of-gramdatis/img/gramados_stocks/
   ```

4. **Output**: Both the CSV files and plot images are made available for viewing on the **Gramados website**, allowing players to see live updates of stock prices.

---

## **Customization and Usage**

### **Updating Stock Data**
To update stock data, the script must be executed periodically. This can be automated via a cron job or similar scheduling method on the server.

### **Enabling/Disabling Features**
When running the script, you can control whether CSV updates or plot creation is enabled by passing `True` or `False` to the `main()` function:
```python
main(enable_csv_update=True, enable_plot_creation=True)
```