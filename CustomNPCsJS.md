# **CustomNPCsJS Scripts**

This page provides an overview of the various CustomNPCs JavaScript (JS) scripts that have been planned, implemented, or delayed on the Gramados server. These scripts add dynamic in-game mechanics, from job systems to crime and law enforcement, enhancing the overall experience.

## **1. Delayed Scripts**

### **Lumberjack Job Rework**  
This rework has been delayed due to the complexity and workload involved. While significant progress has been made, the system became overwhelming, leading to burnout. It will be revisited at a later time.  
[Script](https://github.com/Legends-of-Gramdatis/gramados-v2/blob/main/world/customnpcs/scripts/ecmascript/Gramados-Custom-NPCs-scripts/tree_generator.js)

### **Smartphone Script**  
Development on the smartphone feature has been postponed as it was intended to support another system that cannot progress until an MTS (Minecraft Transport Simulator) update is released. The script will be revisited when it’s needed for future features.  
[Script](https://github.com/Legends-of-Gramdatis/gramados-v2/blob/main/world/customnpcs/scripts/ecmascript/Gramados-Custom-NPCs-scripts/player_smartphone_script.js)

---

## **2. Currently Impossible to Complete**

### **Truck Delivery Jobs**  
The trucking system was designed to integrate with MTS vehicles and modify their NBT data for dynamic deliveries. Unfortunately, due to the way MTS entities handle NBT, modifying the data does not result in updates to the vehicle. This limitation makes the script unworkable in its current form.  
[Main Script](https://github.com/Legends-of-Gramdatis/gramados-v2/blob/main/world/customnpcs/scripts/ecmascript/Gramados-Custom-NPCs-scripts/truck_delivery_quests.js)  
[Point Generator Script](https://github.com/Legends-of-Gramdatis/gramados-v2/blob/main/world/customnpcs/scripts/ecmascript/Gramados-Custom-NPCs-scripts/truck_delivery_point_generator.js)

### **Vault Drawer Filling**  
To create more immersive bank heist experiences, this script aimed to randomly fill vault drawers with valuables like gold and money. However, similar to MTS vehicles, the NBT of drawers cannot be updated as intended. Since this issue seems unsolvable, the current system will likely be replaced with an alternative.  
[Script](https://github.com/Legends-of-Gramdatis/gramados-v2/blob/main/world/customnpcs/scripts/ecmascript/Gramados-Custom-NPCs-scripts/drawer_filler_vault.js)

---

## **3. Successfully Implemented Scripts**

Despite challenges, several features have been successfully developed and integrated into the game:

### **Random Police Arrests for Criminal Players**  
Players who choose the path of crime will face random police or military (SPO) interventions based on their criminal status. Low-level thieves may encounter only two police officers, while highly notorious criminals could face an entire SWAT team. This script dynamically scales based on a player’s criminal record.  
[Within Main Script](https://github.com/Legends-of-Gramdatis/gramados-v2/blob/main/world/customnpcs/scripts/ecmascript/CustomServerTools.js)

### **Stock Exchange Wholesale System**  
The stock market wholesale system is now fully implemented and operational across the server. This system allows players to engage in bulk selling, further enhancing the server's economy.  
[Wholesale NPC Script](https://github.com/Legends-of-Gramdatis/gramados-v2/blob/main/world/customnpcs/scripts/ecmascript/Gramados-Custom-NPCs-scripts/stock_exchange_delivery_npc.js)  
[Wold Script](https://github.com/Legends-of-Gramdatis/gramados-v2/blob/main/world/customnpcs/scripts/ecmascript/Gramados-Custom-NPCs-scripts/stock_exchange_world.js)  

### **Wine Aging Shelves**  
Available in Allenis, this script allows items such as wine bottles to age on specialized shelves. The script is highly configurable and will soon be adapted for use in Monsalac Island for cheese aging, expanding its role in other industries.  
[Script](https://github.com/Legends-of-Gramdatis/gramados-v2/blob/main/world/customnpcs/scripts/ecmascript/Gramados-Custom-NPCs-scripts/wine_aging_shelf.js)

### **Gramados Bank Vault Key**  
This mini-script adds an RP feature to the Gramados Bank, where players use a key to unlock the vault in a more immersive and realistic way.  
[Script](https://github.com/Legends-of-Gramdatis/gramados-v2/blob/main/world/customnpcs/scripts/ecmascript/Gramados-Custom-NPCs-scripts/open_gramados_bank_gate.js)

### **URL Updater**  
A micro script designed to update the URLs of NPC skins across the server. After switching the server to HTTPS, most self-hosted skins broke, and this script resolves that by updating all relevant URLs.  
[Script](https://github.com/Legends-of-Gramdatis/gramados-v2/blob/main/world/customnpcs/scripts/ecmascript/Gramados-Custom-NPCs-scripts/url_updater.js)

---

## **4. Updated Scripts**

In addition to new scripts, several existing ones have been enhanced:

### **Teleportation Fee**  
Players are now required to pay a fee when teleporting to their home. This adds a layer of realism and resource management to the teleportation system.  
[Within Main Script](https://github.com/Legends-of-Gramdatis/gramados-v2/blob/main/world/customnpcs/scripts/ecmascript/CustomServerTools.js)

### **Sethome Buff**  
Previously, players could set their home location anywhere, including inside secure regions like bank vaults or other players’ homes. The updated script restricts this ability to regions that players either own or are trusted in, improving security and fairness.  
[Within Main Script](https://github.com/Legends-of-Gramdatis/gramados-v2/blob/main/world/customnpcs/scripts/ecmascript/CustomServerTools.js)