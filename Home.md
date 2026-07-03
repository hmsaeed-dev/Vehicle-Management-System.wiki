# Vehicle Management System (VMS)

Welcome to the official documentation for the **Vehicle Management System (VMS)**. 

The VMS is a high-performance, console-based C++ application designed to orchestrate vehicle rental and sales operations. By utilizing core Object-Oriented Programming (OOP) principles, the system implements a dual-role access control structure that allows both customers and administrators to interact securely with a shared virtual vehicle fleet.

### System Features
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

### OOP Class Architecture

```mermaid
classDiagram
    direction TB

    %% --- CORE HIERARCHIES ---

    class User {
        <<Abstract>>
        -string userID
        -string name
        -string cnic
        +showMenu()*
        +getRole()*
    }

    class Admin {
        +addVehicle()
        +removeVehicle()
        +removeUser()
        +salePurchaseModule()
        +viewAllRecords()
    }

    class Customer {
        -string[] rentalHistory
        +rentVehicle()
        +returnVehicle()
        +viewRentalHistory()
    }

    User <|-- Admin
    User <|-- Customer

    class Vehicle {
        <<Abstract>>
        -string vehicleID
        -string model
        -float rentalRate
        -VehicleStatus status
        +calculateCost(days)*
        +displayInfo()
        +calculateDiscountedCost()
    }

    class Economy
    class Luxury
    class SUV
    class Van

    Vehicle <|-- Economy
    Vehicle <|-- Luxury
    Vehicle <|-- SUV
    Vehicle <|-- Van

    class Transaction {
        <<Abstract>>
        #Vehicle* vehicle
        #Customer* customer
        +finalise()*
    }

    class RentalTransaction {
        -int daysRented
        +calculateBill()
    }

    class SaleTransaction

    Transaction <|-- RentalTransaction
    Transaction <|-- SaleTransaction

    %% --- SYSTEM MANAGERS ---

    class MenuHandler {
        +runMainMenu()
        +handleRegistration()
        +handleLogin()
        +handleSearch()
        +handleTripPlanning()
    }

    class FileHandler {
        +loadVehicles()
        +saveVehicles()
        +loadUsers()
        +saveUsers()
        +appendTransaction()
        +loadTransactionsIntoHistory()
        +saveInspection()
    }

    class InspectionReport {
        -Vehicle* vehicle
        -User* inspector
        +fillReport()
        +getDamageFee()
    }

    class SearchEngine {
        +searchByCategory()
    }

    class TripPlanner {
        +planTrip()
    }

    %% --- RELATIONSHIPS ---

    Transaction o-- Vehicle : "refers to"
    Transaction o-- Customer : "belongs to"
    InspectionReport o-- Vehicle : "inspects"
    InspectionReport o-- User : "inspector"

    MenuHandler --> FileHandler : "persistence"
    MenuHandler --> SearchEngine : "filters"
    MenuHandler --> TripPlanner : "evaluates"
    FileHandler ..> Vehicle : "IO"
    FileHandler ..> User : "IO"

    %% --- ENUMS & UTILITIES ---

    class VehicleStatus {
        <<enumeration>>
        Available
        Rented
        Sold
    }
    Vehicle -- VehicleStatus

    class Validator {
        <<Utility>>
        +isValidID()
        +isValidCNIC()
        +isValidDate()
        +calculateDays()
    }