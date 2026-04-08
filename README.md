# 🚗 Parking Management System

## 📌 Description

I own a parking lot that has multiple parking slots for different types of vehicles. Each parking entry is given a ticket number starting at **0001** and increasing but not reusable.

I want to create an automated parking management system that allows me to manage **parking slots, vehicles, and parking tickets**.

When a vehicle enters the parking lot, I want to assign a slot and generate a parking ticket with entry time.

---

## 🔁 Parking Process

The parking process includes:

- Checking the availability of parking slots  
- Documenting the ticket number  
- Checking if the vehicle already exists in the system (**should not have an active ticket**)  
- Allocating a parking slot to the vehicle based on vehicle type before actually creating the ticket  
- Creating the parking ticket with entry time and assigned slot  

---

## 🗂️ Collections Required

### 1. Vehicle Schema

- `vehicleNumber` (unique)  
- `vehicleType`: enum (`bike`, `car`, `truck`)  

---

### 2. ParkingSlot Schema

- `slotNumber` (unique)  
- `slotType`: enum (`bike`, `car`, `truck`)  
- `isOccupied` (default: `false`)  

---

### 3. ParkingTicket Schema

- `ticketNumber`: incremental & unique starting from **0001** (mongoose pre hooks)  
- `vehicleNumber` (reference)  
- `slotNumber` (reference)  
- `entryTime`  
- `exitTime`  
- `amount`  
- `isActive` (default: `true`)  

---

## ⚙️ Functionality Flow

### 1. Parking Slot APIs

- Create parking slots  
- Read parking slots  

---

### 2. Vehicle Handling

- Create vehicle entry  
- Or validate existing vehicle  

---

### 3. Create Parking Ticket

- Assign slot based on matching:
  - `vehicleType == slotType`  

- Choose slot with:
  - Lowest `slotNumber` (nearest slot)  

- If no slot available → **cannot create ticket**  

#### Constraints:

- A slot can have only one vehicle at a time  
- A vehicle cannot have multiple active tickets  

---

### 4. Vehicle Exit API

- Mark `exitTime`  

- Calculate amount based on vehicle type:

  **Bike:**
  - First hour → 10  
  - Every additional hour → 5  

  **Car:**
  - First hour → 20  
  - Every additional hour → 10  

  **Truck:**
  - First hour → 30  
  - Every additional hour → 15  

- ⚠️ **Important:**
  - Any partial hour should be rounded up to the next full hour  

- Set `isActive = false`  

- Mark slot as free (`isOccupied = false`)  

---

### 5. Validation Requirements

- Proper validation must be implemented for all **create and update APIs**  

- Validation should include:
  - Required fields must be present  
  - Enum values must be valid (`bike`, `car`, `truck`)  
  - Unique constraints must be respected  
  - Invalid or malformed data should be rejected  

- APIs should return appropriate error messages for validation failures  

---

## 📏 Constraints

- Slot assignment must always pick the **lowest available slotNumber**  
- A slot cannot be assigned if already occupied  
- A vehicle cannot enter if it already has an active ticket  

- Ticket numbers must be:
  - Unique  
  - Incremental  
  - Non-reusable  

---

## 🔐 Good to Have

- All the requests should be authenticated via token:
  - Pass the token in headers  
  - Store the token in constants  
  - Use it in route middleware  

- Proper logging  
- Minimal UI  

---

## ⏳ Time Stretch (Optional)

- Unit tests  
