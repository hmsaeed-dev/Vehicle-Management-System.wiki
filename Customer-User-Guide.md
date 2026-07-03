# Customer User Guide

Once authenticated as a customer, the console switches to the **Customer Dashboard**. Below are the step-by-step instructions for primary consumer tasks.

### A. Creating an Account
1. From the **Main Menu**, select **Option 1**.
2. At the prompt `Full Name (Min 3 characters)`, enter your name (Letters and spaces only).
3. Enter a unique **Login Username** (e.g., `customer_demo`).
4. Enter your CNIC number in the format `XXXXX-XXXXXXX-X`.
5. Type a secure password and press `Enter`.
6. The system will display a confirmation showing your automatically assigned numeric **Account ID** (e.g., `2001`).

### B. Searching & Filtering Vehicles
1. Select **Option 1** from your dashboard.
2. Choose your search mode:
   * **Option 1** to browse the entire fleet.
   * **Option 2** to filter by category (`1. Economy`, `2. Luxury`, `3. SUV`, or `4. Van / Bus`).
3. The system will output a clean data table showing Vehicle ID, Model, Passenger Capacity, Rental Rate, and Status.

### C. Renting a Vehicle
1. Select **Option 2** from your dashboard.
2. Provide the numeric **Vehicle ID** of an `Available` vehicle (e.g., `3001`).
3. Enter the **Rental Start Date** in `DD-MM-YYYY` format.
4. Input the number of rental days (between `1` and `365`).
5. Review the **Estimated Rental Quote** (showing base cost, applied dynamic long-term discounts, and final price).
6. Enter `Y` to finalize or `N` to cancel.

### D. Returning a Vehicle & Finalizing Bill
1. Select **Option 3** from your dashboard.
2. Enter the numeric **Vehicle ID** of your active rental.
3. Enter the **Return Date** in `DD-MM-YYYY` format.
4. Specify current **Fuel Level**, **Odometer/Mileage**, and type exactly `Good`, `Fair`, or `Poor` (case-sensitive) for the vehicle condition.
5. Review the calculated final bill (including any damage penalties based on the condition matrix) and press `Y` to process payment. The vehicle status resets to `Available`.

### E. Using the Trip Planner Engine
1. Select **Option 4** from your dashboard.
2. Input your **Starting Point**, **Destination**, **Distance in km**, **Maximum Budget (Rs.)**, and **Passenger Count**.
3. The engine instantly filters the active fleet and displays matching recommendations sorted optimally by daily rate.