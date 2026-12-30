<!-- ======================================================================= -->
<!--                   URBANSYNC • CIVICTRACK TAMIL NADU                     -->
<!--            Cinematic Animated Documentation & Command Manual            -->
<!-- ======================================================================= -->

<p align="center">
  <img src="./docs/assets/hero-banner.svg" alt="UrbanSync CivicTrack Tamil Nadu Animated Hero Banner" width="100%" />
</p>

<p align="center">
  <img src="./docs/assets/typing-subtitle.svg" alt="Animated Typing Tagline" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 17+" />
  <img src="https://img.shields.io/badge/Spring_Boot-3.3.5-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot 3.3.5" />
  <img src="https://img.shields.io/badge/React-18.3.1-61DAFB?style=for-the-badge&logo=react&logoColor=0F172A" alt="React 18" />
  <img src="https://img.shields.io/badge/Vite-5.4-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite 5" />
  <img src="https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Docker-Multi--Stage-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Leaflet-OpenStreetMap-199900?style=for-the-badge&logo=leaflet&logoColor=white" alt="Leaflet" />
  <img src="https://img.shields.io/badge/CORS-Filter_Enabled-801818?style=for-the-badge&logo=shieldsdotio&logoColor=white" alt="CORS Enabled" />
</p>

<p align="center">
  <a href="#-live-command-overview"><b>Overview</b></a> •
  <a href="#-key-features"><b>Features</b></a> •
  <a href="#-system-architecture"><b>Architecture</b></a> •
  <a href="#-issue-lifecycle--smart-routing"><b>Lifecycle</b></a> •
  <a href="#-tech-stack"><b>Tech Stack</b></a> •
  <a href="#-api-reference"><b>API</b></a> •
  <a href="#-database-schema"><b>Database</b></a> •
  <a href="#-getting-started"><b>Setup</b></a> •
  <a href="#-docker-deployment"><b>Docker</b></a>
</p>

<p align="center">
  <img src="./docs/assets/divider-gold.svg" alt="Animated Gold Divider" width="100%" />
</p>

## 🏛 Live Command Overview

**UrbanSync — CivicTrack Tamil Nadu** (*தமிழ்நாடு மக்கள் குரல்*) is a full-stack civic grievance redressal and public infrastructure tracking platform built for **Tamil Nadu Municipal Administration**. It connects citizens directly with **Greater Chennai Corporation (`GCC_CORPORATION`)**, **CMWSSB Metrowater (`CMWSSB_WATER`)**, **TANGEDCO (`TANGEDCO_POWER`)**, **Solid Waste Management (`SOLID_WASTE`)**, and **General Administration (`GENERAL_ADMIN`)**.

<p align="center">
  <img src="./docs/assets/live-radar.svg" alt="Animated Tamil Nadu Civic Command Radar HUD" width="100%" />
</p>

> **State Motto:** *வாய்மையே வெல்லும்* — *"Truth Alone Triumphs"*  
> **Visual Theme:** Dravidian Temple Gopuram Maroon (`#801818`), Sacred Turmeric Gold (`#D4881A` / `#F4B042`), Government Emerald (`#165B33` / `#20834B`), and Chettinad Terracotta (`#B84A2A`).

<p align="center">
  <img src="./docs/assets/divider-gold.svg" alt="Animated Gold Divider" width="100%" />
</p>

