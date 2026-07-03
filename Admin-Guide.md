# Admin Control Panel Guide

Authenticated administrators (IDs starting with `1001`) have root access to modify inventory, audit transaction sheets, and process back-end fleet updates.

### A. Adding & Removing Vehicles
* **To Add:** Select **Option 1**. Interactively provide the Category, Model Name, Passenger Capacity, Purchase Cost, and initial Base Rental Rate. The system assigns a sequential numeric ID.
* **To Remove:** Select **Option 2** and enter the target **Vehicle ID** to purge it permanently from active tracking.

### B. Fleet Sales Module (Selling Inventory)
1. Select **Option 4** (Sale / Purchase Module) and choose **Option 1** (Sell Vehicle).
2. Input the numeric **Vehicle ID** (must be currently marked as `Available`).
3. Input the buying **Customer ID** (e.g., `2001`).
4. Provide the final sale price and the transaction date (`DD-MM-YYYY`).
5. Confirm by entering `Y`. The vehicle status will lock permanently as `Sold`.

### C. Supplier Restock Module (Purchasing Inventory)
1. Select **Option 4** and choose **Option 2** (Purchase Vehicle).
2. Enter the **Supplier Name** and category marker (`E` for Economy, `L` for Luxury, `S` for SUV, `V` for Van/Bus).
3. Set your custom numeric **New Vehicle ID**, then fill out its technical specifications.
4. Confirm details with `Y` to deploy it as `Available` within the fleet inventory.

### D. System Auditing
* **Option 5 (Full Fleet & User Records):** Pulls up complete system configurations, listing all active user indices alongside the current fleet list.
* **Option 6 (View Transaction History):** Pulls up an unedited log of all processed sales, returns, and acquisitions recorded during the system lifecycle.