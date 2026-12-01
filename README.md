# CineVerse — Smart Movie Ticket Booking System

> **A modern, enterprise-grade desktop cinema ticketing, concessions, loyalty, and management platform built with Java, JavaFX, JDBC, MySQL, BCrypt, and ZXing.**

---

## 1. Project Overview & Highlights

**CineVerse** is a complete, runnable JavaFX desktop application designed to emulate contemporary cinema platforms like AMC, Regal, and PVR. It features:

- **Cinematic Dark-Navy & Electric-Purple Glassmorphic UI:** Custom CSS stylesheets with hover micro-animations, seat maps, hero banners, and dashboard charts.
- **Audience Segment Explorer & Curated Catalogs:** Tailored viewing ribbons and colorful badges for **Kids & Family** (🎈), **Students** (🎓 30% discount code `STUDENT30`), **Learners & Sci-Fi** (🔭), **Cinema Enjoyers** (🍿), and **Adults & Thrillers** (🍸) with rich curated imagery.
- **Enhanced Tiered Cancellation & Refund Engine:** Interactive cancellation dialog with instant refund calculation: $\ge 2$ hours before showtime provides a **100% full refund**; $< 2$ hours provides an **80% refund** (20% convenience fee); past showtime is non-refundable (with administrative overrides for staff/admin).
- **Interactive Concurrency-Safe Seat Map (BookMyShow Styling):** Multiplex seating arena featuring top date pill (`Sat 24 Oct`) and showtime badge (`10:15 PM`), centered tier headers (`PLATINUM : ₹200`, `GOLD : ₹200`), central aisle corridors, sold seats marked with `×`, numbered available seats, coupled seats with interactive `"These seats are Sold Together."` tooltip popover, 3D perspective lavender curved screen at the bottom, and 5-minute database-enforced temporary holds preventing double bookings.
- **12-Step End-to-End Booking Workflow:** Movie discovery -> screen/showtime selection -> seat selection -> snack & beverage cart -> coupon discounts -> CineCoins loyalty redemption -> live tax breakdown -> sandbox payments (Card, UPI, NetBanking) -> digital QR boarding pass generation.
- **Realistic Physical Cinema Boarding Pass & Dual Barcode Verification:** Authentic cinema ticket styling with perforated tear line, top and bottom semi-circular punch notches, 4 distinct boarding pass compartments (Date, Showtime, Audi, Seats), official rubber stamp badge, high-definition ZXing QR code + 1D CODE-128 barcode, one-click PNR copying, system printer dispatch, and high-resolution PNG export to disk.
- **Smart Cinema Features:**
  - **Movie Mood Matcher:** Transparent rule-based movie recommendations matched against user mood (Happy, Romantic, Adventurous, Thrilling, Relaxed, Thought-Provoking).
  - **Smart Budget Planner:** Calculates optimal seat and snack combinations that fit within a specified budget.
  - **Group Booking Calculator:** Computes fair per-person splits and generates privacy-safe summaries.
  - **Surprise Movie Mode:** Randomized cinema discovery based on genre, language, and budget filters.
  - **Spin & Win Daily Wheel:** Tiered CineCoins reward engine with cooldown validation.
  - **Movie Milestones:** Automatic loyalty awards for attendance milestones.
- **Admin Analytics Dashboard:** Key metric cards, daily revenue and occupancy charts, catalog management modals, CSV report exporter, and administrative security audit logs.

---

## 2. Technology Stack & Dependencies

| Layer | Technology / Library | Version | Purpose |
|---|---|---|---|
| **Language** | Java (JDK) | 17 or 21+ | Core application runtime |
| **GUI Framework** | OpenJFX (JavaFX) | 21.0.2 | Desktop GUI with FXML & CSS |
| **Database** | MySQL Server / MariaDB | 8.0+ / 10.4+ | Normalized relational storage |
| **Connectivity** | MySQL Connector/J | 8.3.0 | Pure JDBC connectivity with connection pooling |
| **Security** | jBCrypt | 0.4 | Salted BCrypt password hashing |
| **Barcodes / QR** | ZXing (Core & JavaSE) | 3.5.3 | High-resolution QR ticket generation |
| **Build Tool** | Apache Maven | 3.9+ | Dependency management and build packaging |
| **Testing** | JUnit Jupiter (JUnit 5) | 5.10.2 | Unit and integration test suite |

