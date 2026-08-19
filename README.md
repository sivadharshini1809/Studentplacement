# CampusConnect: Student Placement Management

CampusConnect is a full-stack placement portal for students, recruiters, and placement officers. Students discover open opportunities and submit applications. Recruiters and placement officers can publish opportunities, inspect the student directory, and view application records.

## Contents

- [System overview](#system-overview)
- [Technology stack](#technology-stack)
- [Project structure](#project-structure)
- [Running locally](#running-locally)
- [User workflows](#user-workflows)
- [REST API](#rest-api)
- [Data model](#data-model)
- [Configuration](#configuration)
- [Testing](#testing)
- [Current limitations](#current-limitations)

## System overview

The browser application communicates with the Spring Boot API over HTTP. The API uses Spring Data JPA repositories to read and write MySQL. On startup, `DataInitializer` inserts demo users and jobs only when the `users` table is empty.

```text
React + Vite (localhost:5173)
                   |
                   | JSON REST requests
                   v
Spring Boot API (localhost:8081/api)
                   |
                   | Spring Data JPA / Hibernate
                   v
MySQL: placement_db
```

The frontend stores the logged-in user in browser `localStorage` under `cc-user`. It does not maintain a server-side session or send an authentication token with later requests.

## Technology stack

### Frontend

- React 18-style function components and hooks
- Vite development server and production bundling
- `lucide-react` icons
- CSS in `frontend/src/styles.css`

### Backend

- Java 21
- Spring Boot 3.3.5
- Spring Web for REST endpoints
- Spring Data JPA and Hibernate for persistence
- MySQL Connector/J for the configured database
- H2 is included as a runtime dependency, but the checked-in default configuration currently activates MySQL
- JUnit and Spring Boot Test for tests

### Database

MySQL database `placement_db` with `users`, `jobs`, and `applications` tables. Hibernate is configured with `ddl-auto=update`, so it can update the schema from the entities. The matching initial SQL is in `database/schema.sql`.

## Project structure

```text
backend/
   pom.xml                                      Maven dependencies and build
   src/main/java/com/campusconnect/placement/
      PlacementApplication.java                  Spring Boot entry point
      ApiController.java                          REST API and business flow
      CorsConfig.java                             Frontend CORS policy
      DataInitializer.java                        Demo data seed
      model/                                      JPA entities
      repo/                                       Spring Data repositories
   src/main/resources/
      application.properties                      Main runtime configuration
      application-mysql.properties                MySQL profile configuration
   src/test/                                     Backend tests
database/schema.sql                             Optional manual MySQL schema
frontend/
   index.html                                   Browser entry page
   package.json                                 npm scripts and dependencies
   src/main.jsx                                 React screens and API calls
   src/styles.css                               Application styling
```

## Running locally

### Prerequisites

- Java 21
- Maven 3.9 or later, or the Maven wrapper if one is added locally
- Node.js and npm
- MySQL 8.x running on `localhost:3306`

### 1. Prepare MySQL

Create a MySQL account that can create or update `placement_db`. The application can create the database automatically through `createDatabaseIfNotExist=true`. Alternatively, run `database/schema.sql` manually.

### 2. Start the backend

From PowerShell, set credentials for the current terminal and start Spring Boot:

```powershell
cd backend
$env:MYSQL_USERNAME = "your_user"
$env:MYSQL_PASSWORD = "your_password"
$env:SPRING_PROFILES_ACTIVE = "mysql"
mvn spring-boot:run
```

The API starts at `http://localhost:8081`. The frontend expects this exact port and base path: `http://localhost:8081/api`.

The current `application.properties` contains `spring.profiles.active=mysql`, so MySQL is also selected when no profile override is supplied. The environment variables above are the recommended way to provide credentials without editing source files.

### 3. Start the frontend

In a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173` in a browser. The backend allows CORS requests from this origin.

For a production bundle:

```powershell
npm run build
npm run preview
```

### Demo accounts

All seeded accounts use the password `password`:

| Role | Email | Purpose |
| --- | --- | --- |
| Placement officer | `admin@campus.edu` | Dashboard, jobs, students, applications |
| Student | `student@campus.edu` | Browse jobs and apply |
| Recruiter | `recruiter@techcorp.com` | Post jobs and review records |

Seeding is skipped once any user exists. To recreate the demo data, clear the database tables, respecting the foreign-key relationships, and restart the backend.

## User workflows

### Student

1. Sign in with the student account.
2. Use **Opportunities** to view jobs whose status is `OPEN`.
3. Select **Apply now**. The API prevents a second application for the same student and job.
4. Use **My Applications** to see the role, company, application date, and current status.

### Recruiter or placement officer

1. Sign in with a non-student account.
2. Open **Opportunities** and choose **Post opportunity**.
3. Enter company, title, location, package, deadline, description, and requirements.
4. Use **Students** to inspect student profile data.
5. Use **Applications** to inspect all submitted applications.

### Dashboard

The dashboard reads `/api/dashboard` and displays the number of student users, open jobs, all applications, and applications with status `SELECTED`. It also shows the first three open jobs.

## REST API

All endpoints are prefixed with `/api` and exchange JSON unless noted otherwise.

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/auth/login` | Looks up a user by email and compares the submitted password. Returns `{ user }` or HTTP 401. |
| `GET` | `/jobs` | Returns open jobs, newest first. |
| `POST` | `/jobs` | Creates a job. The request body contains job fields; the server assigns the ID. |
| `PUT` | `/jobs/{id}` | Updates job fields and status. |
| `GET` | `/students` | Returns users whose role is `STUDENT`. |
| `POST` | `/students` | Creates a user and forces its role to `STUDENT`. |
| `GET` | `/applications` | Returns all applications. Add `?studentId=ID` or `?jobId=ID` to filter. |
| `POST` | `/applications` | Creates an application, returning HTTP 409 if that student already applied to that job. |
| `PUT` | `/applications/{id}/status` | Changes an application status using a body such as `{ "status": "SELECTED" }`. |
| `GET` | `/dashboard` | Returns `students`, `jobs`, `applications`, and `placed` summary counts. |

Example application request:

```json
{
   "studentId": 3,
   "jobId": 1
}
```

The application entity defaults new records to `APPLIED`. Other statuses are represented as strings; the UI currently displays the value returned by the API.

## Data model

### `users`

Stores students, recruiters, and placement officers. Important fields are `email` (unique), `role`, `department`, `graduation_year`, `cgpa`, and `skills`.

### `jobs`

Stores an opportunity and its `company`, `title`, `location`, `package_lpa`, `deadline`, `description`, `requirements`, `status`, and `posted_by`. `posted_by` references `users.id`.

### `applications`

Joins a student to a job through `student_id` and `job_id`. The composite unique constraint prevents duplicate applications. `status` starts as `APPLIED`, and `applied_at` records creation time.

## Configuration

| Setting | Value or source | Meaning |
| --- | --- | --- |
| `server.port` | `8081` | Backend HTTP port |
| Database URL | `localhost:3306/placement_db` | MySQL connection |
| `MYSQL_USERNAME` | Environment variable, default `root` | Database username |
| `MYSQL_PASSWORD` | Environment variable, default is in profile config | Database password |
| `spring.jpa.hibernate.ddl-auto` | `update` | Hibernate updates tables at startup |
| CORS origin | `http://localhost:5173` | Allowed frontend origin |

Do not commit real database credentials. For deployment, use environment variables or an external secrets manager and configure the frontend API URL for the deployed backend instead of the hard-coded localhost URL.

## Testing

Run backend tests with:

```powershell
cd backend
mvn test
```

Build the frontend with:

```powershell
cd frontend
npm run build
```

The current backend test verifies that the default configuration does not force the MySQL profile. That assertion is inconsistent with the checked-in `application.properties`, which currently sets `spring.profiles.active=mysql`; resolve that configuration decision before relying on the test as a clean build gate.

## Current limitations

- Login is a credential check only. There are no JWTs, server sessions, password hashing, logout invalidation, or protected API routes.
- The API does not enforce role-based permissions. A client can call job, student, and application mutation endpoints directly.
- The frontend search field is visual only; it does not currently filter the opportunity list.
- Recruiter and placement-officer screens display applications, but the frontend does not expose controls for changing application status even though the API supports it.
- The API returns full user objects, including the password field. This is unsuitable for production and should be replaced with DTOs and secure password handling.
- Job and application references are stored as IDs rather than JPA relationships, so related names must be looked up separately by the frontend.
- Validation annotations exist on `User`, but the controller does not consistently validate request bodies with `@Valid`.