## ✨ Key Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📍 Geo-Pinned Citizen Reporting</h3>
      <ul>
        <li>File complaints with category, title, description, district, priority, contact details, and photographic evidence.</li>
        <li>Interactive <b>Leaflet + OpenStreetMap</b> pin placement across <b>10 Tamil Nadu districts</b> (Chennai, Coimbatore, Madurai, Tiruchirappalli, Salem, Tirunelveli, Erode, Vellore, Thanjavur, Kanchipuram).</li>
        <li>Multipart image uploads supporting <b>JPG</b>, <b>PNG</b>, and <b>WEBP</b> up to <b>8 MB</b> (10 MB request cap).</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🔥 Community Upvotes & Field Threads</h3>
      <ul>
        <li>One-click <b>community upvoting</b> surfaces high-impact civic problems immediately.</li>
        <li>Public comment threads let residents and RWAs share ground updates.</li>
        <li>Official engineering updates render with verified badges (<code>isOfficial = true</code>).</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📢 Civic Broadcasts & Advisories</h3>
      <ul>
        <li>Public announcement stream for monsoon desilting, power maintenance, and statewide road repair drives.</li>
        <li>Urgency levels: <code>INFO</code>, <code>WARNING</code>, and <code>EMERGENCY</code>.</li>
        <li>Filterable by district or visible statewide (<code>All Tamil Nadu</code>).</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>📊 Real-Time Analytics & Auto-Sync</h3>
      <ul>
        <li>Frontend auto-refreshes reports every <b>20 seconds</b> for near-live visibility.</li>
        <li>Dedicated <code>/api/reports/analytics</code> endpoint aggregating status counts, upvotes, high/critical alerts, categories, districts, and departments.</li>
        <li>One-click <b>CSV export</b> from the Admin Desk for departmental audits.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔐 Secure Officer & Admin Desk</h3>
      <ul>
        <li>256-bit random hex <b>Bearer tokens</b> generated with <code>SecureRandom</code> and valid for <b>24 hours</b>.</li>
        <li>Salted <b>SHA-256</b> password verification via <code>AuthService</code>.</li>
        <li>Route-level Spring MVC protection via <code>AuthInterceptor</code> guarding status updates, announcement broadcasts, and deletions.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🌐 Production-Ready CORS & Docker</h3>
      <ul>
        <li>Dedicated servlet filter-level <code>CorsConfig</code> ensures preflight <code>OPTIONS</code> requests pass <i>before</i> auth interceptors.</li>
        <li>Multi-stage <b>Maven + Temurin 17 JRE Alpine</b> Dockerfile running as a non-root <code>spring:spring</code> user.</li>
        <li>Persistent <code>/app/uploads</code> volume and JVM container memory tuning.</li>
      </ul>
    </td>
  </tr>
</table>

<p align="center">
  <img src="./docs/assets/divider-gold.svg" alt="Animated Gold Divider" width="100%" />
</p>

## 🏗 System Architecture

```mermaid
flowchart LR
    subgraph Client["Frontend (React 18 + Vite 5)"]
        UI["Civic Dashboard and Leaflet Map"]
        AdminUI["Officer Admin Desk"]
        Axios["Axios Client (api.js)"]
        UI --> Axios
        AdminUI --> Axios
    end

    subgraph Security["Spring Filter & Interceptor Chain"]
        CORS["CorsConfig (CorsFilter)"]
        AuthInt["AuthInterceptor (/api/**)"]
        CORS --> AuthInt
    end

    subgraph Backend["Spring Boot 3.3.5 REST API (:8080)"]
        ReportCtrl["IssueReportController"]
        AnnCtrl["AnnouncementController"]
        AuthCtrl["AuthController"]
        ReportSvc["IssueReportService (Auto-Routing)"]
        AuthSvc["AuthService (SHA-256 + Token Store)"]
        ReportCtrl --> ReportSvc
        AuthCtrl --> AuthSvc
    end

    subgraph Storage["Persistence Layer"]
        MySQL[("MySQL Database (civictrack)")]
        Uploads[("Local Volume (uploads/)")]
    end

    Axios -->|"HTTP / Bearer Token"| CORS
    AuthInt --> ReportCtrl
    AuthInt --> AnnCtrl
    AuthInt --> AuthCtrl
    ReportSvc --> MySQL
    ReportSvc --> Uploads
    AnnCtrl --> MySQL
```

### Protected Admin Request Sequence

```mermaid
sequenceDiagram
    actor Officer as Municipal Officer
    participant FE as React Admin Desk
    participant CORS as CorsFilter
    participant INT as AuthInterceptor
    participant AUTH as AuthController / AuthService
    participant API as IssueReportController
    participant DB as MySQL

    Officer->>FE: Enter credentials (admin / password)
    FE->>CORS: POST /api/auth/login
    CORS->>AUTH: Pass through with CORS headers
    AUTH-->>FE: 200 OK { token, role, department }
    FE->>FE: Store civictrack_admin_token in localStorage

    Officer->>FE: Update status / SLA / Department
    FE->>CORS: OPTIONS preflight (PATCH /api/reports/{id}/status)
    CORS-->>FE: 200 OK (Cached 3600s)
    FE->>CORS: PATCH /api/reports/{id}/status + Authorization: Bearer <token>
    CORS->>INT: Forward request
    INT->>AUTH: isValidToken(token)
    AUTH-->>INT: true (valid & not expired)
    INT->>API: Allow handler execution
    API->>DB: Save updated IssueReport
    DB-->>API: Updated entity
    API-->>FE: 200 OK JSON
```