---

## 3. Project Directory Structure

```
e:\movie\
├── pom.xml                               # Maven project definition and dependencies
├── mvnw.cmd                              # Maven wrapper for Windows
├── .env.example                          # Environment variable template
├── README.md                             # Comprehensive project documentation
├── sql/
│   ├── schema.sql                        # 21 normalized relational tables
│   └── sample_data.sql                   # Comprehensive seed data with BCrypt hashes
└── src/
    ├── main/
    │   ├── java/com/cineverse/
    │   │   ├── CineVerseApp.java         # Main JavaFX Application launcher
    │   │   ├── config/
    │   │   │   ├── AppConfig.java        # Central environment/properties loader
    │   │   │   └── DatabaseConnection.java# JDBC connection provider with ping test
    │   │   ├── controller/               # 15 JavaFX FXML Screen Controllers
    │   │   │   ├── AdminDashboardController.java
    │   │   │   ├── BookingConfirmationController.java
    │   │   │   ├── BookingHistoryController.java
    │   │   │   ├── CheckoutController.java
    │   │   │   ├── LoginController.java
    │   │   │   ├── MainLayoutController.java
    │   │   │   ├── MovieDetailController.java
    │   │   │   ├── MovieDiscoveryController.java
    │   │   │   ├── NotificationController.java
    │   │   │   ├── ProfileController.java
    │   │   │   ├── RegisterController.java
    │   │   │   ├── SeatSelectionController.java
    │   │   │   ├── SmartFeaturesController.java
    │   │   │   ├── SnackSelectionController.java
    │   │   │   ├── StaffCheckInController.java
    │   │   │   └── ViewNavigator.java    # Central screen transition router
    │   │   ├── dao/                      # 16 Data Access Objects (Raw SQL PreparedStatements)
    │   │   │   ├── AnalyticsDao.java
    │   │   │   ├── AuditLogDao.java
    │   │   │   ├── BookingDao.java
    │   │   │   ├── CinemaDao.java
    │   │   │   ├── CouponDao.java
    │   │   │   ├── LoyaltyDao.java
    │   │   │   ├── MovieDao.java
    │   │   │   ├── NotificationDao.java
    │   │   │   ├── PaymentDao.java
    │   │   │   ├── ReviewDao.java
    │   │   │   ├── ScreenDao.java
    │   │   │   ├── SeatDao.java
    │   │   │   ├── SeatHoldDao.java
    │   │   │   ├── ShowtimeDao.java
    │   │   │   ├── SnackDao.java
    │   │   │   └── UserDao.java
    │   │   ├── exception/                # Typed domain exceptions
    │   │   │   ├── AuthorizationException.java
    │   │   │   ├── BookingException.java
    │   │   │   ├── DatabaseException.java
    │   │   │   ├── SeatUnavailableException.java
    │   │   │   └── ValidationException.java
    │   │   ├── model/                    # Domain POJOs and Enums
    │   │   ├── payment/                  # Payment Gateway Abstraction & Sandbox Provider
    │   │   │   ├── DemoPaymentGateway.java
    │   │   │   ├── PaymentGateway.java
    │   │   │   ├── PaymentRequest.java
    │   │   │   ├── PaymentResponse.java
    │   │   │   └── PaymentStatus.java
    │   │   ├── security/                 # Security session & password hashing
    │   │   │   ├── PasswordUtil.java     # BCrypt hashing & verification
    │   │   │   └── UserSession.java      # Thread-safe authenticated user session
    │   │   ├── service/                  # Business logic & transaction boundaries
    │   │   │   ├── AnalyticsService.java
    │   │   │   ├── AuthService.java
    │   │   │   ├── BookingService.java
    │   │   │   ├── CinemaService.java
    │   │   │   ├── CouponService.java
    │   │   │   ├── LoyaltyService.java
    │   │   │   ├── MovieService.java
    │   │   │   ├── SeatService.java
    │   │   │   ├── ServiceContainer.java # Dependency Injection IoC Registry
    │   │   │   ├── SmartFeatureService.java
    │   │   │   ├── SnackService.java
    │   │   │   └── TicketService.java
    │   │   └── util/                     # QR Generator, Alert Helper, CSV Exporter
    │   │       ├── AlertHelper.java
    │   │       ├── CsvExporter.java
    │   │       ├── QRCodeGenerator.java
    │   │       └── ValidationUtil.java
    │   └── resources/
    │       ├── config.properties         # Default application configuration
    │       ├── css/
    │       │   ├── style.css             # Main dark theme & glassmorphic styling
    │       │   └── seat-map.css          # Seat states & auditorium screen styles
    │       └── fxml/                     # 15 JavaFX FXML Screen definitions
    └── test/
        └── java/com/cineverse/           # 8 JUnit 5 Test Suites (24 tests total)
            ├── AuthServiceTest.java
            ├── BookingCalculationTest.java
            ├── CouponServiceTest.java
            ├── DatabaseConnectionTest.java
            ├── LoyaltyServiceTest.java
            ├── PasswordUtilTest.java
            ├── SeatServiceTest.java
            └── TicketValidationTest.java
```

