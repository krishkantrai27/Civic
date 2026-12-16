# CivicFix — Urban Issue Management Platform 🏙️

A full-stack civic complaint management platform that connects citizens, municipal officers, and field workers through a transparent issue-reporting and resolution workflow. Citizens can report local infrastructure problems with GPS coordinates and photographs, officers can review and assign complaints, and field workers can submit completion evidence for AI-assisted verification using Google Gemini.

<p align="center">
  <strong>Report • Assign • Resolve • Verify</strong>
</p>

---

## Table of Contents

1. [Project Overview](#-project-overview)
2. [At a Glance](#-at-a-glance)
3. [Key Features](#-key-features)
4. [User Roles](#-user-roles)
5. [System Architecture](#-system-architecture)
6. [Core Workflows](#-core-workflows)
7. [AI-Assisted Completion Verification](#-ai-assisted-completion-verification)
8. [Technology Stack](#-technology-stack)
9. [Project Structure](#-project-structure)
10. [Getting Started](#-getting-started)
11. [Environment Configuration](#-environment-configuration)
12. [API Reference](#-api-reference)
13. [Security Notes](#-security-notes)
14. [Troubleshooting](#-troubleshooting)
15. [Future Enhancements](#-future-enhancements)
16. [Author](#-author)
17. [License](#-license)

---

## 🌍 Project Overview

CivicFix is designed to make civic issue reporting and resolution more organized, traceable, and accountable.

In a conventional complaint process, citizens may have difficulty reporting public infrastructure problems, finding out who is responsible for resolving them, or tracking the progress of a complaint. CivicFix provides a shared digital workflow for citizens and municipal teams.

The platform supports issues such as:

- Damaged roads and potholes
- Waste management and sanitation problems
- Broken streetlights
- Water-supply and drainage issues
- Other public infrastructure complaints

A citizen submits a complaint with supporting information, including its location and a photograph. An officer reviews the complaint and can assign it to a field worker. The worker updates the task and submits completion evidence. The platform uses a Gemini-powered verification step alongside location validation, with officer review available when automated verification is unsuccessful or requires intervention.

### Project Goals

1. **Accessible reporting:** Make it straightforward for citizens to submit civic complaints.
2. **Location-aware complaints:** Capture GPS coordinates to help identify where an issue exists.
3. **Role-based operations:** Provide separate capabilities for citizens, officers, and field workers.
4. **Operational accountability:** Support assignment and status tracking throughout the resolution process.
5. **Evidence-based closure:** Use before-and-after photographs and location information during completion verification.

---

## ⚡ At a Glance

| Area | Details |
|---|---|
| Project | CivicFix — Urban Issue Management Platform |
| Application type | Full-stack web application |
| Frontend | React 18, Vite |
| Backend | Java, Spring Boot 3.2 |
| Database | MySQL 8 |
| Authentication | Spring Security, JWT |
| AI integration | Google Gemini 1.5 Flash API |
| Maps | Leaflet |
| API communication | Axios |
| Frontend development URL | `http://localhost:5173` |
| Backend development URL | `http://localhost:8080` |

### Engineering Highlights

- Role-based access for Citizens, Officers, and Field Workers.
- JWT-based authentication using Spring Security.
- Complaint submission with GPS coordinates and photo evidence.
- Nearby complaint discovery using latitude, longitude, and radius.
- Officer workflow for assigning field workers and managing complaints.
- Worker task updates and completion submissions.
- AI-assisted comparison of before-and-after evidence using Gemini.
- GPS distance validation as part of the completion verification workflow.
- Manual officer override when automated verification needs review.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| User registration and login | Account creation and authentication through the backend. |
| Role-based dashboards | Separate application areas for citizens, officers, and workers. |
| Complaint reporting | Citizens can submit issue details, location coordinates, and a photograph. |
| Complaint tracking | Citizens can view the complaints they have submitted and follow their status. |
| Nearby issue discovery | Retrieve complaints around a geographic location using a radius. |
| Complaint upvoting | Citizens can upvote or toggle their support for nearby issues. |
| Worker assignment | Officers can assign complaints to field workers. |
| Task management | Workers can view assigned complaints and update their progress. |
| Completion evidence | Workers submit an after-photo and current GPS coordinates. |
| AI-assisted verification | Gemini helps assess before-and-after completion evidence. |
| Officer review | Officers can manually override a complaint status when required. |
| Map-based views | Leaflet supports geographic complaint visualization in the frontend. |

---

## 👥 User Roles

CivicFix has three primary user roles. Each role has a different responsibility in the complaint lifecycle.

| Role | Main Responsibilities |
|---|---|
| **CITIZEN** | Submit complaints with GPS and photo evidence, view personal complaints, discover nearby issues, and upvote issues. |
| **OFFICER** | Review complaints, view complaints geographically, assign field workers, manage users/workers, and override statuses when necessary. |
| **WORKER** | View assigned tasks, update task status, and submit completion details with a photograph and GPS coordinates. |

---

## 🏗️ System Architecture

The application follows a frontend-backend architecture. The React client communicates with the Spring Boot REST API, while the backend handles authentication, business logic, database operations, and Gemini integration.

```mermaid
flowchart TB
    U["Application Users"]
    subgraph Frontend["Frontend — React 18 + Vite"]
        C["Citizen Dashboard"]
        O["Officer Dashboard"]
        W["Worker Dashboard"]
        MAP["Leaflet Maps"]
        API["Axios API Client"]
    end

    subgraph Backend["Backend — Spring Boot 3.2"]
        SEC["Spring Security + JWT"]
        AUTH["Authentication APIs"]
        COMP["Complaint APIs"]
        ASSIGN["Assignment and Worker APIs"]
        VERIFY["Completion Verification Service"]
    end

    DB[("MySQL 8")]
    AI["Google Gemini 1.5 Flash API"]

    U --> C
    U --> O
    U --> W
    C --> MAP
    O --> MAP
    C --> API
    O --> API
    W --> API
    API --> AUTH
    API --> COMP
    API --> ASSIGN
    API --> VERIFY
    AUTH --> SEC
    COMP --> DB
    ASSIGN --> DB
    VERIFY --> AI
    VERIFY --> DB
```

### Architecture Responsibilities

| Layer | Responsibility |
|---|---|
| React frontend | User interface, role-specific pages, navigation, and user interactions. |
| Axios API layer | Sends HTTP requests from the frontend to backend endpoints. |
| Spring Boot backend | Implements REST APIs and application business logic. |
| Spring Security + JWT | Authenticates users and protects authorized operations. |
| Spring Data JPA | Handles persistence between backend entities and MySQL. |
| MySQL | Stores application data, including users and complaints. |
| Gemini API | Supports AI-assisted evaluation of submitted completion evidence. |
| Leaflet | Displays geographic complaint information in the frontend. |

---

## 🔄 Core Workflows

### 1. Citizen Complaint Reporting

```mermaid
flowchart TD
    A["Citizen creates an account / logs in"] --> B["Opens complaint reporting"]
    B --> C["Enters issue details"]
    C --> D["Adds photo and GPS coordinates"]
    D --> E["Submits complaint"]
    E --> F["Backend validates and stores complaint"]
    F --> G["Complaint becomes available for officer review"]
    G --> H["Citizen tracks complaint status"]
```

**Workflow summary:**

1. A citizen registers or logs in.
2. The citizen provides the complaint information.
3. The complaint is submitted with location and photo evidence.
4. The backend processes and stores the complaint.
5. The citizen can view their complaints and track their progress.

### 2. Officer Review and Worker Assignment

```mermaid
flowchart TD
    A["Officer logs in"] --> B["Views complaint dashboard"]
    B --> C["Reviews complaint details and location"]
    C --> D{"Assign a worker?"}
    D -->|Yes| E["Selects field worker and ETA"]
    E --> F["Assignment is submitted"]
    F --> G["Worker receives assigned task"]
    D -->|No| H["Complaint remains available for review"]
```

**Workflow summary:**

1. An officer accesses the officer dashboard.
2. The officer reviews submitted complaints.
3. The officer selects a suitable field worker.
4. The assignment is created with an estimated time of arrival (ETA).
5. The worker can access the assigned task.

### 3. Worker Task Completion

```mermaid
flowchart TD
    A["Worker logs in"] --> B["Views assigned tasks"]
    B --> C["Opens a task"]
    C --> D["Travels to complaint location"]
    D --> E["Completes the assigned work"]
    E --> F["Captures after-photo and current GPS"]
    F --> G["Submits completion"]
    G --> H["AI-assisted verification"]
    H --> I{"Verification successful?"}
    I -->|Yes| J["Complaint marked VERIFIED"]
    I -->|No / uncertain| K["Officer reviews and may override"]
```

**Workflow summary:**

1. A worker views the tasks assigned by an officer.
2. The worker updates the task status.
3. After completing the work, the worker captures a new photograph.
4. The worker submits the photograph and current GPS coordinates.
5. The backend initiates the completion verification workflow.
6. The result can be reviewed or overridden by an officer when needed.

---

## 🤖 AI-Assisted Completion Verification

CivicFix integrates the Google Gemini 1.5 Flash API into its complaint-completion workflow.

The purpose of this integration is to provide an additional evidence-checking step before a complaint is treated as successfully completed.

### Verification Flow

```mermaid
sequenceDiagram
    participant W as Field Worker
    participant API as Spring Boot Backend
    participant AI as Gemini API
    participant DB as MySQL
    participant O as Officer

    W->>API: Submit after-photo and current GPS
    API->>DB: Retrieve complaint and original evidence
    API->>AI: Request before/after evidence assessment
    AI-->>API: Return AI assessment
    API->>API: Validate GPS distance (< 100m)
    API->>API: Evaluate verification result
    alt Verification successful
        API->>DB: Update complaint as VERIFIED
        API-->>W: Verification result
    else Verification needs review
        API->>DB: Keep result available for review
        API-->>O: Officer review / override workflow
    end
```

### Verification Steps

1. **Original evidence:** The citizen submits a complaint with a before-photo.
2. **Assignment:** An officer assigns the complaint to a field worker.
3. **Completion evidence:** The worker uploads an after-photo and current GPS coordinates.
4. **AI assessment:** Gemini is used to assess the before-and-after photographs.
5. **Location validation:** The backend checks the distance between the complaint location and the worker's submitted coordinates. The documented verification threshold is less than 100 metres.
6. **Result handling:** Successful verification can mark the complaint as `VERIFIED`.
7. **Human oversight:** If automated verification fails or confidence is insufficient, an officer can review and override the status.

> **Important:** AI output is an assistive verification signal, not a substitute for accountable human review. The GPS threshold and verification decision should be validated against real-world deployment requirements.

---

## 🛠️ Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend framework | React 18 | Component-based user interface |
| Frontend build tool | Vite | Development server and production build tooling |
| Routing | React Router | Client-side navigation |
| HTTP client | Axios | Frontend-to-backend API communication |
| Mapping | Leaflet | Geographic complaint visualization |
| Notifications | React Hot Toast | User feedback and notifications |
| Backend framework | Spring Boot 3.2 | REST API and business logic |
| Security | Spring Security | Backend access control |
| Authentication | JWT | Token-based authentication |
| Persistence | Spring Data JPA | Database access and ORM |
| Database | MySQL 8 | Persistent application storage |
| AI integration | Google Gemini 1.5 Flash API | AI-assisted completion evidence assessment |
| Build tool | Maven | Backend dependency and build management |
| Languages | Java, JavaScript, SQL | Application development |

---

## 📁 Project Structure

The repository is organized into separate frontend and backend applications.

```text
Civic/
│
├── frontend/                         # React + Vite application
│   └── src/
│       ├── pages/
│       │   ├── auth/                 # LoginPage, RegisterPage
│       │   ├── citizen/              # Citizen Dashboard, Complaints, Map
│       │   ├── officer/              # Officer Dashboard, Complaints, Map, Users
│       │   └── worker/               # Worker Dashboard, Tasks
│       │
│       ├── components/
│       │   ├── common/               # Sidebar, PageLayout, StatCard, Button
│       │   └── complaint/            # ComplaintCard
│       │
│       ├── context/                  # StoreContext (global state)
│       ├── api/                      # Axios API methods by role
│       └── ...
│
├── backend/                          # Spring Boot application
│   └── src/main/java/com/civicfix/
│       ├── model/                    # User, Complaint
│       ├── repository/               # UserRepository, ComplaintRepository
│       ├── service/                  # UserService, ComplaintService, GeminiService
│       ├── controller/               # AuthController, ComplaintController
│       ├── dto/                      # Request and response DTOs
│       ├── security/                 # JwtUtil, JwtAuthFilter
│       └── config/                   # SecurityConfig, WebConfig
│
└── README.md
```

---

## 🚀 Getting Started

Follow these steps to run CivicFix locally.

### Prerequisites

Install the following before starting:

| Requirement | Version |
|---|---|
| Java JDK | 17 or later |
| Maven | 3.8 or later |
| Node.js | 18 or later |
| npm | Comes with Node.js |
| MySQL | 8.0 or later |
| Google Gemini API key | Required for AI verification |

Check your installations:

```bash
java -version
mvn -version
node -version
npm -version
mysql --version
```

### 1. Clone the Repository

```bash
git clone https://github.com/krishkantrai27/Civic.git
cd Civic
```

### 2. Configure MySQL

Start your MySQL server and create the application database:

```sql
CREATE DATABASE civicfix;
```

The application is configured to create/update tables automatically on startup, according to its JPA configuration.

### 3. Configure the Backend

Navigate to the backend directory:

```bash
cd backend
```

Create your local configuration file by copying the example:

```text
src/main/resources/application-local.properties.example
```

to:

```text
src/main/resources/application-local.properties
```

Update the database credentials, JWT secret, and Gemini API key in the local configuration file. See [Environment Configuration](#-environment-configuration).

Build and run the backend:

```bash
mvn clean install
mvn spring-boot:run
```

The backend runs at:

```text
http://localhost:8080
```

### 4. Configure the Frontend

Open a separate terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the Vite development server:

```bash
npm run dev
```

The frontend runs at:

```text
http://localhost:5173
```

### 5. Open the Application

Visit `http://localhost:5173` in your browser.

Make sure the backend and MySQL server are running before testing features that require API or database access.

---

## 🔐 Environment Configuration

Do not commit real credentials, API keys, or production secrets to GitHub.

Configure the backend using the local properties file or the environment variables supported by the application.

### Example `application-local.properties`

```properties
spring.datasource.username=YOUR_MYSQL_USERNAME
spring.datasource.password=YOUR_MYSQL_PASSWORD

app.jwt.secret=YOUR_256_BIT_JWT_SECRET_KEY
app.gemini.api.key=YOUR_GEMINI_API_KEY
```

### Environment Variable Names

| Variable | Purpose |
|---|---|
| `DB_USERNAME` | MySQL username |
| `DB_PASSWORD` | MySQL password |
| `JWT_SECRET` | Secret used for JWT signing |
| `GEMINI_API_KEY` | Google Gemini API key |

Use strong secrets and keep local configuration files out of version control.

---

## 🔌 API Reference

The following endpoints are exposed by the backend, grouped by responsibility.

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/register` | Register a user |
| `POST` | `/api/auth/login` | Authenticate and return a JWT |

### Citizen APIs

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/citizen/complaints` | Submit a complaint (multipart request) |
| `GET` | `/api/citizen/complaints` | Retrieve the citizen's complaints |
| `POST` | `/api/citizen/complaints/{id}/upvote` | Toggle an upvote |
| `GET` | `/api/complaints/nearby?lat=&lng=&radius=` | Find complaints near a location |

### Officer APIs

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/officer/complaints` | Retrieve complaints for officer management |
| `POST` | `/api/officer/complaints/{id}/assign` | Assign a field worker |
| `POST` | `/api/officer/complaints/{id}/override?status=` | Override a complaint status |
| `GET` | `/api/officer/workers` | Retrieve field workers |
| `GET` | `/api/officer/users` | Retrieve users |

### Worker APIs

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/worker/complaints` | Retrieve assigned tasks |
| `POST` | `/api/worker/complaints/{id}/complete?lat=&lng=` | Submit task completion |
| `PATCH` | `/api/worker/complaints/{id}/status?status=` | Update task status |

> **API note:** The tables summarize the routes documented by the project. Request bodies, multipart field names, response schemas, and authorization requirements should be checked against the corresponding controller and DTO implementations.

---

## 🛡️ Security Notes

- Authentication is handled by the backend using JWT.
- Spring Security protects backend routes and enforces access control.
- Keep JWT signing secrets and Gemini API keys private.
- Do not commit `application-local.properties` or other files containing credentials.
- Validate user input and uploaded files on the server.
- Apply appropriate authorization checks to every role-specific operation.
- Use HTTPS and production-grade secret management before public deployment.

---

## 🧰 Troubleshooting

| Problem | Things to check |
|---|---|
| Backend does not start | Confirm Java 17+ and Maven are installed. Check the application logs for configuration or dependency errors. |
| MySQL connection fails | Confirm MySQL is running, the `civicfix` database exists, and credentials are correct. |
| Frontend cannot reach backend | Confirm the backend is running on port `8080` and check the frontend API configuration and CORS settings. |
| Frontend dependencies fail | Confirm Node.js 18+ is installed, then retry `npm install`. |
| Login or protected APIs fail | Check JWT configuration, token handling, and the authenticated user's role. |
| Gemini verification fails | Confirm the Gemini API key is configured and valid, and check backend logs and API availability. |
| Map or location features do not work | Check browser location permissions and whether valid latitude/longitude values are available. |

---

## 🔭 Future Enhancements

Potential directions for extending CivicFix include:

- Real-time complaint status notifications.
- More advanced complaint prioritization and SLA monitoring.
- Analytics for recurring issues and geographic complaint hotspots.
- Improved duplicate complaint detection.
- Stronger audit trails for officer and worker actions.
- More detailed AI verification confidence reporting and evidence history.
- Automated testing for role-based access, complaint workflows, and verification.
- Production deployment with HTTPS, monitoring, and managed database infrastructure.

---

## 👨‍💻 Author

**Krish Kant Rai**

- GitHub: [@krishkantrai27](https://github.com/krishkantrai27)
- Portfolio: [krishkant.netlify.app](https://krishkant.netlify.app/)

---

## 📄 License

No license is specified in this README. Unless a license file is added to the repository, the project should be treated as having all rights reserved by its author.
