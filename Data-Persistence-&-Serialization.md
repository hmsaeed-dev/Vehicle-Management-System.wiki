# 💾 Data Persistence & Flat-File Serialization

This document details the persistent storage engine, serialization protocols, and record schemas used by the **Vehicle Management System (VMS)**.

---

## 1. Storage Architecture Overview

VMS implements a zero-dependency, serverless flat-file persistence layer located in the [`Data/`](../tree/main/Data) directory. 

By eliminating external database dependencies (such as MySQL or SQLite), the application remains 100% portable:
* Preserves state across application restarts with zero external setup.
* Uses human-readable, pipe-delimited (`|`) format for instant verification and debugging.
* Enforces in-memory caching during runtime, synchronizing back to disk upon state transitions.

```text
Data/
├── Vehicle.txt       # Master fleet inventory and availability statuses
├── Users.txt         # Credentials, role flags, and CNIC mappings
├── Transactions.txt  # Chronological rental and sale contracts
└── Inspections.txt   # Mechanical evaluation checklists generated upon return
```

---

## 2. File Schemas & Record Formats

### A. Fleet Inventory (`Data/Vehicle.txt`)
Each line represents a registered vehicle. The first field determines the derived class instantiation:

```text
ID|Category|Make|Model|DailyRate|Status|SubtypeSpecificField
```

* **Example Records:**
  ```text
  3001|Economy|Suzuki|Alto|3500|Available|22.0
  4001|Luxury|Audi|A6 Prestige|55000|Available|1
  5001|SUV|Toyota|Fortuner|22000|Rented|7
  6001|Van|Toyota|Hiace Grand|18000|Available|14
  ```

* **Field Specifications:**
  * `ID` *(Integer)*: Partitioned range (`3000-3999` Economy, `4000-4999` Luxury, `5000-5999` SUV, `6000-6999` Van).
  * `Status` *(String)*: `Available`, `Rented`, `Sold`, or `Maintenance`.
  * `SubtypeSpecificField`:
    * *Economy:* Fuel efficiency in km/L (e.g., `22.0`).
    * *Luxury:* Chauffeur flag (`1` for included, `0` for self-drive).
    * *SUV:* Seating capacity integer (e.g., `7`).
    * *Van:* Passenger volume/seats (e.g., `14`).

---

### B. User Registry (`Data/Users.txt`)
Stores authentication credentials and role flags:

```text
UserID|Username|PasswordHash|CNIC|Role
```

* **Example Records:**
  ```text
  1001|admin_saeed|admin123|37405-1234567-1|Admin
  2001|faraz_builder|secretPass|37405-9876543-9|Customer
  ```

* **Access Control Partitioning:**
  * `UserID >= 1000 && UserID < 2000`: System Administrator privileges.
  * `UserID >= 2000`: Consumer Customer account.

---

### C. Financial Transactions (`Data/Transactions.txt`)
Maintains an immutable chronological audit trail of all transactions:

```text
TxID|Type|UserID|VehicleID|Days|BaseAmount|Discount|FinalAmount|Date
```

* **Example Records:**
  ```text
  9001|RENTAL|2001|5001|5|110000|11000|99000|2026-10-20
  9002|SALE|2002|3002|0|1850000|0|1850000|2026-10-22
  ```

---

### D. Return Inspections (`Data/Inspections.txt`)
Generated when a customer returns a leased vehicle:

```text
InspectionID|VehicleID|CustomerID|ReturnDate|Odometer|FuelLevel|Condition|PenaltyFee
```

* **Example Record:**
  ```text
  8001|5001|2001|2026-10-25|45200|Full|Good|0
  8002|3001|2003|2026-10-24|12800|Half|Fair|1750
  ```

---

## 3. Serialization Engine (`FileHandler.cpp`)

On startup, `FileHandler::loadVehicles()` reads `Data/Vehicle.txt` line by line:
1. Splits strings using `std::stringstream` delimited by `'|'`.
2. Inspects `Category` and dynamically allocates the matching polymorphic subclass:
   ```cpp
   if (category == "Economy") {
       fleet.push_back(new Economy(id, make, model, rate, status, std::stod(extraField)));
   } else if (category == "Luxury") {
       fleet.push_back(new Luxury(id, make, model, rate, status, extraField == "1"));
   }
   ```
3. Handles malformed lines gracefully by logging a warning to `cerr` rather than aborting the process.
