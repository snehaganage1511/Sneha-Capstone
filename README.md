# Sneha-Capstone
an Inventory that displays information and stores ids
# Hybrid Inventory Manager — Indian Edition 🇮🇳

A console-based inventory management system with a **C backend** (binary file storage)
and a **C++ frontend** (STL, classes, interactive menu).  
All prices are stored and displayed in **Indian Rupees (Rs. / INR)**.

---

## Project Structure

```
hybrid_inventory/
├── include/
│   ├── inventory.h          # Shared C struct + extern "C" API
│   └── InventoryManager.h   # C++ class declaration
├── src/
│   ├── inventory.c          # C backend: fread/fwrite/fseek binary I/O
│   ├── InventoryManager.cpp # C++ class: STL vector + sort, input helpers
│   └── main.cpp             # Console menu driver
├── Makefile
└── README.md
```

---

## Build Instructions

### Prerequisites
| Tool | Minimum version |
|------|----------------|
| GCC  | 7+             |
| G++  | 7+             |
| Make | 3.8+           |

On Ubuntu / Debian:
```bash
sudo apt-get update && sudo apt-get install -y build-essential
```

### Build
```bash
cd hybrid_inventory
make
```

### Run
```bash
./inventory_manager
```

### Rebuild from scratch
```bash
make rebuild
```

### Clean build artefacts
```bash
make clean   # also removes inventory.dat (data file)
```

---

## Features

| # | Feature | Details |
|---|---------|---------|
| 1 | **Add Item** | Unique ID enforced; duplicate IDs rejected |
| 2 | **View Item** | Look up any active item by ID |
| 3 | **Update Item** | Edit name, quantity, price in-place |
| 4 | **Delete Item** | Soft-delete (item hidden, not erased) |
| 5 | **List by ID** | Table view sorted by ID (STL sort) |
| 6 | **List by Name** | Table view sorted A→Z by name (STL sort) |
| 7 | **Persistence** | Data saved in `inventory.dat` (binary) across restarts |

### Input validation
- ID must be a **positive integer**
- Quantity must be **0 or greater**
- Price (INR) must be **0 or greater**
- Name must be **non-empty** and ≤ 39 characters

---

## Data Storage

Items are stored in `inventory.dat` as fixed-size binary records (`sizeof(Item)` bytes each).
`fseek` is used for O(1) access to any record.  
Deleted records have `is_deleted = 1` and are skipped in all view/list operations.

```c
typedef struct {
    int   id;           // Unique item ID
    char  name[40];     // Item name
    int   quantity;     // Stock count
    float price;        // Price in INR (Rs.)
    int   is_deleted;   // 0 = active, 1 = soft-deleted
} Item;
```

---

## Test Cases

**Test 1 — Persistence across restarts**
- Added items: Basmati Rice (ID 1, Rs. 120.00, qty 50), Tata Salt (ID 2, Rs. 25.00, qty 200), Amul Butter (ID 3, Rs. 58.00, qty 80)
- Exited the program, ran it again, chose "List All"
- ✅ All 3 items appeared correctly with correct prices in Rs.

**Test 2 — Duplicate ID rejection**
- Added item with ID 1 (already exists)
- ✅ Program displayed `[Error] Could not add item. ID may already exist.` and did not duplicate

**Test 3 — Update persists after restart**
- Updated Basmati Rice (ID 1) quantity from 50 → 35 and price from Rs. 120.00 → Rs. 135.00
- Exited and restarted; chose "View Item" → ID 1
- ✅ Showed updated quantity 35 and price Rs. 135.00

**Test 4 — Soft-delete hides item**
- Deleted Tata Salt (ID 2) with confirmation
- Chose "List All" — only IDs 1 and 3 appeared
- Chose "View Item" → ID 2
- ✅ Displayed `[Error] Item not found or has been deleted.` — item invisible but file record preserved

**Test 5 — Input validation**
- Attempted: negative ID (-5), negative price (-10), empty name (just spaces), negative quantity (-3)
- ✅ Each case showed a clear error message and re-prompted without crashing

---

## Architecture

```
main.cpp (C++)
    │
    └── InventoryManager (C++ class)
            │  std::vector<Item>   ← STL element #1
            │  std::sort(...)      ← STL element #2
            │
            └── C Backend (extern "C")
                    add_item / get_item / update_item
                    delete_item / list_items
                          │
                          └── inventory.dat (binary file)
                               fread / fwrite / fseek
```

---

*Developed as Capstone Project — Hybrid C/C++ Inventory Manager (Indian Edition)*  
*Currency: Indian Rupee (Rs. / INR)*
