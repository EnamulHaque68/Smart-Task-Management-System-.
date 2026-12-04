&#x20;\<p align="center">
&#x20; \<img src="docs/images/bright1.png" alt="Bright Mind Ltd - TaskFlow" width="100%" />
\</p>

\<h1 align="center">Bright Mind Ltd — TaskFlow\</h1>

\<p align="center">
&#x20; \<strong>Smart Task & Project Management System\</strong>
\</p>

\<p align="center">   A Modern Full-Stack Platform for Project Planning, Task Management, Team Collaboration, and Productivity Analytics. \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Integration_Tests-39%20Passed-success?style=for-the-badge](https://img.shields.io/badge/Integration_Tests-39%20Passed-success?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Frontend-React%2018-61DAFB?style=for-the-badge&logo=react&logoColor=black](https://img.shields.io/badge/Frontend-React%2018-61DAFB?style=for-the-badge\&logo=react\&logoColor=black)" />   \<img src="[https://img.shields.io/badge/Backend-Node.js%20%2B%20Express-339933?style=for-the-badge&logo=nodedotjs&logoColor=white](https://img.shields.io/badge/Backend-Node.js%20%2B%20Express-339933?style=for-the-badge\&logo=nodedotjs\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Database-PostgreSQL%2018-4169E1?style=for-the-badge&logo=postgresql&logoColor=white](https://img.shields.io/badge/Database-PostgreSQL%2018-4169E1?style=for-the-badge\&logo=postgresql\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Build-Vite%206-646CFF?style=for-the-badge&logo=vite&logoColor=white](https://img.shields.io/badge/Build-Vite%206-646CFF?style=for-the-badge\&logo=vite\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/License-MIT-purple?style=for-the-badge](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)" /> \</p>

\<p align="center">   \<strong>Plan Smarter • Manage Better • Achieve More\</strong> \</p>

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [Installation and Setup](#-installation-and-setup)
- [Database Configuration](#-database-configuration)
- [Running the Application](#-running-the-application)
- [Application Modules](#-application-modules)
- [API Documentation](#-api-documentation)
- [Environment Variables](#-environment-variables)
- [Testing and Verification](#-testing-and-verification)
- [Deployment](#-deployment)
- [Security Considerations](#-security-considerations)
- [Known Limitations](#-known-limitations)
- [Troubleshooting](#-troubleshooting)
- [Future Improvements](#-future-improvements)
- [License](#-license)

---

## 🎯 Project Overview

**Bright Mind Ltd — Smart Task & Project Management System**, internally known as **TaskFlow**, is a modern full-stack web application designed to simplify project planning, task management, team collaboration, and productivity monitoring.

The application provides a centralized workspace where users can create and manage projects, organize tasks, assign responsibilities, monitor deadlines, and track project performance.

TaskFlow combines a React 18 frontend, a modular Node.js and Express REST API, and a PostgreSQL relational database.

### Project Objectives

- Centralize project and task management.
- Improve team productivity and collaboration.
- Organize tasks through an interactive Kanban board.
- Monitor project progress and completion.
- Identify overdue tasks and project risks.
- Provide database-driven dashboard analytics.
- Implement JWT-based authentication.
- Maintain user-specific project and task access.
- Deliver a modern and responsive user interface.

---

## ✨ Key Features

### 1. Authentication and User Management

- Modern split-screen login and registration interface.
- User registration and login.
- JWT-based stateless authentication.
- Password hashing using `bcryptjs`.
- Protected frontend routes.
- Backend authentication middleware.
- User profile management.
- Profile preference management.
- Password change functionality.
- Team member directory.
- Task assignment using authenticated user information.

### 2. Interactive Dashboard

The dashboard provides an overview of project and task activities using database-driven metrics.

**Dashboard Metrics:**

- Active Projects
- In Progress Tasks
- Completed Tasks
- Overdue Tasks

**Dashboard Capabilities:**

- Project progress breakdown.
- Task status summaries.
- Overdue task indicators.
- Recent projects.
- Urgent task overview.
- Productivity analytics.

### 3. Project Management

Complete project CRUD functionality.

**Project Operations:**

- Create projects.
- Retrieve project lists.
- View individual project details.
- Update project information.
- Delete projects.
- Search projects.
- Filter projects by status.
- Filter projects by priority.
- Sort projects using supported query parameters.
- Calculate task completion percentages.
- Track project ownership.

**Project Statuses:**

| Status      | Description                 |
| ----------- | --------------------------- |
| Not Started | Project has not started     |
| In Progress | Project is currently active |
| Completed   | Project has been completed  |
| At Risk     | Project requires attention  |

**Priority Levels:**

- Low
- Medium
- High

### 4. Kanban Task Management

An interactive three-column Kanban board for visual task management.

\<box-placeholder />

**Kanban Workflow:**

| Column      | Purpose                         |
| ----------- | ------------------------------- |
| TODO        | Tasks waiting to start          |
| IN PROGRESS | Tasks currently being worked on |
| COMPLETE    | Completed tasks                 |

**Task Management Features:**

- Create, read, update, and delete tasks.
- Advance task status using Start, Done, and Reopen actions.
- Display task counts.
- Task dependency indicators.
- Sub-task checklist tracking.
- Searchable team member selector.
- Color-coded team avatars.
- Kanban and Table/List view switching.
- Task filtering by project.
- Task filtering by status and priority.
- Task filtering by assignee.
- Keyword-based task search.

### 5. Team Collaboration

- Team member listing.
- Task assignment.
- User profile information.
- Internal messaging interface.
- Message history.
- Message creation.
- Support for message attachment metadata.

### 6. Calendar and Productivity Tools

The frontend includes dedicated pages for:

- Calendar View
- Analytics
- Reports
- Team Members
- Messages
- Settings
- Support

### 7. Validation and Error Handling

- Client-side form validation.
- Server-side validation using `express-validator`.
- Centralized validation middleware.
- Standardized API error responses.
- Field-level validation messages.
- Loading states.
- Empty states.
- Retry mechanisms.
- Centralized Express error handling.
- HTTP request logging through Morgan.

---

## 🏛 System Architecture

TaskFlow follows a modular three-tier application architecture.

### Architecture Diagram

```mermaid
flowchart TD

    subgraph Frontend["Frontend - React 18 + Vite"]
        UI["React Application"]
        Auth["Authentication"]
        Dashboard["Dashboard & Analytics"]
        Projects["Project Management"]
        Tasks["Kanban & Task Management"]
        Team["Team & Messages"]
        Other["Calendar, Reports & Settings"]

        UI --> Auth
        UI --> Dashboard
        UI --> Projects
        UI --> Tasks
        UI --> Team
        UI --> Other
    end

    subgraph Backend["Backend - Node.js + Express.js"]
        API["Express REST API"]
        Routes["Route Layer"]
        AuthMiddleware["JWT Authentication"]
        Validation["Validation Middleware"]
        Controllers["Controllers"]
        Services["Business Logic Services"]

        API --> Routes
        Routes --> AuthMiddleware
        AuthMiddleware --> Validation
        Validation --> Controllers
        Controllers --> Services
    end

    subgraph Database["PostgreSQL 18"]
        DB[("bright_mind_db")]
        Users["Users"]
        ProjectTable["Projects"]
        TaskTable["Tasks"]
        MessageTable["Messages"]

        DB --> Users
        DB --> ProjectTable
        DB --> TaskTable
        DB --> MessageTable
    end

    Frontend -->|"HTTP / REST"| API
    Services -->|"node-postgres / pg"| DB
```

### Request Processing Workflow

1. The user interacts with the React frontend.
2. The frontend sends an HTTP request to the backend.
3. Express routes direct the request to the appropriate endpoint.
4. JWT middleware validates protected requests.
5. Validation middleware checks incoming request data where configured.
6. Controllers process the request.
7. Services execute application business logic.
8. PostgreSQL processes database queries through the `pg` connection pool.
9. The backend returns a JSON response.
10. React updates the interface.

### Backend Architecture Layers

| Layer                  | Responsibility                                |
| ---------------------- | --------------------------------------------- |
| Routes                 | API endpoint definitions                      |
| Middleware             | Authentication, validation and error handling |
| Controllers            | HTTP request and response handling            |
| Services               | Application business logic                    |
| Database Configuration | PostgreSQL connection and query execution     |
| Migrations             | Database schema creation and updates          |
| Seeds                  | Initial demonstration data                    |

---

## 🛠 Technology Stack

| Category             | Technology          | Version / Purpose            |
| -------------------- | ------------------- | ---------------------------- |
| Frontend             | React               | 18.3.1                       |
| Build Tool           | Vite                | 6.0.7                        |
| Programming Language | JavaScript          | ES Modules                   |
| Routing              | React Router DOM    | 7.x                          |
| Icons                | Lucide React        | UI icons                     |
| Styling              | Vanilla CSS         | Custom design system         |
| Backend              | Node.js             | v24.22.0 in test environment |
| API Framework        | Express.js          | 4.21.2                       |
| Database             | PostgreSQL          | 18                           |
| Database Driver      | pg                  | 8.x                          |
| Authentication       | jsonwebtoken        | JWT                          |
| Password Security    | bcryptjs            | Password hashing             |
| Validation           | express-validator   | Request validation           |
| Security Headers     | Helmet              | HTTP security headers        |
| CORS                 | cors                | Cross-origin handling        |
| Logging              | Morgan              | HTTP request logging         |
| Configuration        | dotenv              | Environment variables        |
| Testing              | Node.js Test Runner | Integration testing          |
| Hosting              | Render              | Backend and PostgreSQL       |
| Hosting              | Vercel              | Frontend                     |

---

## 📁 Project Structure

```text
Smart Task & Project Management System/
│
├── client/
│   ├── public/
│   │   └── avatars/
│   │
│   ├── src/
│   │   ├── api/
│   │   │   ├── auth.js
│   │   │   ├── client.js
│   │   │   ├── dashboard.js
│   │   │   ├── messages.js
│   │   │   ├── projects.js
│   │   │   └── tasks.js
│   │   │
│   │   ├── components/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── layouts/
│   │   │
│   │   ├── pages/
│   │   │   ├── Analytics.jsx
│   │   │   ├── CalendarView.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── Messages.jsx
│   │   │   ├── Projects.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── Reports.jsx
│   │   │   ├── Settings.jsx
│   │   │   ├── Support.jsx
│   │   │   ├── Tasks.jsx
│   │   │   └── TeamMembers.jsx
│   │   │
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   │
│   ├── .env.production
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   ├── vercel.json
│   └── vite.config.js
│
├── server/
│   ├── migrations/
│   │   ├── 001_create_users_table.sql
│   │   ├── 002_create_projects_table.sql
│   │   ├── 003_create_tasks_table.sql
│   │   ├── 004_create_messages_table.sql
│   │   ├── 005_add_profile_fields_to_users.sql
│   │   ├── run-migrations.js
│   │   └── schema.sql
│   │
│   ├── seeds/
│   │   ├── run-seeds.js
│   │   └── seed_data.sql
│   │
│   ├── src/
│   │   ├── config/
│   │   │   ├── db.js
│   │   │   └── initDb.js
│   │   │
│   │   ├── controllers/
│   │   │   ├── authController.js
│   │   │   ├── dashboardController.js
│   │   │   ├── healthController.js
│   │   │   ├── messageController.js
│   │   │   ├── projectController.js
│   │   │   └── taskController.js
│   │   │
│   │   ├── middleware/
│   │   │   ├── authMiddleware.js
│   │   │   ├── errorMiddleware.js
│   │   │   └── validateMiddleware.js
│   │   │
│   │   ├── routes/
│   │   │   ├── authRoutes.js
│   │   │   ├── dashboardRoutes.js
│   │   │   ├── healthRoutes.js
│   │   │   ├── messageRoutes.js
│   │   │   ├── projectRoutes.js
│   │   │   └── taskRoutes.js
│   │   │
│   │   ├── services/
│   │   │   ├── authService.js
│   │   │   ├── dashboardService.js
│   │   │   ├── messageService.js
│   │   │   ├── projectService.js
│   │   │   └── taskService.js
│   │   │
│   │   ├── app.js
│   │   └── server.js
│   │
│   ├── test/
│   │   └── phase9_integration_test.js
│   │
│   ├── .env.example
│   ├── package.json
│   └── package-lock.json
│
├── docs/
│   ├── api-documentation.md
│   ├── auth-tests.http
│   ├── dashboard-tests.http
│   ├── phase9-test-report.md
│   ├── project-tests.http
│   └── task-tests.http
│
├── .gitignore
├── AI-USAGE-REPORT.md
├── DEPLOYMENT.md
├── package.json
├── render.yaml
└── README.md
```

---

## 📋 Prerequisites

Install the following software before running the project.

| Software   | Minimum Version         | Tested / Recommended              |
| ---------- | ----------------------- | --------------------------------- |
| Node.js    | 18+                     | 24.22.0                           |
| npm        | Compatible with Node.js | Bundled npm                       |
| PostgreSQL | 15+                     | 18                                |
| Git        | Recent version          | Latest                            |
| PowerShell | 5.1+                    | Windows PowerShell / PowerShell 7 |

Download:

- [Node.js](https://nodejs.org/)
- [PostgreSQL](https://www.postgresql.org/)
- [Git](https://git-scm.com/)
- [Visual Studio Code](https://code.visualstudio.com/)

---

## 🚀 Installation and Setup

### Step 1: Clone the Repository

```powershell
git clone <YOUR_GITHUB_REPOSITORY_URL>

cd "Smart Task & Project Management System"
```

If you already have the project ZIP, extract it and open the extracted project folder.

### Step 2: Configure Backend Environment

Navigate to the server directory:

```powershell
cd server
```

Create a local environment file:

```powershell
Copy-Item .env.example .env
```

Open `server/.env` and configure your local PostgreSQL credentials.

**Example Configuration:**

```env
PORT=5000
NODE_ENV=development
CLIENT_URL=http://localhost:5173

# PostgreSQL Configuration
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=YOUR_POSTGRES_PASSWORD
DB_NAME=bright_mind_db

# JWT Configuration
JWT_SECRET=REPLACE_WITH_A_STRONG_RANDOM_SECRET
JWT_EXPIRES_IN=7d
```

**Important:**

- Use your actual PostgreSQL password.
- Replace the example JWT secret with a strong random value.
- Do not expose real credentials in source control.
- Keep `.env.example` free of real secrets.

### Step 3: Install Backend Dependencies

From the `server` directory:

```powershell
npm.cmd install
```

### Step 4: Install Frontend Dependencies

Open another terminal at the project root:

```powershell
cd client
```

Install dependencies:

```powershell
npm.cmd install
```

---

## 🗄️ Database Configuration

TaskFlow uses PostgreSQL with the `pg` connection pool.

### Step 1: Create the Database

Open pgAdmin or PostgreSQL terminal.

Execute:

```sql
CREATE DATABASE bright_mind_db;
```

### Step 2: Verify Database Connection Settings

Check `server/.env`:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=YOUR_POSTGRES_PASSWORD
DB_NAME=bright_mind_db
```

### Step 3: Initialize Database

The backend contains an automatic initialization service in:

`server/src/config/initDb.js`

When the backend starts, it:

1. Checks the PostgreSQL connection.
2. Checks whether the `users` table exists.
3. Runs the five configured SQL migration files when the table is missing.
4. Seeds initial data after a fresh schema initialization.
5. Ensures certain profile and preference columns exist for an existing database.
6. Checks whether demo records need to be initialized.

### Manual Migration

You can also run migrations manually.

From the `server` directory:

```powershell
npm.cmd run migrate
```

Or:

```powershell
node migrations/run-migrations.js
```

### Manual Seeding

To execute the sample seed script:

```powershell
npm.cmd run seed
```

Or:

```powershell
node seeds/run-seeds.js
```

**Important:** Run the seed script only when appropriate. Review existing records before executing it against a database that already contains application data.

### Database Tables

The migration files define the following primary tables:

| Table      | Purpose                               |
| ---------- | ------------------------------------- |
| `users`    | User accounts and profile information |
| `projects` | Project information and ownership     |
| `tasks`    | Tasks, assignments, and task details  |
| `messages` | Internal messages                     |

The migration files also define associated constraints, indexes, relationships, and additional fields.

---

## 💻 Running the Application

TaskFlow runs as two separate development services.

### Option A: Run Backend

Open Terminal 1:

```powershell
cd server

npm.cmd run dev
```

Alternatively:

```powershell
npm.cmd start
```

Backend API:

```text
http://localhost:5000
```

Health Check:

```text
http://localhost:5000/api/health
```

### Option B: Run Frontend

Open Terminal 2:

```powershell
cd client

npm.cmd run dev
```

Frontend:

```text
http://localhost:5173
```

### Option C: Run from the Project Root

The root `package.json` includes convenience scripts.

Terminal 1:

```powershell
npm.cmd run server
```

Terminal 2:

```powershell
npm.cmd run client
```

These scripts start the backend and frontend independently.

### Application URLs

| Component        | URL                                |
| ---------------- | ---------------------------------- |
| React Frontend   | `http://localhost:5173`            |
| Express Backend  | `http://localhost:5000`            |
| API Health Check | `http://localhost:5000/api/health` |

---

## 🎮 Application Modules

### 1. Authentication

The application provides a split-screen login and registration interface.

Users can:

- Register a new account.
- Log in with email and password.
- Access protected pages.
- View their profile.
- Update profile information.
- Change their password.

### 2. Dashboard

The dashboard provides an overview of:

- Active projects.
- Tasks in progress.
- Completed tasks.
- Overdue tasks.
- Project progress.
- Recent projects.

### 3. Projects

The Projects module provides:

- Project creation.
- Project editing.
- Project deletion.
- Project searching.
- Status filtering.
- Priority filtering.
- Project progress monitoring.

### 4. Tasks

The Tasks module provides:

- Kanban board.
- Table/List view.
- Task creation.
- Task editing.
- Task deletion.
- Task status changes.
- Task assignment.
- Task dependency indicators.
- Sub-task checklist progress.

### 5. Team Members

The Team Members module displays user information used for collaboration and task assignment.

### 6. Messages

The Messages module provides a shared messaging interface backed by the messages API.

### 7. Calendar and Analytics

Additional frontend modules provide calendar, analytics, reporting, settings, and support interfaces.

---

## 🔐 Demo Account

The seed data includes demonstration accounts.

**Admin / Lead:**

```text
Email: demo@brightmind.com
Password: password123
```

Additional sample team accounts:

```text
sarah.wilson@brightmind.com
mike.fisher@brightmind.com
john.doe@brightmind.com
tanvir@brightmind.com
```

**Security Notice:** These are demonstration credentials. Change or remove default accounts before production deployment.

---

## 📡 API Documentation

TaskFlow exposes RESTful endpoints through the Express backend.

**Base URL:**

```text
http://localhost:5000/api
```

**Authentication Header:**

```http
Authorization: Bearer <JWT_TOKEN>
```

### 1. Health API

| Method | Endpoint  | Authentication | Description                          |
| ------ | --------- | -------------- | ------------------------------------ |
| GET    | `/health` | Public         | Checks API and database connectivity |

### 2. Authentication APIs

| Method | Endpoint                | Authentication | Description                                 |
| ------ | ----------------------- | -------------- | ------------------------------------------- |
| POST   | `/auth/register`        | Public         | Register a user                             |
| POST   | `/auth/login`           | Public         | Authenticate a user                         |
| POST   | `/auth/reset-password`  | Public         | Reset password using email and new password |
| GET    | `/auth/me`              | Protected      | Retrieve current user                       |
| GET    | `/auth/users`           | Protected      | Retrieve team members                       |
| PUT    | `/auth/profile`         | Protected      | Update user profile                         |
| PUT    | `/auth/change-password` | Protected      | Change current password                     |

**Note:** The current reset-password implementation does not use an email verification token. It must not be treated as a secure production password recovery workflow.

### 3. Dashboard APIs

| Method | Endpoint     | Authentication | Description                  |
| ------ | ------------ | -------------- | ---------------------------- |
| GET    | `/dashboard` | Protected      | Retrieve dashboard analytics |

### 4. Project APIs

| Method | Endpoint        | Authentication | Description              |
| ------ | --------------- | -------------- | ------------------------ |
| GET    | `/projects`     | Protected      | Retrieve projects        |
| POST   | `/projects`     | Protected      | Create project           |
| GET    | `/projects/:id` | Protected      | Retrieve project details |
| PUT    | `/projects/:id` | Protected      | Update project           |
| DELETE | `/projects/:id` | Protected      | Delete project           |

**Supported Project Filters:**

- `status`
- `priority`
- `search`
- `sortBy`
- `order`

### 5. Task APIs

| Method | Endpoint     | Authentication | Description           |
| ------ | ------------ | -------------- | --------------------- |
| GET    | `/tasks`     | Protected      | Retrieve tasks        |
| POST   | `/tasks`     | Protected      | Create task           |
| GET    | `/tasks/:id` | Protected      | Retrieve task details |
| PUT    | `/tasks/:id` | Protected      | Update task           |
| DELETE | `/tasks/:id` | Protected      | Delete task           |

**Supported Task Filters:**

- `projectId`
- `status`
- `priority`
- `assigneeId`
- `search`

### 6. Messaging APIs

| Method | Endpoint    | Authentication | Description       |
| ------ | ----------- | -------------- | ----------------- |
| GET    | `/messages` | Protected      | Retrieve messages |
| POST   | `/messages` | Protected      | Send a message    |

The GET endpoint supports a `limit` query parameter.

### Detailed API Documentation

For request payloads, response structures, validation rules, and API examples, see:

[`docs/api-documentation.md`](docs/api-documentation.md)

The repository also includes HTTP request files:

- `docs/auth-tests.http`
- `docs/dashboard-tests.http`
- `docs/project-tests.http`
- `docs/task-tests.http`

---

## ⚙️ Environment Variables

### Backend Configuration

Location:

`server/.env`

| Variable         | Description                      | Example                 |
| ---------------- | -------------------------------- | ----------------------- |
| `PORT`           | Backend port                     | `5000`                  |
| `NODE_ENV`       | Runtime environment              | `development`           |
| `CLIENT_URL`     | Frontend origin                  | `http://localhost:5173` |
| `DB_HOST`        | PostgreSQL host                  | `localhost`             |
| `DB_PORT`        | PostgreSQL port                  | `5432`                  |
| `DB_USER`        | Database username                | `postgres`              |
| `DB_PASSWORD`    | Database password                | Local password          |
| `DB_NAME`        | Database name                    | `bright_mind_db`        |
| `DATABASE_URL`   | Optional database connection URL | Provider URL            |
| `JWT_SECRET`     | JWT signing secret               | Strong random secret    |
| `JWT_EXPIRES_IN` | Token expiration                 | `7d`                    |

The database configuration supports either individual PostgreSQL connection settings or a `DATABASE_URL`.

### Frontend Configuration

Location:

`client/.env.production`

Example:

```env
VITE_API_URL=https://your-backend-domain.onrender.com
```

The frontend API client automatically appends `/api` to the configured backend origin.

Therefore, configure the backend URL without adding `/api`.

### Local Development Proxy

The Vite configuration proxies `/api` requests to:

```text
http://localhost:5000
```

When `VITE_API_URL` is not configured for local development, the frontend uses the Vite proxy.

---

## 🧪 Testing and Verification

TaskFlow includes an automated integration test suite covering authentication, authorization, validation, projects, tasks, filtering, and database health.

### Run Integration Tests

From the project root:

```powershell
cd server

npm.cmd test
```

Alternatively:

```powershell
node test/phase9_integration_test.js
```

### Test Coverage

| Test Category       | Verification                          |
| ------------------- | ------------------------------------- |
| Registration        | User account creation                 |
| Login               | Email and password authentication     |
| Password Validation | Invalid password handling             |
| Duplicate Email     | Duplicate registration prevention     |
| JWT Security        | Missing and malformed token handling  |
| Project CRUD        | Project create, read, update, delete  |
| Task CRUD           | Task create, read, update, delete     |
| Status Validation   | Invalid status handling               |
| Priority Validation | Invalid priority handling             |
| Task Filtering      | Project, status, priority and keyword |
| Dashboard           | Overdue task calculations             |
| Authorization       | Cross-user project and task isolation |
| ID Validation       | Invalid and missing records           |
| Database Health     | PostgreSQL connection                 |
| Error Handling      | Unknown endpoint response             |

### Reported Test Results

\<badge color="success">39 Passed · 0 Failed\</badge>

```text
===============================================================
       BRIGHT MIND TASKFLOW - INTEGRATION TEST SUMMARY
===============================================================

                 Total Tests : 39
                 Passed      : 39
                 Failed      : 0

                 Pass Rate   : 100%

===============================================================
```

### Build Frontend for Production

From the project root:

```powershell
cd client

npm.cmd run build
```

The optimized production bundle is generated inside:

```text
client/dist/
```

### Reported Production Build Results

The project test report records:

- 1,977 modules transformed.
- Successful Vite production build.
- CSS and JavaScript assets generated.
- Build completed in approximately 4.11 seconds.
- No reported build errors.

For detailed verification, see:

[`docs/phase9-test-report.md`](docs/phase9-test-report.md)

**Note:** The results above are recorded project test results, not a claim that tests have been rerun during this README revision.

---

## 🚀 Deployment

The project includes configuration for deploying the backend and database through Render and the frontend through Vercel.

### Deployment Architecture

| Component | Platform          | Technology        |
| --------- | ----------------- | ----------------- |
| Frontend  | Vercel            | React + Vite      |
| Backend   | Render            | Node.js + Express |
| Database  | Render PostgreSQL | PostgreSQL        |

### Step 1: Push Project to GitHub

```powershell
git add .

git commit -m "Prepare TaskFlow for deployment"

git push origin main
```

### Step 2: Create PostgreSQL Database

1. Open [Render Dashboard](https://dashboard.render.com/).
2. Select **New → PostgreSQL**.
3. Configure the database name:

```text
taskflow-db
```

Database name:

```text
bright_mind_db
```

4. Select the appropriate plan.
5. Create the database.
6. Copy the connection string.

### Step 3: Deploy Backend

1. Select **New → Web Service**.
2. Connect your GitHub repository.
3. Configure the following:

| Setting        | Value                |
| -------------- | -------------------- |
| Root Directory | `server`             |
| Runtime        | Node                 |
| Build Command  | `npm install`        |
| Start Command  | `node src/server.js` |

Configure these environment variables:

```env
NODE_ENV=production
PORT=5000
DATABASE_URL=YOUR_RENDER_DATABASE_URL
JWT_SECRET=YOUR_STRONG_RANDOM_SECRET
JWT_EXPIRES_IN=7d
CLIENT_URL=https://your-frontend-domain.vercel.app
```

The repository includes a `render.yaml` deployment configuration.

### Step 4: Deploy Frontend

1. Open [Vercel](https://vercel.com/).
2. Import your GitHub repository.
3. Set the Root Directory to `client`.
4. Select Vite as the framework.
5. Configure:

```env
VITE_API_URL=https://your-backend-domain.onrender.com
```

6. Deploy the application.

### Step 5: Verify Deployment

Backend health check:

```text
https://your-backend-domain.onrender.com/api/health
```

Frontend:

```text
https://your-frontend-domain.vercel.app
```

Verify the following:

- Login and registration.
- Dashboard loading.
- Project creation and editing.
- Task creation and status updates.
- Team member listing.
- Messaging functionality.
- Database connectivity.

### Deployment Documentation

For the repository-specific deployment configuration, see:

- [`DEPLOYMENT.md`](DEPLOYMENT.md)
- [`render.yaml`](render.yaml)

---

## 🔒 Security Considerations

TaskFlow includes several application security mechanisms:

- Password hashing using `bcryptjs`.
- JWT-based authentication.
- Protected API routes.
- Server-side request validation.
- Parameterized PostgreSQL queries.
- Helmet security headers.
- Centralized error handling.
- User-specific project and task authorization.

### Production Security Requirements

The current source code also has several areas that should be improved before production:

1. **JWT Secret:** The authentication code contains a hardcoded fallback secret. Remove the fallback and require a securely configured environment variable.
2. **CORS:** The current Express CORS callback permits origins beyond the configured allowlist. Replace it with strict origin validation.
3. **Password Reset:** The public reset-password endpoint changes a password using an email address and new password without a verified recovery token. Implement a secure, time-limited email verification workflow.
4. **Demo Accounts:** Change or remove default demonstration credentials.
5. **Environment Files:** Ensure real `.env` files and credentials are never committed or distributed.
6. **Rate Limiting:** Add rate limiting to authentication and password-related endpoints.
7. **HTTPS:** Require HTTPS for production frontend and backend communication.

**Important:** JWT authentication and user-specific authorization are implemented, but a complete role-based authorization policy should be separately verified and enforced before describing the application as a fully role-based access-control system.

---

## ⚠️ Known Limitations

The following limitations are documented in the current project.

### 1. Google OAuth

The Google sign-in button is simulated for the assignment demonstration.

A real Google authentication workflow requires Google Cloud Console OAuth credentials and backend/frontend OAuth integration.

### 2. Password Recovery

A reset-password API endpoint exists, but it does not implement a verified email recovery workflow.

SMTP/Nodemailer integration and secure reset-token verification are not implemented in the current flow.

### 3. Automated Browser Testing

Playwright headless browser-driver downloads were restricted in the original offline sandbox environment.

Manual frontend verification was documented separately from the automated backend integration tests.

### 4. Production Hardening

Additional security improvements, monitoring, rate limiting, and deployment validation are required before using the application in a production business environment.

---

## 🔧 Troubleshooting

### 1. npm.ps1 Cannot Be Loaded

**Problem:** PowerShell blocks npm scripts because of its execution policy.

**Solution:**

Use:

```powershell
npm.cmd install

npm.cmd run dev
```

For backend:

```powershell
npm.cmd run start
```

### 2. PostgreSQL Connection Failed

Check:

- PostgreSQL service is running.
- Host and port are correct.
- Database exists.
- Username and password are correct.
- Backend `.env` values are correct.

Test the connection:

```powershell
psql -U postgres -h localhost -p 5432
```

### 3. Database Does Not Exist

Create the database:

```sql
CREATE DATABASE bright_mind_db;
```

Then run the migrations:

```powershell
cd server

npm.cmd run migrate
```

### 4. Backend API Is Not Responding

Check whether port 5000 is occupied:

```powershell
netstat -ano | findstr :5000
```

Check the backend terminal for startup and database errors.

### 5. Frontend Cannot Connect to Backend

Verify:

- Backend is running.
- Frontend API configuration is correct.
- `VITE_API_URL` does not contain an extra `/api`.
- Vite proxy is configured correctly for local development.
- Backend CORS configuration allows the frontend origin.

### 6. Vite Build Fails

Reinstall dependencies:

```powershell
cd client

npm.cmd install

npm.cmd run build
```

### 7. Integration Tests Fail

Make sure PostgreSQL is running and the backend test environment can connect to the database.

Then run:

```powershell
cd server

npm.cmd test
```

---

## 🔮 Future Improvements

Potential future enhancements include:

- Real Google OAuth integration.
- Secure email-based password recovery.
- Advanced role-based access control.
- Real-time team notifications.
- Enhanced collaboration features.
- Advanced project reporting.
- More comprehensive analytics.
- Automated browser testing.
- Audit logs and activity history.
- Production monitoring and observability.
- Improved deployment automation.

---

## 📄 License

The project declares the MIT License in its package metadata.

To complete the repository licensing documentation, add a standard MIT `LICENSE` file at the project root.

---

## 👨‍💻 Project

**Bright Mind Ltd — TaskFlow**

A modern full-stack task and project management platform built to improve productivity, transparency, and team collaboration.

\<p align="center">   \<strong>Built with ❤️ for smarter project management.\</strong> \</p>

\<p align="center">   Plan Smarter • Collaborate Better • Deliver Faster \</p>
