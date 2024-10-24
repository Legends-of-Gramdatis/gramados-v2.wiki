# **CustomNPCsJS Scripts**

This page provides an overview of the various CustomNPCs JavaScript (JS) scripts that have been planned, implemented, or delayed on the Gramados server. These scripts add dynamic in-game mechanics, from job systems to crime and law enforcement, enhancing the overall experience.

## **1. Delayed Scripts**

### **Lumberjack Job Rework**  
This rework has been delayed due to the complexity and workload involved. While significant progress has been made, the system became overwhelming, leading to burnout. It will be revisited at a later time.
[Script](https://github.com/Legends-of-Gramdatis/gramados-v2/blob/main/world/customnpcs/scripts/ecmascript/Gramados-Custom-NPCs-scripts/tree_generator.js)

### **Smartphone Script**  
Development on the smartphone feature has been postponed as it was intended to support another system that cannot progress until an MTS (Minecraft Transport Simulator) update is released. The script will be revisited when it’s needed for future features.

---

## **2. Currently Impossible to Complete**

### **Truck Delivery Jobs**  
The trucking system was designed to integrate with MTS vehicles and modify their NBT data for dynamic deliveries. Unfortunately, due to the way MTS entities handle NBT, modifying the data does not result in updates to the vehicle. This limitation makes the script unworkable in its current form.

### **Vault Drawer Filling**  
To create more immersive bank heist experiences, this script aimed to randomly fill vault drawers with valuables like gold and money. However, similar to MTS vehicles, the NBT of drawers cannot be updated as intended. Since this issue seems unsolvable, the current system will likely be replaced with an alternative.

---

## **3. Successfully Implemented Scripts**

Despite challenges, several features have been successfully developed and integrated into the game:

### **Random Police Arrests for Criminal Players**  
Players who choose the path of crime will face random police or military (SPO) interventions based on their criminal status. Low-level thieves may encounter only two police officers, while highly notorious criminals could face an entire SWAT team. This script dynamically scales based on a player’s criminal record.

### **Stock Exchange Wholesale System**  
The stock market wholesale system is now fully implemented and operational across the server. This system allows players to engage in bulk buying and selling, further enhancing the server's economy.

### **Wine Aging Shelves**  
Available in Allenis, this script allows items such as wine bottles to age on specialized shelves. The script is highly configurable and will soon be adapted for use in Monsalac Island for cheese aging, expanding its role in other industries.

### **Gramados Bank Vault Key**  
This mini-script adds an RP feature to the Gramados Bank, where players use a key to unlock the vault in a more immersive and realistic way.

### **URL Updater**  
A micro script designed to update the URLs of NPC skins across the server. After switching the server to HTTPS, most self-hosted skins broke, and this script resolves that by updating all relevant URLs.

---

## **4. Updated Scripts**

In addition to new scripts, several existing ones have been enhanced:

### **Teleportation Fee**  
Players are now required to pay a fee when teleporting to their home. This adds a layer of realism and resource management to the teleportation system.

### **Sethome Buff**  
Previously, players could set their home location anywhere, including inside secure regions like bank vaults or other players’ homes. The updated script restricts this ability to regions that players either own or are trusted in, improving security and fairness.