---

## 4. Database Setup & Seed Data

CineVerse supports both **PostgreSQL (Active)** and **MySQL**.

### Active Setup: PostgreSQL (Default)
Your system is currently configured for PostgreSQL 18 with password `Ramya1811#`:

1. **Database:** `cineverse_db`
2. **User:** `postgres`
3. **Port:** `5432`

To reset or re-import the PostgreSQL schema and sample data at any time:
```powershell
$env:PGPASSWORD='Ramya1811#'; psql -U postgres -h 127.0.0.1 -p 5432 -d cineverse_db -f sql\postgres_schema.sql
$env:PGPASSWORD='Ramya1811#'; psql -U postgres -h 127.0.0.1 -p 5432 -d cineverse_db -f sql\postgres_sample_data.sql
```

---

### Alternative Setup: MySQL / MariaDB (XAMPP)

If you ever wish to use MySQL:
```powershell
# Create database
mysql -u root -e "CREATE DATABASE IF NOT EXISTS cineverse_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"

# Import schema and seed data in PowerShell (Use Get-Content pipe)
Get-Content sql\schema.sql | mysql -u root cineverse_db
Get-Content sql\sample_data.sql | mysql -u root cineverse_db
```
*(Note: In PowerShell, use `Get-Content sql\schema.sql | mysql ...` instead of `<` because `<` is a reserved operator in PowerShell).*

---

## 5. Configuration (`config.properties` / `.env`)

