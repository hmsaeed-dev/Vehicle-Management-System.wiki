# 👥 Customer Dashboard & User Guide

Once authenticated as a customer (User IDs `2001+`), the console switches to the **Customer Dashboard**. This guide covers consumer interactions, booking workflows, and trip recommendation algorithms.

---

### A. Creating an Account
1. From the **Main Menu**, select **Option 1 (Register New Account)**.
2. At the prompt `Full Name`, enter your legal name (minimum 3 characters, alphabetic).
3. Choose a unique **Login Username** (e.g., `faraz_builder`).
4. Enter your CNIC number in standard format (`XXXXX-XXXXXXX-X`).
5. Type a secure password and confirm.
6. The system automatically registers your record in `Data/Users.txt` and assigns a sequential Customer ID (e.g., `2001`).

---

### B. Searching & Browsing the Fleet
1. Select **Option 1 (Browse / Search Vehicles)** from your dashboard.
2. Select your query mode:
   * **Full Fleet:** Outputs a comprehensive table of all vehicles across all categories.
   * **Category Filter:** Filter by specific chassis subtype:
     1. `Economy` (IDs `3000–3999`): City commuters (Alto, Cultus, City, Corolla).
     2. `Luxury` (IDs `4000–4999`): Chauffeur-eligible sedans (Audi A6, BMW 7 Series, Land Cruiser).
     3. `SUV` (IDs `5000–5999`): All-wheel-drive crossovers (Sportage, Tucson, Fortuner).
     4. `Van / Bus` (IDs `6000–6999`): Group logistics (Bolan, Hiace, Coaster).
3. The console formats an ANSI-color data grid showing ID, Model, Seating, Daily Rate, and Live Status (`Available`, `Rented`, `Sold`).

---

### C. Renting a Vehicle & Dynamic Discounts
1. Select **Option 2 (Rent a Vehicle)**.
2. Enter the numeric **Vehicle ID** of any vehicle currently marked `Available`.
3. Input the **Rental Start Date** in `DD-MM-YYYY` format.
4. Input the intended rental duration (between `1` and `365` days).
5. **Dynamic Tiered Discount Evaluation:**
   The financial engine automatically calculates your invoice applying duration rules:
   * **Standard Duration (1–3 days):** Base Rate $\times$ Days.
   * **Medium-Term Tier (4–7 days):** **10% Discount** applied to the cumulative bill.
   * **Long-Term Tier (8+ days):** **20% Discount** applied to the cumulative bill.
6. Review the itemized billing breakdown. Press `Y` to confirm. The vehicle status transitions to `Rented` in memory and is serialized to disk.

---

### D. Vehicle Return & Inspection Fee Calculation
1. Select **Option 3 (Return Vehicle & Settle Invoice)**.
2. Enter the **Vehicle ID** of your active lease.
3. Enter the return date in `DD-MM-YYYY` format.
4. Input mechanical inspection parameters:
   * Current **Odometer Mileage**
   * **Fuel Gauge Level**
   * **Physical Body Condition:** Select `Good`, `Fair`, or `Poor`
5. **Inspection Modifier Engine:**
   * **Good Condition:** Rs. 0 damage surcharge.
   * **Fair Condition:** Additional maintenance surcharge equal to **50%** of the vehicle's daily base rate.
   * **Poor Condition:** Structural damage surcharge equal to **200%** of the vehicle's daily base rate.
6. Confirm payment to finalize the `RentalTransaction` and release the vehicle back to `Available`.

---

### E. The Multi-Criteria Trip Planner Engine
1. Select **Option 4 (Trip Planner Engine)**.
2. Enter your travel parameters:
   * Origin & Destination cities
   * One-way / Round-trip estimated distance in kilometers
   * Maximum total budget in PKR
   * Number of passengers
3. **Filtering Algorithm:** The engine cross-evaluates all available vehicles:
   $$\text{Filter: } \text{Capacity} \ge \text{Passengers} \quad \land \quad \text{Estimated Total Cost} \le \text{Budget}$$
4. Outputs an optimal, budget-ranked recommendation matrix.
