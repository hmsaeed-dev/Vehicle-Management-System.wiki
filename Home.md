# Vehicle Management System (VMS)

Welcome to the official documentation for the **Vehicle Management System (VMS)**. 

The VMS is a high-performance, console-based C++ application designed to orchestrate vehicle rental and sales operations. By utilizing core Object-Oriented Programming (OOP) principles, the system implements a dual-role access control structure that allows both customers and administrators to interact securely with a shared virtual vehicle fleet.

### Core System Features
* **Dual-Role Authentication:** Dedicated dashboards and session handlers for Admins (IDs starting from `1001`) and Customers (IDs starting from `2001`).
* **Fleet Inventory Management:** Real-time tracking of vehicle statuses (`Available`, `Rented`, `Sold`) and technical specifications using numeric IDs.
* **Automated Rental Module:** Automatic calculation of rental rates, planned duration tracking, and pre-rental price estimation.
* **Dynamic Rental Discounts:** Integrated discount tiers for long-term rentals:
  * **10% Discount** for rentals lasting 4 to 7 days.
  * **20% Discount** for rentals lasting 8 days or more.
* **Post-Rental Inspection & Billing:** Automated damage fee assessment during returns based on condition reports:
  * **Good:** Rs. 0 damage fee.
  * **Fair:** Damage fee equal to **50%** of the vehicle's daily rate.
  * **Poor:** Damage fee equal to **200%** of the vehicle's daily rate.
* **Trip Planner Engine:** Suggests vehicles matching target budget, passenger requirements, and distance.
* **Persistent File Storage:** Seamless preservation of fleet records, transaction histories, user credentials, and inspection reports using local flat files.