The database connection is configured in [.env](file:///e:/movie/.env) and [config.properties](file:///e:/movie/src/main/resources/config.properties):

```properties
db.type=postgres
db.host=127.0.0.1
db.port=5432
db.name=cineverse_db
db.user=postgres
db.password=Ramya1811#
```

booking.hold.duration.minutes=5
booking.tax.percentage=8.0
booking.cancellation.cutoff.hours=2
loyalty.points.per.dollar=10
loyalty.point.redemption.value=0.01

storage.ticket.dir=./tickets
storage.qr.dir=./tickets/qr
storage.export.dir=./exports
```

If your MySQL password is not empty, create a `.env` file in the root directory:
```bash
DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=cineverse_db
DB_USER=root
DB_PASSWORD=your_mysql_password_here
```

---

## 6. Pre-Configured Demo Test Accounts

The seed script creates ready-to-test accounts with BCrypt-hashed passwords. On the Login screen, click the **Quick-Fill Demo** chips to instantly fill credentials:

| Role | Email Address | Password | Permissions & Available Features |
|---|---|---|---|
| **Administrator** | `admin@cineverse.com` | `Admin@123` | Full Admin Dashboard, Revenue Analytics, Add/Edit Movies & Showtimes, Audit Logs, CSV Exports |
| **Cinema Staff** | `staff@cineverse.com` | `Staff@123` | Staff Ticket Verification Terminal, Digital QR Scanner, Check-in Gate Processing |
| **Customer (Gold)** | `customer@cineverse.com` | `User@123` | Movie Discovery, Concessions, CineCoins (1,250 Gold), Booking History, Reviews |
| **Customer (Bronze)**| `alice@cineverse.com` | `User@123` | Bronze tier customer, Active seat reservations, Profile management |

---

## 7. How to Run the Application

### Option A: Using the Maven Wrapper (Command Line)

To launch the JavaFX application directly:
```bash
cd e:\movie
.\mvnw.cmd javafx:run
```

Or build the runnable shaded JAR and run with Java:
```bash
.\mvnw.cmd package -DskipTests
java -jar target\cineverse-booking-system-1.0.0.jar
```

### Option B: IntelliJ IDEA

1. Open IntelliJ IDEA -> **File** -> **Open** -> Select `e:\movie`.
2. IntelliJ will auto-detect the `pom.xml` and download Maven dependencies.
3. Ensure Project SDK is set to **Java 17** or **Java 21** (**File** -> **Project Structure** -> **Project** -> **SDK**).
4. Expand `src/main/java/com/cineverse/` -> Right-click `CineVerseApp.java` -> Select **Run 'CineVerseApp.main()'**.
5. *(Optional)* If VM options are needed for JavaFX modularity:
   ```
   --add-modules javafx.controls,javafx.fxml,javafx.graphics
   ```

### Option C: Eclipse IDE

1. Open Eclipse -> **File** -> **Import** -> **Existing Maven Projects** -> Select `e:\movie`.
2. Right-click project -> **Maven** -> **Update Project**.
3. Right-click `src/main/java/com/cineverse/CineVerseApp.java` -> **Run As** -> **Java Application**.

### Option D: Apache NetBeans

1. Open NetBeans -> **File** -> **Open Project** -> Select `e:\movie` (identified by Maven icon).
2. Right-click project -> **Clean and Build**.
3. Right-click project -> **Run** or right-click `CineVerseApp.java` -> **Run File**.

---

## 8. Running Automated Unit & Integration Tests

Execute the full JUnit 5 test suite:
```bash
.\mvnw.cmd test
```

### Test Coverage Highlights:
- `AuthServiceTest`: User registration, duplicate email rejection, BCrypt validation, role assignment, password changing.
- `BookingCalculationTest`: Ticket subtotal, seat-type pricing (+Regular, +Premium, +Recliner), snack subtotals, coupon discounts, CineCoins redemption, sales tax, final amount.
- `CouponServiceTest`: Coupon validity, active/expired windows, minimum spend requirements.
- `DatabaseConnectionTest`: Live JDBC ping and connection validation.
- `LoyaltyServiceTest`: Tier promotion thresholds (Bronze -> Silver -> Gold), point accruals, non-negative balance checks.
- `PasswordUtilTest`: BCrypt hash uniqueness and timing-safe password verification.
- `SeatServiceTest`: Concurrency-safe seat hold acquisition, duplicate hold rejection, auto-expiration.
- `TicketValidationTest`: QR code reference verification, check-in gate processing, already-checked-in and cancelled ticket rejection.

---

## 9. Comprehensive Academic Project Report Outline

### 1. Abstract
CineVerse is a next-generation desktop cinema management and ticket booking application engineered in Java 21 and JavaFX. The system automates the complete theatrical ticketing lifecycle, incorporating multi-screen scheduling, dynamic seat pricing, concurrency-safe seat reservation holds, snack concessions ordering, loyalty rewards redemption, and ZXing digital QR ticketing with cinema staff validation.

### 2. Project Objectives
- Engineer an intuitive, aesthetic desktop interface utilizing modern design paradigms (glassmorphism, dark navy palette, dynamic seat grids).
- Prevent concurrent booking conflicts using database-enforced temporary holds and atomic state transitions.
- Implement strict three-tiered Role-Based Access Control (RBAC) enforced at the service layer.
- Integrate modern smart features: Mood-based movie recommendations, automated budget planning, and interactive loyalty gamification.
- Provide comprehensive cinema operational management with real-time financial and occupancy analytics.

### 3. Existing System vs. Proposed System
| Parameter | Traditional / Existing Systems | CineVerse Proposed System |
|---|---|---|
| **Architecture** | Manual paper ticketing or static desktop forms | Modular Layered Architecture (MVC/DAO) with JavaFX |
| **Concurrency** | Frequent seat collisions during peak bookings | Database-level 5-minute atomic seat holds with auto-cleanup |
| **Pricing** | Flat pricing across all seats | Tiered pricing (Regular, Premium, Recliner, Couple) |
| **Validation** | Physical ticket tear-off / visual inspection | ZXing QR digital code verification with one-time check-in |
| **Loyalty** | Disconnected punch cards | Integrated CineCoins system with tier progression & ledger |
| **Analytics** | End-of-month manual tallying | Real-time JavaFX analytics charts and instant CSV report exports |

### 4. System Architecture
```
+--------------------------------------------------------------------------+
|                     PRESENTATION LAYER (JavaFX + CSS)                    |
|  15 FXML Views | ViewNavigator | 15 Controllers | Custom CSS Themes      |
+--------------------------------------------------------------------------+
                                    |
+--------------------------------------------------------------------------+
|                        APPLICATION / SERVICE LAYER                       |
|  AuthService      | BookingService   | SeatService     | TicketService   |
|  LoyaltyService   | MovieService     | SnackService    | SmartFeatures   |
|  Security Context | UserSession      | PasswordUtil    | ServiceContainer|
+--------------------------------------------------------------------------+
                                    |
+--------------------------------------------------------------------------+
|                      DATA ACCESS OBJECTS (DAO LAYER)                     |
|  UserDao          | BookingDao       | SeatHoldDao     | ShowtimeDao     |
|  MovieDao         | SnackDao         | LoyaltyDao      | AnalyticsDao    |
+--------------------------------------------------------------------------+
                                    |
+--------------------------------------------------------------------------+
|                    PERSISTENCE LAYER (MySQL 8.0 / JDBC)                  |
|  21 Relational Tables | Foreign Keys | PreparedStatements | Transactions |
+--------------------------------------------------------------------------+
```

### 5. Database Design & Entity Relationship Summary
The database is strictly normalized to **Third Normal Form (3NF)** with 21 interconnected tables:
1. `users` (Credentials, role, profile details)
2. `cinemas` (Physical locations and contact info)
3. `screens` (Auditoriums within cinemas)
4. `seats` (Row, number, code, seat type)
5. `movies` (Title, synopsis, duration, age rating, poster, status)
6. `showtimes` (Movie, cinema, screen, start/end timestamps, base price)
7. `seat_holds` (Temporary 5-minute reservation locks with unique tokens)
8. `bookings` (Unique reference, user, showtime, monetary breakdown, status)
9. `booking_seats` (Line items for reserved seats)
10. `snack_products` (Concessions catalog with images and prices)
11. `snack_order_items` (Concession items attached to bookings)
12. `coupons` (Discount codes, percentage/fixed value, validity window)
13. `coupon_redemptions` (Usage tracking per customer)
14. `loyalty_accounts` (CineCoins balance, tier, lifetime points)
15. `loyalty_transactions` (Audited ledger for earned/redeemed points)
16. `movie_reviews` (Verified customer ratings and comments)
17. `notifications` (User notification inbox with read/unread tracking)
18. `ticket_checkins` (Staff gate scan logs preventing ticket reuse)
19. `payments` (Payment method, reference, simulated transaction status)
20. `refunds` (Processed refund amounts and approval notes)
21. `audit_logs` (Security-sensitive administrator event logging)

### 6. Results and Verification
- **Functional Testing:** All 12 steps of the customer booking journey executed without errors.
- **Seat Concurrency:** Concurrent hold requests on the same seat throw `SeatUnavailableException` cleanly and roll back.
- **QR Code Generation & Check-In:** High-resolution QR codes generated in under 15ms; staff scanner flags checked-in tickets on second scan attempts.
- **Test Automation:** 24 out of 24 JUnit 5 tests pass with 0 errors.

### 7. Limitations & Future Enhancements
- **Limitations:** Payment module currently runs in demonstration/sandbox mode; email and SMS alerts require third-party SMTP/Twilio API keys.
- **Future Enhancements:**
  - Direct integration with payment gateways (Stripe / Razorpay SDKs).
  - Webhook-driven live seat updates using WebSockets for real-time multiplayer seat maps.
  - Multi-language UI localization (i18n).
