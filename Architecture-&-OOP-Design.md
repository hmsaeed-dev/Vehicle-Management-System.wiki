# 📐 Architecture & OOP Class Design

This document details the object-oriented architecture, polymorphic class hierarchies, dynamic dispatch, and memory management strategies in the **Vehicle Management System (VMS)**.

---

## 1. Core Architectural Pillars

VMS is structured around classical C++17 object-oriented design principles:
* **True Runtime Polymorphism:** Operations on fleet vehicles execute via abstract base class pointers (`Vehicle*`), resolving derived implementations through virtual method tables (`vtable`).
* **Strict Memory Encapsulation:** Private data members with protected accessors and public interface methods.
* **Separation of Concerns:** Business logic (`Transaction`), user authentication (`User`), UI navigation (`MenuHandler`), data serialization (`FileHandler`), and validation (`Validator`) are isolated into dedicated compilation units.

---

## 2. Polymorphic Class Hierarchy

```mermaid
classDiagram
    direction TB

    %% Abstract Base Classes
    class Vehicle {
        <<Abstract>>
        #int vehicleID
        #string make
        #string model
        #double rentalRate
        #VehicleStatus status
        +calculateCost(int days)* double
        +serialize()* string
        +deserialize(string data)* void
        +virtual ~Vehicle()
    }

    class User {
        <<Abstract>>
        #int userID
        #string username
        #string passwordHash
        #string cnic
        +showMenu()* void
        +virtual ~User()
    }

    class Transaction {
        <<Abstract>>
        #int transactionID
        #Vehicle* vehicle
        #Customer* customer
        +calculateTotal()* double
        +virtual ~Transaction()
    }

    %% Derived Vehicle Subtypes
    class Economy {
        -double fuelEfficiency
        +calculateCost(int days) double
    }
    class Luxury {
        -bool chauffeurIncluded
        -double luxuryTaxRate
        +calculateCost(int days) double
    }
    class SUV {
        -bool allWheelDrive
        -int seatingCapacity
        +calculateCost(int days) double
    }
    class Van {
        -double cargoVolumeM3
        -double commercialPermitFee
        +calculateCost(int days) double
    }

    Vehicle <|-- Economy
    Vehicle <|-- Luxury
    Vehicle <|-- SUV
    Vehicle <|-- Van

    %% Derived User Roles
    class Admin {
        +addVehicle()
        +removeVehicle()
        +auditFinancials()
    }
    class Customer {
        -vector~int~ rentalHistory
        +browseInventory()
        +rentVehicle()
        +planTrip()
    }

    User <|-- Admin
    User <|-- Customer

    %% Derived Transactions
    class RentalTransaction {
        -int rentalDays
        -double discountRate
        +calculateTotal() double
    }
    class SaleTransaction {
        -double registrationTax
        +calculateTotal() double
    }

    Transaction <|-- RentalTransaction
    Transaction <|-- SaleTransaction
```

---

## 3. Abstract Base Classes & Polymorphism

### The `Vehicle` Base Class
The abstract `Vehicle` class enforces an interface contract for all fleet subclasses:

```cpp
// Include/Vehicle.h
class Vehicle {
protected:
    int vehicleID;
    std::string make;
    std::string model;
    double baseRentalRate;
    VehicleStatus status;

public:
    Vehicle(int id, std::string m, std::string mod, double rate, VehicleStatus s);
    
    // Pure virtual method: forces each vehicle subtype to calculate pricing rules
    virtual double calculateCost(int days) const = 0;
    
    // Virtual destructor: critical for safe polymorphic deletion
    virtual ~Vehicle() = default;
};
```

### Specialized Cost Derivation
* **`Economy::calculateCost(days)`**: Direct linear rate calculation with fuel-efficiency metrics.
* **`Luxury::calculateCost(days)`**: Incorporates luxury excise tax rates and optional chauffeur overheads.
* **`SUV::calculateCost(days)`**: Scales cost relative to passenger capacity and 4WD drive-train availability.
* **`Van::calculateCost(days)`**: Incorporates cargo volume load factors and municipal commercial transit fees.

---

## 4. Object Lifetime & Memory Safety

### Preventing Object Slicing
To prevent the C++ object slicing problem (where derived subclass state is truncated when stored by value), the fleet array is managed through standard pointers:

```cpp
std::vector<Vehicle*> fleetInventory;
```

When iterating over the fleet, dynamic dispatch routes each call to the appropriate subclass implementation:

```cpp
for (const auto* v : fleetInventory) {
    std::cout << v->getModel() << ": Rs. " << v->calculateCost(requestedDays) << "\n";
}
```

### Virtual Destructors
Every abstract base class (`Vehicle`, `User`, `Transaction`) declares a `virtual ~Class() = default;`. This guarantees that when a derived object is deleted through a base pointer:
```cpp
Vehicle* v = new Luxury(...);
delete v; // Correctly calls Luxury::~Luxury() followed by Vehicle::~Vehicle()
```
Destruction cascades cleanly through the inheritance hierarchy, preventing heap memory leaks.
