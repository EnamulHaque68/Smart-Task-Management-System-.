&#x20;\<p align="center">
&#x20; \<img src="docs/images/bright1.png" alt="Bright Mind Ltd - TaskFlow Smart Task and Project Management System" width="100%" />
\</p>

\<h1 align="center">Bright Mind Ltd — TaskFlow\</h1>

\<p align="center">
&#x20; \<strong>Smart Task & Project Management System\</strong>
\</p>

\<p align="center">
&#x20; A Modern Full-Stack Platform for Project Planning, Task Management, Team Collaboration, and Productivity Analytics.
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Build-Passing-brightgreen?style=for-the-badge](https://img.shields.io/badge/Build-Passing-brightgreen?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Tests-39%20Passed-success?style=for-the-badge](https://img.shields.io/badge/Tests-39%20Passed-success?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge\&logo=react\&logoColor=black)" />
&#x20; \<img src="[https://img.shields.io/badge/Node.js-24-339933?style=for-the-badge&logo=nodedotjs&logoColor=white](https://img.shields.io/badge/Node.js-24-339933?style=for-the-badge\&logo=nodedotjs\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/PostgreSQL-18-4169E1?style=for-the-badge&logo=postgresql&logoColor=white](https://img.shields.io/badge/PostgreSQL-18-4169E1?style=for-the-badge\&logo=postgresql\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/License-MIT-purple?style=for-the-badge](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)" />
\</p>

\<p align="center">
&#x20; \<strong>Plan Smarter • Manage Better • Achieve More\</strong>
\</p>

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [Installation and Setup](#-installation-and-setup)
- [Database Setup](#-database-setup)
- [Running the Application](#-running-the-application)
- [Application Walkthrough](#-application-walkthrough)
- [API Reference](#-api-reference)
- [Environment Configuration](#-environment-configuration)
- [Testing and Verification](#-testing-and-verification)
- [Deployment](#-deployment)
- [Known Limitations](#-known-limitations)
- [Troubleshooting](#-troubleshooting)
- [Future Improvements](#-future-improvements)
- [License](#-license)

---

## 🎯 Project Overview

**Bright Mind Ltd — Smart Task & Project Management System**, internally known as **TaskFlow**, is a modern full-stack web application designed to simplify project planning, task tracking, team collaboration, and productivity management.

The platform provides an integrated workspace where users can organize projects, assign tasks, monitor progress, track deadlines, and analyze project performance through a centralized dashboard.

Built with React 18, Vite, Node.js, Express.js, and PostgreSQL 18, TaskFlow combines a responsive frontend with a modular REST API and relational database architecture.

### Project Objectives

- Centralize project and task management.
- Improve team collaboration and accountability.
- Track project progress and task completion.
- Identify overdue tasks and project risks.
- Provide meaningful productivity analytics.
- Maintain secure authentication and authorization.
- Deliver a clean, responsive, and user-friendly interface.

---

## ✨ Key Features

### 1. Authentication and User Management

- Modern split-screen authentication interface.
- User registration and login.
- JWT-based stateless authentication.
- Secure password hashing using `bcryptjs`.
- Protected frontend routes.
- Backend authentication middleware.
- User profile management.
- Team member listing and assignment.
- Role information associated with user accounts.

### 2. Interactive TaskFlow Dashboard

The dashboard provides a centralized overview of project and task activities.

**Dashboard Metrics:**

- Active Projects
- In Progress Tasks
- Completed Tasks
- Overdue Tasks

**Dashboard Analytics:**

- Project progress breakdown.
- Task status summaries.
- Priority-based task distribution.
- Recent projects.
- Urgent and overdue task lists.
- Database-driven productivity metrics.

### 3. Project Management

Complete project lifecycle management with CRUD operations.

**Project Capabilities:**

- Create new projects.
- View project details.
- Update project information.
- Delete projects.
- Search projects by multiple attributes.
- Filter projects by status and priority.
- Calculate project completion percentage.
- Track total and completed tasks.
- Enforce server-side project ownership authorization.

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

### 4. Kanban Task Board and Sprint Tracking

An interactive three-column Kanban board for managing task workflows.

**Kanban Columns:**

| Column      | Purpose                         |
| ----------- | ------------------------------- |
| TODO        | Tasks waiting to start          |
| IN PROGRESS | Tasks currently being worked on |
| COMPLETE    | Finished tasks                  |

**Task Management Capabilities:**

- Create, view, update, and delete tasks.
- Advance task status using Start, Done, and Reopen actions.
- Display task counts by status.
- Track task dependencies.
- Maintain sub-task checklist progress.
- Assign tasks to team members.
- Search team members through an assignee selector.
- Display color-coded avatars.
- Switch between Kanban Board and Table/List views.
- Filter tasks by project, status, priority, assignee, and search keyword.

### 5. Task Validation and Error Handling

- Client-side input validation.
- Server-side validation using `express-validator`.
- Centralized validation error formatting.
- Accessible error alerts.
- Field-level validation messages.
- Loading indicators and skeleton states.
- Helpful empty states.
- Retry mechanisms for failed requests.
- Consistent API error responses.

### 6. Team Collaboration

- Team member directory.
- Task assignment.
- User-specific project access.
- Team member identification.
- Internal messaging interface.

### 7. Calendar and Productivity Tools

- Calendar-based task and project overview.
- Analytics dashboard.
- Reports interface.
- Productivity monitoring.
- User settings and preferences.
- Support interface.

---

## 🏛 System Architecture

TaskFlow follows a modular three-tier architecture.

The frontend communicates with the Express REST API, while the backend handles authentication, validation, business logic, and database operations.

### Architecture Diagram

```mermaid
flowchart TD

    subgraph Frontend["Frontend - React 18 + Vite"]
        UI["React Application"]
        AuthUI["Authentication"]
        Dashboard["Dashboard & Analytics"]
        ProjectsUI["Project Management"]
        TasksUI["Kanban & Task Management"]
        TeamUI["Team & Messages"]
        OtherUI["Calendar, Reports & Settings"]

        UI --> AuthUI
        UI --> Dashboard
        UI --> ProjectsUI
        UI --> TasksUI
        UI --> TeamUI
        UI --> OtherUI
    end

    subgraph Backend["Backend - Node.js + Express"]
        API["Express REST API"]
        Routes["API Routes"]
        Middleware["Authentication & Validation Middleware"]
        Controllers["Controllers"]
        Services["Business Logic Services"]
        API --> Routes
        Routes --> Middleware
        Middleware --> Controllers
        Controllers --> Services
    end

    subgraph Database["PostgreSQL 18"]
        DB[("bright_mind_db")]
        Users["Users"]
        Projects["Projects"]
        Tasks["Tasks"]
        Messages["Messages"]

        DB --> Users
        DB --> Projects
        DB --> Tasks
        DB --> Messages
    end

    Frontend -->|"HTTP / REST API"| API
    Services -->|"node-postgres / pg"| DB
```

### Request Processing Workflow

1. A user interacts with the React frontend.
2. The frontend sends an HTTP request to the Express API.
3. Express routes direct the request to the appropriate controller.
4. Authentication middleware validates protected requests.
5. Validation middleware checks incoming data.
6. Controllers invoke the relevant business logic services.
7. Services execute database queries through the PostgreSQL connection pool.
8. PostgreSQL returns the requested data.
9. The backend sends a structured JSON response.
10. React updates the user interface.

---

## 🛠 Technology Stack

| Layer             | Technology           | Purpose                           |
| ----------------- | -------------------- | --------------------------------- |
| Frontend          | React 18             | Component-based UI                |
| Build Tool        | Vite                 | Development and production builds |
| Routing           | React Router DOM v6  | Client-side navigation            |
| Icons             | Lucide React         | Interface icons                   |
| Styling           | Vanilla CSS          | Custom design system              |
| Backend           | Node.js              | JavaScript runtime                |
| API Framework     | Express.js 4         | REST API                          |
| Database          | PostgreSQL 18        | Relational data storage           |
| Database Driver   | node-postgres (`pg`) | Database connectivity             |
| Authentication    | JSON Web Token       | Stateless authentication          |
| Password Security | bcryptjs             | Password hashing                  |
| Validation        | express-validator    | Request validation                |
| Security Headers  | Helmet               | HTTP security headers             |
| Cross-Origin      | CORS                 | Cross-origin request handling     |
| Logging           | Morgan               | HTTP request logging              |
| Configuration     | dotenv               | Environment configuration         |
| Testing           | Node.js Test Runner  | Automated integration tests       |
| Version Control   | Git                  | Source control                    |
| Frontend Hosting  | Vercel               | Static frontend deployment        |
| Backend Hosting   | Render               | Node.js deployment                |
| Database Hosting  | Render PostgreSQL    | Managed database                  |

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
│   ├── package.json
│   ├── vite.config.js
│   └── vercel.json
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
│   │   ├── routes/
│   │   ├── services/
│   │   ├── app.js
│   │   └── server.js
│   │
│   ├── test/
│   │   └── phase9_integration_test.js
│   │
│   ├── .env.example
│   └── package.json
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
├── DEPLOYMENT.md
├── render.yaml
├── package.json
└── README.md
```

---

## 📋 Prerequisites

Install the following software before starting the project.

| Software   | Minimum Version         | Recommended  | Verification                |
| ---------- | ----------------------- | ------------ | --------------------------- |
| Node.js    | 18+                     | 24.x         | `node -v`                   |
| npm        | Bundled with Node.js    | 10+          | `npm -v`                    |
| PostgreSQL | 15+                     | 18.x         | `psql --version`            |
| Git        | Any recent version      | Latest       | `git --version`             |
| PowerShell | Windows PowerShell 5.1+ | PowerShell 7 | `$PSVersionTable.PSVersion` |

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

If you already downloaded the ZIP file, extract it and open the project root directory.

### Step 2: Configure Backend Environment

Navigate to the backend:

```powershell
cd server
```

Create your local environment file:

```powershell
Copy-Item .env.example .env
```

Open `server/.env` and configure your PostgreSQL credentials.

**Environment Configuration:**

```env
PORT=5000
NODE_ENV=development
CLIENT_URL=http://localhost:5173

# PostgreSQL Database
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD="YOUR_POSTGRES_PASSWORD"
DB_NAME=bright_mind_db

# JWT Authentication
JWT_SECRET=REPLACE_WITH_A_LONG_RANDOM_SECRET
JWT_EXPIRES_IN=7d
```

**Important:**

- Replace the database password with your actual PostgreSQL password.
- Generate a strong, random JWT secret.
- Never commit `.env` files or production credentials to GitHub.
- Keep `.env.example` as a credentials-free configuration template.

### Step 3: Install Backend Dependencies

From the `server` directory:

```powershell
npm.cmd install
```

### Step 4: Install Frontend Dependencies

Open another terminal or return to the project root:

```powershell
cd client
```

Install dependencies:

```powershell
npm.cmd install
```

---

## 🗄️ Database Setup

TaskFlow uses PostgreSQL 18 with the `pg` connection pool.

### Step 1: Create PostgreSQL Database

Open pgAdmin or PostgreSQL terminal.

Execute:

```sql
CREATE DATABASE bright_mind_db;
```

### Step 2: Verify Database Configuration

Check the following values in `server/.env`:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=YOUR_POSTGRES_PASSWORD
DB_NAME=bright_mind_db
```

### Step 3: Initialize Database Schema

The backend includes an automatic database initialization service.

When the backend starts:

- It checks the PostgreSQL connection.
- It checks whether the required tables exist.
- It executes the existing SQL migrations when the schema is missing.
- It seeds initial demo data when initializing a new database.
- It verifies the database structure.

You can also run the migration runner manually.

From the `server` directory:

```powershell
node migrations/run-migrations.js
```

### Step 4: Seed Sample Data

For manual sample-data seeding:

```powershell
node seeds/run-seeds.js
```

The project includes sample users, projects, and tasks.

**Note:** Avoid repeatedly running seed scripts against an existing database unless you have checked their behavior and current records.

### Database Tables

The migration files define the following primary tables:

| Table      | Purpose                               |
| ---------- | ------------------------------------- |
| `users`    | User accounts and profile information |
| `projects` | Project details and ownership         |
| `tasks`    | Task records and assignments          |
| `messages` | Internal messaging records            |

Additional indexes, constraints, foreign keys, and profile fields are defined in the SQL migration files.

---

## 💻 Running the Application

TaskFlow runs as two independent development services.

### Option A: Start Backend Server

Open Terminal 1:

```powershell
cd server

npm.cmd start
```

Or:

```powershell
node src/server.js
```

\<badge color="success">Backend\</badge>

```text
http://localhost:5000
```

Health Check:

```text
http://localhost:5000/api/health
```

### Option B: Start Frontend Application

Open Terminal 2:

```powershell
cd client

npm.cmd run dev
```

Or:

```powershell
node node_modules/vite/bin/vite.js
```

\<badge color="success">Frontend\</badge>

```text
http://localhost:5173
```

### Option C: Start Both Services from Project Root

The root `package.json` provides convenience scripts.

Open two separate terminals in the project root.

Terminal 1:

```powershell
npm.cmd run server
```

Terminal 2:

```powershell
npm.cmd run client
```

### Application URLs

| Service          | URL                                |
| ---------------- | ---------------------------------- |
| Frontend         | `http://localhost:5173`            |
| Backend API      | `http://localhost:5000`            |
| API Health Check | `http://localhost:5000/api/health` |

---

## 🎮 Application Walkthrough

### 1. Authentication

The application opens with a modern split-screen login experience.

- Register a new account.
- Log in using email and password.
- Use the demo credentials for local evaluation.
- Access protected application pages after authentication.

### 2. Dashboard

The dashboard provides a summary of:

- Total and active projects.
- Task completion status.
- Overdue tasks.
- Project progress.
- Recent project activities.

### 3. Projects

Users can:

- Create projects.
- Edit project information.
- Delete their own projects.
- Search and filter projects.
- Monitor project completion.

### 4. Tasks and Kanban

Users can:

- Create tasks.
- Assign team members.
- Change task status.
- Track dependencies.
- Manage sub-task checklists.
- Filter and search tasks.
- Switch between Kanban and List views.

### 5. Team and Collaboration

The application provides:

- Team member listing.
- Task assignment.
- Internal messaging interface.
- Team-related information.

### 6. Calendar, Analytics and Reports

Additional application pages provide calendar views, analytics, reporting, settings, and support interfaces.

---

## 🔐 Demo Credentials

The project includes a sample account for local demonstration.

| Account      | Email                 | Password      |
| ------------ | --------------------- | ------------- |
| Admin / Lead | `demo@brightmind.com` | `password123` |

Sample team email addresses included in the original seed data:

- `sarah.wilson@brightmind.com`
- `mike.fisher@brightmind.com`
- `john.doe@brightmind.com`
- `tanvir@brightmind.com`

**Security Notice:** These credentials are intended for local demonstration only. Do not use default demo passwords in a production environment.

---

## 📡 API Reference

TaskFlow provides a RESTful API for authentication, project management, task management, and dashboard analytics.

**Base URL:**

```text
http://localhost:5000/api
```

**Authentication Scheme:**

```http
Authorization: Bearer <JWT_TOKEN>
```

### 1. System Health

| Method | Endpoint  | Authentication | Description                          |
| ------ | --------- | -------------- | ------------------------------------ |
| GET    | `/health` | No             | Checks API and database connectivity |

### 2. Authentication and Users

| Method | Endpoint         | Authentication | Description                  |
| ------ | ---------------- | -------------- | ---------------------------- |
| POST   | `/auth/register` | No             | Register a new account       |
| POST   | `/auth/login`    | No             | Authenticate and receive JWT |
| GET    | `/auth/me`       | Yes            | Retrieve authenticated user  |
| GET    | `/auth/users`    | Yes            | Retrieve team members        |

### 3. Dashboard

| Method | Endpoint     | Authentication | Description                  |
| ------ | ------------ | -------------- | ---------------------------- |
| GET    | `/dashboard` | Yes            | Retrieve dashboard analytics |

### 4. Project Management

| Method | Endpoint        | Authentication | Description              |
| ------ | --------------- | -------------- | ------------------------ |
| GET    | `/projects`     | Yes            | Retrieve projects        |
| POST   | `/projects`     | Yes            | Create project           |
| GET    | `/projects/:id` | Yes            | Retrieve project details |
| PUT    | `/projects/:id` | Yes            | Update project           |
| DELETE | `/projects/:id` | Yes            | Delete project           |

**Supported Project Filters:**

- `status`
- `priority`
- `search`

### 5. Task Management

| Method | Endpoint     | Authentication | Description           |
| ------ | ------------ | -------------- | --------------------- |
| GET    | `/tasks`     | Yes            | Retrieve tasks        |
| POST   | `/tasks`     | Yes            | Create task           |
| GET    | `/tasks/:id` | Yes            | Retrieve task details |
| PUT    | `/tasks/:id` | Yes            | Update task           |
| DELETE | `/tasks/:id` | Yes            | Delete task           |

**Supported Task Query Parameters:**

- `projectId`
- `status`
- `priority`
- `assigneeId`
- `search`

### API Documentation

For detailed request bodies, validation rules, response examples, and error handling, see:

[`docs/api-documentation.md`](docs/api-documentation.md)

The repository also contains HTTP request collections for testing authentication, dashboard, project, and task APIs.

---

## ⚙️ Environment Configuration

### Backend Environment Variables

Location:

`server/.env`

| Variable         | Description                               | Example                 |
| ---------------- | ----------------------------------------- | ----------------------- |
| `PORT`           | Backend server port                       | `5000`                  |
| `NODE_ENV`       | Runtime environment                       | `development`           |
| `CLIENT_URL`     | Frontend origin                           | `http://localhost:5173` |
| `DB_HOST`        | PostgreSQL host                           | `localhost`             |
| `DB_PORT`        | PostgreSQL port                           | `5432`                  |
| `DB_USER`        | Database username                         | `postgres`              |
| `DB_PASSWORD`    | Database password                         | Local password          |
| `DB_NAME`        | Database name                             | `bright_mind_db`        |
| `DATABASE_URL`   | Optional cloud database connection string | Provider URL            |
| `JWT_SECRET`     | Token signing secret                      | Strong random secret    |
| `JWT_EXPIRES_IN` | Token expiration                          | `7d`                    |

The application supports either individual PostgreSQL connection variables or a `DATABASE_URL` connection string.

### Frontend Environment

Location:

`client/.env.production`

Example:

```env
VITE_API_URL=https://your-backend-domain.com
```

The repository currently contains a production API URL configuration. Replace it with your own backend URL when deploying another environment.

---

## 🧪 Testing and Verification

TaskFlow includes an automated integration test suite covering authentication, authorization, project operations, task operations, database health, and validation.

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

| Test Category          | Coverage                                       |
| ---------------------- | ---------------------------------------------- |
| Registration and Login | Account creation and authentication            |
| Password Validation    | Password and duplicate email validation        |
| JWT Security           | Missing and malformed token handling           |
| Project CRUD           | Create, read, update operations                |
| Task CRUD              | Create, read, update operations                |
| Status Validation      | Project and task status validation             |
| Priority Validation    | Priority validation                            |
| Task Filtering         | Project, status, priority, and keyword filters |
| Dashboard              | Overdue calculation and database consistency   |
| Authorization          | Cross-user data isolation                      |
| ID Validation          | Invalid and missing records                    |
| Health Check           | API and database connectivity                  |
| Error Handling         | Unknown endpoint responses                     |

### Reported Integration Test Results

\<badge color="success">39 Passed / 0 Failed\</badge>

```text
===============================================================
       BRIGHT MIND TASKFLOW - TEST EXECUTION SUMMARY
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

The optimized production files are generated in:

```text
client/dist/
```

### Production Build Verification

The project's recorded build report includes:

- 1,977 transformed modules.
- Optimized CSS and JavaScript assets.
- Successful Vite production build.
- No reported JSX syntax or broken import errors.

See [`docs/phase9-test-report.md`](docs/phase9-test-report.md) for the detailed test report.

---

## 🚀 Deployment

TaskFlow includes deployment configuration for a cloud-hosted frontend and backend.

### Deployment Architecture

| Component | Hosting Platform | Service            |
| --------- | ---------------- | ------------------ |
| Frontend  | Vercel           | React + Vite       |
| Backend   | Render           | Node.js + Express  |
| Database  | Render           | Managed PostgreSQL |

### Step 1: Push Project to GitHub

```powershell
git add .

git commit -m "Prepare TaskFlow for deployment"

git push origin main
```

### Step 2: Create PostgreSQL Database on Render

1. Open [Render Dashboard](https://dashboard.render.com/).
2. Select **New → PostgreSQL**.
3. Set the database name to `taskflow-db`.
4. Set the database name to `bright_mind_db`.
5. Create the database.
6. Copy the connection string for backend configuration.

### Step 3: Deploy Backend

1. Select **New → Web Service**.
2. Connect your GitHub repository.
3. Configure:

| Setting        | Value                |
| -------------- | -------------------- |
| Root Directory | `server`             |
| Runtime        | Node                 |
| Build Command  | `npm install`        |
| Start Command  | `node src/server.js` |

Configure environment variables:

```env
NODE_ENV=production
PORT=5000
DATABASE_URL=YOUR_RENDER_POSTGRESQL_URL
JWT_SECRET=YOUR_STRONG_RANDOM_SECRET
JWT_EXPIRES_IN=7d
```

The backend includes database initialization logic that can automatically initialize missing schema and seed initial records when the database is empty.

### Step 4: Deploy Frontend on Vercel

1. Open [Vercel](https://vercel.com/).
2. Import your GitHub repository.
3. Select `client` as the Root Directory.
4. Select Vite as the framework.
5. Configure the environment variable:

```env
VITE_API_URL=https://your-backend-domain.onrender.com
```

6. Deploy the frontend.

### Step 5: Verify Deployment

Check the backend:

```text
https://your-backend-domain.onrender.com/api/health
```

Then open the Vercel frontend URL and verify login, dashboard, projects, and task functionality.

**Deployment Documentation:** See [`DEPLOYMENT.md`](DEPLOYMENT.md) and [`render.yaml`](render.yaml) for the repository's deployment configuration.

---

## ⚠️ Known Limitations

The following limitations are documented in the current project.

### 1. Google OAuth

The Google sign-in button is simulated for the assignment demonstration.

Production Google authentication requires Google Cloud Console OAuth client configuration and actual OAuth integration.

### 2. Password Reset

Email-based password reset functionality using SMTP/Nodemailer is not enabled in the current project.

### 3. Automated Browser Testing

Playwright browser-driver downloads were restricted in the original offline sandbox environment.

Manual verification was performed using Chrome/Edge, and the backend integration test suite was executed separately.

---

## 🔧 Troubleshooting

### 1. npm.ps1 Cannot Be Loaded

**Problem:** PowerShell blocks npm scripts due to its execution policy.

**Solution:**

Use the Windows command wrapper:

```powershell
npm.cmd install
npm.cmd run dev
```

For backend tests:

```powershell
npm.cmd test
```

### 2. PostgreSQL Connection Failed

Check:

- PostgreSQL service is running.
- Database name is correct.
- Username and password are correct.
- PostgreSQL port is correct.
- `server/.env` contains the correct settings.

Test the database connection:

```powershell
psql -U postgres -h localhost -p 5432
```

### 3. Database Does Not Exist

Create it manually:

```sql
CREATE DATABASE bright_mind_db;
```

Then start the backend or run the migration command.

### 4. Backend API Is Not Responding

Check whether port 5000 is available:

```powershell
netstat -ano | findstr :5000
```

Check the backend terminal for database connection errors.

### 5. Frontend Cannot Connect to Backend

Verify:

- Backend is running.
- API base URL is correct.
- `CLIENT_URL` matches the frontend origin.
- CORS configuration permits the frontend origin.
- Frontend environment configuration points to the correct API.

### 6. Vite Build Fails

Reinstall frontend dependencies:

```powershell
cd client

npm.cmd install

npm.cmd run build
```

---

## 🔮 Future Improvements

Potential future enhancements:

- Real Google OAuth authentication.
- Email-based password recovery.
- Advanced role and permission management.
- Real-time team notifications.
- Enhanced collaboration tools.
- Advanced project reporting.
- Improved analytics and productivity insights.
- Additional automated browser testing.
- Production monitoring and audit logging.

---

## 📄 License

This project is licensed under the **MIT License**.

See the [`LICENSE`](LICENSE) file for details.

---

## 👨‍💻 Project

**Bright Mind Ltd — TaskFlow**

A modern task and project management platform built to improve productivity, transparency, and team collaboration.

\<p align="center">   \<strong>Built with ❤️ for smarter project management.\</strong> \</p>

\<p align="center">   Plan Smarter • Collaborate Better • Deliver Faster \</p>