<p align="center">
  <img src="./docs/assets/divider-gold.svg" alt="Animated Gold Divider" width="100%" />
</p>

## ⚡ Issue Lifecycle & Smart Routing

<p align="center">
  <img src="./docs/assets/workflow-pipeline.svg" alt="Animated Grievance Lifecycle Pipeline" width="100%" />
</p>

When a citizen files a grievance, `IssueReportService` **automatically routes** the ticket to the right Tamil Nadu civic wing based on its category:

| Category (`IssueCategory`) | Auto-Assigned Department | Default Handling Scope |
| :--- | :--- | :--- |
| `POTHOLE`, `ROAD_DAMAGE` | `GCC_CORPORATION` | Roads, resurfacing, cold-mix patching, barricades |
| `WATER_LEAK`, `DRAINAGE` | `CMWSSB_WATER` | Pipelines, potable water leaks, storm water drains |
| `STREETLIGHT` | `TANGEDCO_POWER` | High-mast lamps, flickering poles, feeder outages |
| `GARBAGE` | `SOLID_WASTE` | Bins, compactor clearance, sanitization drives |
| `OTHER` | `GENERAL_ADMIN` | General municipal grievances & cross-wing triage |

**Priority Levels (`IssuePriority`):** `LOW` • `MEDIUM` *(default)* • `HIGH` • `CRITICAL`  
**Lifecycle Statuses (`IssueStatus`):** `SUBMITTED` *(default)* → `ACKNOWLEDGED` → `IN_PROGRESS` → `RESOLVED` / `REJECTED`

<p align="center">
  <img src="./docs/assets/divider-gold.svg" alt="Animated Gold Divider" width="100%" />
</p>

## 🛠 Tech Stack

| Layer | Technologies & Libraries |
| :--- | :--- |
| **Frontend** | React `18.3.1`, Vite `5.4.10`, Axios `1.7.7`, Leaflet `1.9.4`, React-Leaflet `4.2.1`, Lucide React `0.468.0`, Custom CSS3 |
| **Backend** | Java `17+`, Spring Boot `3.3.5`, Spring Web, Spring Data JPA, Bean Validation, Lombok |
| **Security & CORS** | Servlet `CorsFilter` (`CorsConfig.java`), Spring MVC `HandlerInterceptor` (`AuthInterceptor.java`), Salted SHA-256 + 256-bit Bearer sessions |
| **Database** | MySQL (`mysql-connector-j`) with Hibernate `ddl-auto=update` automatic schema creation/updates |
| **File Storage** | Disk-backed `uploads/` directory served via `/uploads/**` resource handler |
| **Containerization** | Multi-stage `Dockerfile` (`maven:3.9.6-eclipse-temurin-17-alpine` → `eclipse-temurin:17-jre-alpine`) + `.dockerignore` |

<p align="center">
  <img src="./docs/assets/divider-gold.svg" alt="Animated Gold Divider" width="100%" />
</p>

## 📂 Project Structure

