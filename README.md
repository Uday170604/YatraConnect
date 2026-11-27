# Sleeper Bus Ticket Booking System 🚌 (YatraConnect)

A production-grade Django booking platform for intercity sleeper bus travel, featuring real-time berth selection, meal integration, race-condition safe concurrency control, and AI-powered booking predictions.

---

## 🔄 Process Flow

```mermaid
flowchart LR
    A[Customer searches route] --> B[View live seat map]
    B --> C[Select seat + meal add-ons]
    C --> D{Seat still available?}
    D -- No --> B
    D -- Yes --> E[Atomic transaction locks seat]
    E --> F[Passenger details + validation]
    F --> G[Booking confirmed]
    G --> H[Confirmation shown to customer]
    G --> I[Admin dashboard updated]
```

---

## 📐 Interactive Standalone Visualizations

Explore the interactive animated diagrams directly in your browser with dark/light theme toggle and live motion:

- 🌐 **[Live Process Flow Interactive Workflow](https://htmlpreview.github.io/?https://github.com/Uday170604/YatraConnect/blob/main/visualizations/process_flow.html)**
- 🌐 **[System Architecture Interactive Diagram](https://htmlpreview.github.io/?https://github.com/Uday170604/YatraConnect/blob/main/visualizations/architecture.html)**
- 🌐 **[Database Schema Interactive ERD](https://htmlpreview.github.io/?https://github.com/Uday170604/YatraConnect/blob/main/visualizations/database_schema.html)**

*(You can also open the HTML files locally in any browser directly from the `visualizations/` directory).*

---

## 🚌 Deck Configuration & Berth Matrix

The system models a dual-deck luxury sleeper bus layout (30 total berths: 15 Lower + 15 Upper):

```
+-------------------------------------------------------------+
|                      DRIVER CABIN / FRONT                   |
+-------------------------------------------------------------+
|  LOWER DECK (L1 - L15)           |  UPPER DECK (U1 - U15)   |
|  Single Window | Double Berth    |  Single Window | Double  |
|  --------------+---------------  |  --------------+-------  |
|  [ L1  ]       | [ L2  ] [ L3  ] |  [ U1  ]       | [ U2  ] |
|  [ L4  ]       | [ L5  ] [ L6  ] |  [ U4  ]       | [ U5  ] |
|  [ L7  ]   A   | [ L8  ] [ L9  ] |  [ U7  ]   A   | [ U8  ] |
|  [ L10 ]   I   | [ L11 ] [ L12 ] |  [ U10 ]   I   | [ U11 ] |
|  [ L13 ]   S   | [ L14 ] [ L15 ] |  [ U13 ]   S   | [ U14 ] |
|            L                     |            L             |
|            E                     |            E             |
+-------------------------------------------------------------+
```

---

## 🎯 Problem Statement & Requirements

Sleeper bus operators and small travel agencies commonly rely on manual seat charts and phone-based bookings, leading to double-booking, zero traceability for customer disputes, and no visibility into occupancy for admins. YatraConnect digitizes this process end-to-end.

**Stakeholders identified:**
- **Customers**: View live seat availability, select specific berths, add meal preferences, choose intermediate drop-off points, and get verifiable PNR tickets.
- **Bus Operators / Admins**: Manage routes, buses, stops, seat inventory, and view booking activity without conflicts.

**Functional requirements & technical implementation:**
| Requirement | Why it matters | How it's addressed |
|---|---|---|
| Prevent double-booking | Two users selecting the same berth concurrently causes severe operational conflicts | Atomic transactions + `select_for_update()` row-level locks |
| Traceable booking reference | Critical for dispute resolution and passenger verification | Unique auto-generated 6-digit PNR record per confirmed booking |
| Intermediate drop-off points | Buses travel multi-city routes with varying stop fares | `BusStop` model with custom fare overrides per station |
| Visual seat selection | Passengers require precise berth selection (Lower vs Upper deck) | Interactive 30-seat grid map (L1–L15 / U1–U15) |
| Predictive insight | Operators want early demand signals for yield management | Rule-based heuristic scoring (meal choice, party size, date) |

---

## ✨ Features

1. **Backend REST API**: Complete RESTful endpoints built with **Django REST Framework** (`BusViewSet`, `SeatViewSet`, `MealViewSet`, `BookingViewSet`).
2. **Visual Seat Selection**: Interactive Lower/Upper sleeper map with immediate booked/available states.
3. **Smart Prediction Logic**: AI intent algorithm predicting booking confirmation probability.
4. **Concurrency Safety**: Strict atomic transactions and row locks preventing race conditions under high concurrent traffic.
5. **Dynamic Station Pricing & Add-ons**: Intermediate station fare overrides and meal add-ons (Veg/Snacks).

---

## 🧪 Test Cases

### Functional Tests
- [x] **Seat Booking Flow**: User selects seat -> Fills Passenger Details -> Booking Creation Success.
- [x] **API Validation**: Rejects invalid phone numbers (non-10 digits) and names (special characters).
- [x] **Race Condition Check**: Concurrent requests for the same seat result in exactly one success and one rejection.

### Edge Cases
- [x] **Zero Availability**: System gracefully handles full bus scenarios.
- [x] **Data Integrity**: Checks ensuring Seat status updates strictly match Booking records.

---

## 🛠️ Setup Instructions

### 1. Clone & Setup Repository
```bash
git clone <repository-url>
cd YatraConnect-main
```

### 2. Install Dependencies
```bash
pip install django djangorestframework
```

### 3. Initialize Database
```bash
python manage.py migrate
python manage.py shell -c "import populate_db; populate_db.run()"
```

### 4. Run Application
```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000/` in your browser.
