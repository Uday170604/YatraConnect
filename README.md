# Sleeper Bus Ticket Booking System 🚌 (YatraConnect)

A production-grade Django booking platform for intercity sleeper bus travel, featuring real-time berth selection, meal integration, race-condition safe concurrency control, and AI-powered booking predictions.

---

## 🔄 Process Flow (Live End-to-End Booking)

### High-Level Booking Flow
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

### Detailed Live Transaction Flow
```mermaid
flowchart TD
    subgraph Step1["1. Route & Live Inventory Discovery"]
        A["Passenger visits YatraConnect Portal"] --> B["Select Source, Destination & Travel Date"]
        B --> C["Fetch Live Bus Inventory & Schedule"]
    end

    subgraph Step2["2. Interactive Seat Map & Preferences"]
        C --> D["Display Interactive Deck Map<br/>(Lower L1-L15 / Upper U1-U15)"]
        D --> E["Real-time Seat State Rendering<br/>(Green: Available, Red: Booked)"]
        E --> F["Passenger selects Berths + Meal Add-on<br/>(Veg/Snacks) + Drop-off Station"]
    end

    subgraph Step3["3. Concurrency Protection & Validation"]
        F --> G["Submit POST /checkout/"]
        G --> H{"Input Validation<br/>(Phone 10-digits, Name regex, Date)"}
        H -- Failed --> H1["Return Error Banner to User"]
        H -- Passed --> I["Enter Django transaction.atomic()"]
        I --> J["Execute Seat.objects.select_for_update()"]
        J --> K{"Is seat already booked?"}
        K -- Yes (Conflict) --> K1["Rollback & Notify: 'Seat already booked'"]
        K1 --> D
    end

    subgraph Step4["4. AI Intent Scoring & Confirmation"]
        K -- No (Acquired Lock) --> L["Call AI Prediction Engine<br/>(Intent Score Heuristic %)"]
        L --> M["Update Seat: is_booked = True"]
        M --> N["Create Booking Record<br/>Generate Unique 6-Digit PNR"]
        N --> O["Commit Atomic Transaction<br/>(Release Row Lock)"]
    end

    subgraph Step5["5. Live Real-Time Output"]
        O --> P["Display Confirmed Ticket & PNR to Passenger"]
        O --> Q["Live Sync to Bus Operator / Admin Dashboard"]
    end

    style Step1 fill:#f0f7ff,stroke:#0366d6,stroke-width:2px
    style Step2 fill:#f6ffed,stroke:#52c41a,stroke-width:2px
    style Step3 fill:#fff7e6,stroke:#fa8c16,stroke-width:2px
    style Step4 fill:#fcffe6,stroke:#a0d911,stroke-width:2px
    style Step5 fill:#f9f0ff,stroke:#722ed1,stroke-width:2px
```

---

## 📐 System Visualizations & Architecture

### 1. System Architecture
```mermaid
flowchart TD
    subgraph Clients["Client Layer"]
        C1["Passenger Web/Mobile UI<br/>(Interactive Seat Map)"]
        C2["Bus Operator / Admin Portal<br/>(Django Admin)"]
        C3["External API Consumers<br/>(Partner Integrations)"]
    end

    subgraph DjangoCore["Django Application Server (YatraConnect)"]
        Router["URL Router & Middleware<br/>(sleeper_bus_project/urls.py)"]
        
        subgraph ViewsLayer["Presentation & API Layer"]
            Views["Template Views<br/>(seat_selection, checkout_bulk)"]
            DRF["Django REST Framework API<br/>(Bus, Seat, Booking ViewSets)"]
        end

        subgraph ServiceLayer["Business Logic & Concurrency Engine"]
            LockMgr["Atomic Transaction & Row Lock<br/>(select_for_update)"]
            Pricing["Dynamic Station Fare<br/>& Meal Calculator"]
            ML["AI Prediction Engine<br/>(Intent Score Heuristic)"]
        end
    end

    subgraph DataLayer["Persistence Layer"]
        DB[("Relational Database<br/>SQLite / PostgreSQL")]
        Tables["Tables: Bus, BusStop, Seat,<br/>Meal, Booking, User"]
    end

    C1 -->|HTTP GET/POST| Router
    C2 -->|Admin Requests| Router
    C3 -->|REST JSON /api/| Router

    Router --> Views
    Router --> DRF

    Views --> LockMgr
    Views --> Pricing
    Views --> ML
    DRF --> DB

    LockMgr -->|Thread-safe Seat Lock| DB
    Pricing --> DB
    ML -.->|Store prediction_score| DB
    DB --- Tables
```