```text
UrbanSync/
├── README.md
├── docs/
│   └── assets/                         # Custom CSS-animated SVG banners & HUD visuals
│       ├── hero-banner.svg
│       ├── typing-subtitle.svg
│       ├── divider-gold.svg
│       ├── live-radar.svg
│       ├── workflow-pipeline.svg
│       └── footer-wave.svg
├── backend/
│   ├── Dockerfile                      # Multi-stage non-root production image
│   ├── .dockerignore
│   ├── pom.xml                         # Spring Boot 3.3.5 Maven configuration
│   └── src/main/
│       ├── resources/
│       │   └── application.properties  # DB, port, multipart & upload settings
│       └── java/com/civictrack/
│           ├── CivicTrackApplication.java
│           ├── config/
│           │   ├── CorsConfig.java     # Filter-level global CORS policy
│           │   └── WebConfig.java      # AuthInterceptor & /uploads/** handler
│           ├── controller/
│           │   ├── AnnouncementController.java
│           │   ├── ApiExceptionHandler.java
│           │   ├── AuthController.java
│           │   └── IssueReportController.java
│           ├── model/
│           │   ├── CivicAnnouncement.java
│           │   ├── IssueCategory.java
│           │   ├── IssueComment.java
│           │   ├── IssuePriority.java
│           │   ├── IssueReport.java
│           │   └── IssueStatus.java
│           ├── repository/
│           │   ├── CivicAnnouncementRepository.java
│           │   ├── IssueCommentRepository.java
│           │   └── IssueReportRepository.java
│           ├── security/
│           │   ├── AuthInterceptor.java
│           │   └── AuthService.java
│           └── service/
│               └── IssueReportService.java
└── frontend/
    ├── index.html
    ├── package.json
    ├── vite.config.js                  # Dev server on port 5173
    ├── public/
    │   └── tamilnadu-bg.jpg
    └── src/
        ├── api.js                      # Axios instance, Bearer interceptor, imageUrl()
        ├── App.jsx                     # Main dashboard, filters, admin triage & CSV export
        ├── main.jsx
        ├── styles.css
        ├── assets/
        │   └── tamilnadu-bg.jpg
        └── components/
            ├── AdminLogin.jsx
            ├── AnalyticsView.jsx
            ├── AnnouncementsView.jsx
            ├── DetailModal.jsx
            ├── MapView.jsx
            ├── ReportCard.jsx
            └── ReportModal.jsx
```

<p align="center">
  <img src="./docs/assets/divider-gold.svg" alt="Animated Gold Divider" width="100%" />
</p>

## 🗄 Database Schema

Hibernate automatically manages the MySQL tables inside the `civictrack` database (`createDatabaseIfNotExist=true`):

```mermaid
erDiagram
    ISSUE_REPORTS {
        bigint id PK
        varchar title
        varchar description "max 2000"
        varchar category "IssueCategory enum"
        varchar status "IssueStatus enum"
        varchar priority "IssuePriority enum"
        double latitude
        double longitude
        varchar district "default Chennai"
        varchar department "default GCC_CORPORATION"
        varchar photo_url
        varchar admin_note
        varchar citizen_name
        varchar citizen_phone
        int upvotes "default 0"
        int estimated_days "default 3"
        datetime created_at
        datetime updated_at
    }

    ISSUE_COMMENTS {
        bigint id PK
        bigint report_id FK
        varchar author_name
        varchar content "max 2000"
        boolean is_official "default false"
        datetime created_at
    }

    CIVIC_ANNOUNCEMENTS {
        bigint id PK
        varchar title
        varchar content "max 2000"
        varchar district "default All Tamil Nadu"
        varchar department
        varchar urgency "INFO / WARNING / EMERGENCY"
        datetime created_at
    }

    ISSUE_REPORTS ||--o{ ISSUE_COMMENTS : "has comments"
```

### Pre-Seeded Sample Data

On first startup with an empty database, the backend automatically seeds realistic Tamil Nadu records:

- **4 Grievance Reports:** Anna Salai pothole (`Chennai` • `IN_PROGRESS`), Avinashi Road water leak (`Coimbatore` • `ACKNOWLEDGED` • `CRITICAL`), Meenakshi Amman Chithirai Street streetlights (`Madurai` • `SUBMITTED`), Chatiram Bus Stand garbage bin (`Tiruchirappalli` • `RESOLVED`).
- **2 Sample Comments** on the Anna Salai report (1 citizen update + 1 official GCC Road Wing Inspector note).
- **3 Civic Announcements:** Monsoon Drainage Desilting (`Chennai`), TANGEDCO Feeder Line Upgrade (`Madurai`), and Statewide Rapid Pothole Rectification (`All Tamil Nadu`).

<p align="center">
  <img src="./docs/assets/divider-gold.svg" alt="Animated Gold Divider" width="100%" />
</p>

## 🔐 API Reference

Base URL: `http://localhost:8080/api`

### Public Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/reports` | List all reports (optional query params: `status`, `category`, `district`) |
| `GET` | `/reports/analytics` | Statewide totals, status breakdown, upvotes, critical count, and maps by category/district/department |
| `GET` | `/reports/{id}` | Retrieve a single grievance report by ID |
| `POST` | `/reports` | Submit a new grievance (`multipart/form-data`: `title`, `description`, `category`, `latitude`, `longitude`, optional `district`, `citizenName`, `citizenPhone`, `priority`, `photo`) |
| `POST` | `/reports/{id}/upvote` | Increment community upvote count for a report |
| `GET` | `/reports/{id}/comments` | Fetch comment timeline for a report |
| `POST` | `/reports/{id}/comments` | Post a comment (`{ "authorName", "content", "isOfficial" }`) |
| `GET` | `/announcements` | List civic broadcasts (optional query param: `district`) |
| `GET` | `/uploads/{filename}` | Serve uploaded evidence photo statically from `uploads/` |

