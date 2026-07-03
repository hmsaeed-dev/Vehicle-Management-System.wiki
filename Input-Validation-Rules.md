# Input Specifications & Troubleshooting

To safeguard the terminal environment from console stream errors or buffer corruptions, the application utilizes an internal `InputHandler` namespace and `Validator` class to enforce rigid formatting constraints.

### 🛡️ Core Validation Reference

| Input Field | Expected Format / Constraint | Example (Valid) | Example (Invalid) |
| :--- | :--- | :--- | :--- |
| **CNIC** | Exactly 15 characters: 5 digits, hyphen, 7 digits, hyphen, 1 digit. | `35201-1234567-1` | `3520112345671` (Missing hyphens) |
| **Dates** | `DD-MM-YYYY` format. Year restricted between `2000` and `2100`. | `28-06-2026` | `28-06-1999` (Out of bounds) |
| **Names / Cities** | Alphabetic characters and spaces only. Cannot be empty. | `Muhammad Saeed` | `Ali123` (Contains numerical data) |
| **Decimals (Floats)** | Standard float digits. No textual suffixes allowed. | `150.75` | `150km` or `150,75` |
| **IDs (Vehicle/User)**| Pure numeric string tracking tags. No alphanumeric prefixes. | `3001` | `E101` (Contains characters) |
| **Vehicle Condition**| Case-sensitive classification. | `Good` | `good` (Failed casing check) |

> [!IMPORTANT]
> **Canceling Prompts:** You can type **Z** or **z** at almost any console input prompt to abort the current operation and step back safely to the previous menu screen.

---

### ❓ Troubleshooting FAQ

#### Q: Why does the compiler say `g++: error: Source/*.cpp: No such file or directory`?
* **Reason:** Your terminal session isn't located inside the directory containing the actual code folders.
* **Solution:** Verify your workspace structure. Ensure your terminal path reads precisely to the root folder hosting the `Source/` folder before initializing build routines.

#### Q: I typed a valid numeric option but the screen threw an `[ERROR]` message.
* **Reason:** The application uses robust stream parsing. Appending extra blank spaces, commas, or unexpected characters into a numeric prompt triggers a stream mismatch warning.
* **Solution:** Enter only raw, standalone integer digits (e.g., `2`) without structural formatting symbols.

#### Q: Where are system records persistently saved?
All database data streams map directly into text layouts located inside the `Data/` directory:
* `Data/Vehicle.txt` (Fleet listings, pricing matrices, and tracking tags)
* `Data/Users.txt` (Secured storage for Admin and Customer credential profiles)
* `Data/Transactions.txt` (Archived logs covering active rentals and sales)
* `Data/Inspections.txt` (Historical maintenance logs generated upon vehicle return checks)

> [!WARNING]
> Do not edit text documents manually. They utilize pipe-delimited (`|`) record structures, and manual configuration errors will break the system's runtime parsing algorithms.