---

### 2. Entity-Relationship Diagram (ERD)
```mermaid
erDiagram
    BUS ||--o{ BUS_STOP : "has ordered stops"
    BUS ||--o{ SEAT : "contains inventory"
    SEAT ||--o{ BOOKING : "reserved in"
    MEAL ||--o{ BOOKING : "optional add-on"
    BUS_STOP ||--o{ BOOKING : "drop-off point"
    USER ||--o{ BOOKING : "reserves"

    BUS {
        bigint id PK
        varchar name
        varchar source
        varchar destination
        time departure_time
        time arrival_time
        int total_seats
    }

    BUS_STOP {
        bigint id PK
        bigint bus_id FK
        varchar name
        time arrival_time
        int stop_number
        decimal fare
    }

    SEAT {
        bigint id PK
        bigint bus_id FK
        varchar seat_number
        varchar seat_type "LOWER / UPPER"
        decimal price
        boolean is_booked
    }

    MEAL {
        bigint id PK
        varchar name
        varchar meal_type "VEG / SNACK"
        decimal price
        text description
    }

    USER {
        bigint id PK
        varchar username UK
        varchar email
        boolean is_staff
    }

    BOOKING {
        bigint id PK
        varchar pnr UK
        bigint user_id FK
        bigint seat_id FK
        bigint meal_id FK
        bigint dropoff_station_id FK
        varchar passenger_name
        int passenger_age
        varchar passenger_gender
        varchar phone
        varchar email
        decimal total_amount
        float prediction_score
        varchar status "CONFIRMED / CANCELLED"
        date travel_date
        datetime booking_date
    }
```

---

### 3. Concurrency Control: Race-Condition & Row-Locking Flow
```mermaid
sequenceDiagram
    autonumber
    actor UserA as Passenger A
    actor UserB as Passenger B
    participant View as checkout_bulk View
    participant DB as Database (Seat Table)
    participant ML as ML Prediction Engine

    Note over UserA,UserB: Both users attempt to book Seat L1 simultaneously
    UserA->>View: POST /checkout/ (Seat: L1)
    UserB->>View: POST /checkout/ (Seat: L1)

    rect rgb(230, 245, 230)
        Note over View,DB: User A enters atomic transaction
        View->>DB: BEGIN TRANSACTION
        View->>DB: Seat.objects.select_for_update().get(id=L1)
        DB-->>View: Lock Acquired by User A (is_booked = False)
    end

    rect rgb(255, 240, 240)
        Note over View,DB: User B blocked on Row Lock
        View->>DB: BEGIN TRANSACTION
        View->>DB: Seat.objects.select_for_update().get(id=L1) [WAITING...]
    end

    View->>ML: predict_booking_confirmation(date, count, meal)
    ML-->>View: Score (e.g. 87.5%)
    View->>DB: Update Seat (is_booked = True)
    View->>DB: Create Booking record + Generate PNR
    View->>DB: COMMIT TRANSACTION (Lock released)
    View-->>UserA: HTTP 200: Booking Confirmed (PNR generated)

    rect rgb(255, 230, 230)
        Note over View,DB: User B resumes with updated row
        DB-->>View: Lock Acquired by User B (is_booked = True)
        View->>View: Seat is already booked check fails!
        View->>DB: ROLLBACK TRANSACTION
        View-->>UserB: Error: "Seat L1 is already booked"
    end
```

---

### 4. Interactive Standalone Visualizations (Archify)
For standalone HTML visualizations with interactive animated motion and dark/light modes:
- **[Live Process Flow Interactive Workflow](visualizations/process_flow.html)**
- **[System Architecture Interactive Diagram](visualizations/architecture.html)**
- **[Database Schema Interactive ERD](visualizations/database_schema.html)**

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

---

## 📤 Pushing to GitHub

To publish this project and its visualizations to GitHub:

```bash
# 1. Stage all files (code + visualizations + updated README)
git add .

# 2. Commit the changes
git commit -m "feat: add architecture, ERD, and concurrency visualizations"

# 3. Rename branch to main
git branch -M main

# 4. Link your GitHub repository (replace with your repo URL)
git remote add origin https://github.com/<your-username>/<your-repo-name>.git

# 5. Push to GitHub
git push -u origin main
```