### Authentication & Protected Admin Endpoints

Header required for protected routes: `Authorization: Bearer <token>`

| Method | Endpoint | Auth | Payload / Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/auth/login` | Public | `{ "username": "admin", "password": "<password>" }` → returns 24h Bearer token |
| `GET` | `/auth/verify` | Bearer | Validates active session token and returns officer metadata |
| `POST` | `/auth/logout` | Bearer | Revokes the active session token |
| `PATCH` | `/reports/{id}/status` | **Admin** | `{ "status", "adminNote", "department", "priority", "estimatedDays" }` |
| `POST` | `/announcements` | **Admin** | `{ "title", "content", "district", "department", "urgency" }` |
| `DELETE` | `/reports/{id}` | **Admin** | Deletes report and cascades deletion of its comments |

> **Error Handling:** `ApiExceptionHandler` returns structured JSON `{ "error": "..." }` with `404 Not Found` for missing records and `400 Bad Request` for validation failures. `AuthInterceptor` returns `401 Unauthorized` when a protected endpoint lacks a valid Bearer token.

<details>
<summary><b>🔑 Demo Officer Credentials (Development / Evaluation)</b></summary>

- **Username / Email:** `admin` or `admin@tncivic.gov.in`
- **Password:** `AdminTN@2026` *(configured in `AuthService.java`)*

> ⚠️ For production deployments, replace the in-memory session map and hardcoded credentials in `AuthService.java` with database-backed users, per-user random salts (e.g., BCrypt/Argon2), and environment-injected secrets.
</details>

<p align="center">
  <img src="./docs/assets/divider-gold.svg" alt="Animated Gold Divider" width="100%" />
</p>

## 🛡 CORS & Configuration Details

`backend/src/main/java/com/civictrack/config/CorsConfig.java` registers a global servlet-level **`CorsFilter`** so that preflight `OPTIONS` requests and `401` error responses always include valid CORS headers:

- **Allowed Origin Patterns:** `http://localhost:5173`, `http://localhost:3000`, `http://localhost:4173`, `http://127.0.0.1:5173`, `http://127.0.0.1:3000`, `http://localhost:*`, `http://127.0.0.1:*`, `*`
- **Allowed Methods:** `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`, `HEAD`
- **Allowed Headers:** `Origin`, `Content-Type`, `Accept`, `Authorization`, `X-Requested-With`, `Access-Control-Request-Method`, `Access-Control-Request-Headers`
- **Exposed Headers:** `Authorization`, `Content-Disposition`
- **Credentials:** `true` | **Preflight Cache (`maxAge`):** `3600s`

### Key Configuration Properties

| File | Key | Default | Purpose |
| :--- | :--- | :--- | :--- |
| `application.properties` | `server.port` | `8080` | Backend HTTP port |
| `application.properties` | `spring.datasource.url` | `jdbc:mysql://localhost:3306/civictrack?...` | MySQL connection string (auto-creates DB) |
| `application.properties` | `spring.jpa.hibernate.ddl-auto` | `update` | Automatic schema synchronization |
| `application.properties` | `spring.servlet.multipart.max-file-size` | `8MB` | Max uploaded photo size |
| `application.properties` | `spring.servlet.multipart.max-request-size` | `10MB` | Max multipart HTTP request size |
| `application.properties` | `app.upload-dir` | `uploads` | Local upload storage path |
| `frontend/.env` *(optional)* | `VITE_API_URL` | `http://localhost:8080/api` | Override backend API URL in `frontend/src/api.js` |

<p align="center">
  <img src="./docs/assets/divider-gold.svg" alt="Animated Gold Divider" width="100%" />
</p>

## 🚀 Getting Started

### Prerequisites

- **Java 17+**
- **Maven 3.9+** *(or pre-built JAR / Docker)*
- **Node.js 18+** & **npm**
- **MySQL 8.0+** running locally on port `3306`

### 1. Configure Database Credentials

Update `backend/src/main/resources/application.properties` with your MySQL username and password:

```properties
spring.datasource.username=root
spring.datasource.password=<your_mysql_password>
```

*(The JDBC URL already includes `createDatabaseIfNotExist=true`, so MySQL will create the `civictrack` schema automatically on boot.)*

### 2. Run the Backend API

```bash
cd backend
mvn spring-boot:run
```

Or run the compiled JAR directly:

```bash
cd backend
mvn clean package -DskipTests
java -jar target/civictrack-api-1.0.0.jar
```

API will be live at **`http://localhost:8080/api`**.

### 3. Run the Frontend App

```bash
cd frontend
npm install
npm run dev
```

Open **`http://localhost:5173`** in your browser.

To create a production build:

```bash
cd frontend
npm run build
npm run preview
```

<p align="center">
  <img src="./docs/assets/divider-gold.svg" alt="Animated Gold Divider" width="100%" />
</p>

## 🐳 Docker Deployment

The backend ships with a **multi-stage [`backend/Dockerfile`](backend/Dockerfile)** and **[`backend/.dockerignore`](backend/.dockerignore)**:

- **Build Stage:** `maven:3.9.6-eclipse-temurin-17-alpine` with offline dependency layer caching
- **Runtime Stage:** `eclipse-temurin:17-jre-alpine` with `curl` + `tzdata`
- **Security:** Runs as non-root user `spring:spring`
- **Persistence:** Declares `VOLUME ["/app/uploads"]` so citizen photos survive container rebuilds
- **JVM Tuning:** `-XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0`
- **Healthcheck:** Polls `http://localhost:8080/api/reports?district=Chennai` every `30s`

### Build the Backend Image

```bash
docker build -t civictrack-backend ./backend
```

### Run Against Local Host MySQL (Windows / macOS)

```bash
docker run -d \
  --name civictrack-backend \
  -p 8080:8080 \
  -e SPRING_DATASOURCE_URL="jdbc:mysql://host.docker.internal:3306/civictrack?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC" \
  -e SPRING_DATASOURCE_USERNAME="root" \
  -e SPRING_DATASOURCE_PASSWORD="<your_mysql_password>" \
  -v civictrack-uploads:/app/uploads \
  civictrack-backend
```

### Run With a MySQL Container on a Shared Docker Network

```bash
docker network create civictrack-net

docker run -d \
  --name civictrack-mysql \
  --network civictrack-net \
  -e MYSQL_ROOT_PASSWORD="<your_mysql_password>" \
  -e MYSQL_DATABASE="civictrack" \
  -v civictrack-db:/var/lib/mysql \
  mysql:8.0

docker run -d \
  --name civictrack-backend \
  --network civictrack-net \
  -p 8080:8080 \
  -e SPRING_DATASOURCE_URL="jdbc:mysql://civictrack-mysql:3306/civictrack?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC" \
  -e SPRING_DATASOURCE_USERNAME="root" \
  -e SPRING_DATASOURCE_PASSWORD="<your_mysql_password>" \
  -v civictrack-uploads:/app/uploads \
  civictrack-backend
```

<p align="center">
  <img src="./docs/assets/divider-gold.svg" alt="Animated Gold Divider" width="100%" />
</p>

## 🩺 Quick Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| `Access denied for user 'root'` | Wrong MySQL password | Update `spring.datasource.password` or `SPRING_DATASOURCE_PASSWORD` |
| `Communications link failure` inside Docker | `localhost` points to the container, not host MySQL | Use `host.docker.internal:3306` or a shared Docker network |
| `Photo must be JPG, PNG or WEBP` | Unsupported MIME type uploaded | Upload `.jpg`, `.png`, or `.webp` under `8 MB` |
| `401 Unauthorized` on Admin actions | Missing or expired 24h Bearer token | Sign in again via the Admin Desk (`POST /api/auth/login`) |
| CORS error when changing frontend port | Outdated build running | Rebuild/restart backend so `CorsConfig.java` `CorsFilter` is active |
| Uploaded image URLs not loading | Backend port/host mismatch | Check `imageUrl()` in `frontend/src/api.js` matches your backend URL |

<br />

<p align="center">
  <img src="./docs/assets/footer-wave.svg" alt="Animated Closing Wave Footer" width="100%" />
</p>
