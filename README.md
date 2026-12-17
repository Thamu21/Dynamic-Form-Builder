# FormForge

**Build dynamic forms. Collect responses. Manage data.**

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2.2-6DB33F?logo=springboot)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql)
![Docker](https://img.shields.io/badge/Docker-Backend-2496ED?logo=docker)

## Overview

FormForge is a low-code, full-stack form builder that allows users to create, customize and publish forms without writing code. Instead of creating a new database table for every form, it uses a flexible, typed entity-attribute-value (EAV) approach to store field definitions and submitted values.

## Features

- User registration, login and JWT-based authentication with refresh tokens.
- Create, edit, reorder and delete dynamic form fields.
- Draft, publish and archive forms.
- Share published forms through unique public slugs.
- Collect, view, paginate and delete responses.
- Export responses as CSV.
- Request validation and rate-limiting components.
- OpenAPI documentation dependency and backend Docker configuration.

### Supported field types

Text, number, date, dropdown, checkbox, email, textarea and radio.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 18, React Router 6, Vite 5, Axios |
| Backend | Java 17, Spring Boot 3.2.2, Spring MVC |
| Persistence | MySQL, Spring Data JPA, Hibernate |
| Authentication | Spring Security, JJWT |
| Rate limiting | Bucket4j |
| API documentation | Springdoc OpenAPI |
| Build and packaging | Maven, npm, Docker |

## Architecture

```mermaid
flowchart TD
    UI[React frontend] --> API[Spring Boot REST controllers]
    API --> Auth[Authentication service]
    API --> Forms[Form and field services]
    API --> Responses[Response services]
    Auth --> JPA[Spring Data JPA repositories]
    Forms --> JPA
    Responses --> JPA
    JPA --> DB[(MySQL)]
```

### Data model

The core entities separate form metadata from submitted data:

| Entity | Responsibility |
| --- | --- |
| User | Account and ownership information |
| Form | Form metadata and lifecycle |
| FormField | Dynamic field definitions |
| FormResponse | Individual submissions |
| FieldValue | Typed values associated with submitted fields |
| RefreshToken | Refresh-token persistence |

This design supports different form layouts without requiring a dedicated database table for each form.

## Getting started

### Prerequisites

- JDK 17 and Maven
- Node.js 20 or a compatible supported Node.js version, with npm
- MySQL server and an existing database with an authorized database user

Clone the repository:

```bash
git clone https://github.com/Thamu21/Dynamic-Form-Builder.git
cd Dynamic-Form-Builder
```

### 1. Configure and start the backend

In PowerShell, set the environment variables before starting Spring Boot. Replace the example values with your local configuration.

```powershell
cd formforge-backend
$env:SPRING_PROFILES_ACTIVE = "dev"
$env:DB_URL = "jdbc:mysql://localhost:3306/formforge"
$env:DB_USERNAME = "your_db_user"
$env:DB_PASSWORD = "your_db_password"
$env:JWT_SECRET = "REPLACE_WITH_A_RANDOM_SECRET_AT_LEAST_32_BYTES_LONG"
mvn spring-boot:run
```

Create the database before starting the application. Use a unique, securely generated JWT secret of at least 32 bytes; never commit actual credentials. The development profile uses Hibernate schema updates. Environment variables must be supplied to the process; copying the environment template alone does not guarantee that Spring Boot loads it.

The frontend development proxy expects the backend at `http://localhost:8080`.

### 2. Start the frontend

Open a separate terminal from the repository root:

```bash
cd formforge-frontend
npm ci
npm run dev
```

Open `http://localhost:5173`. Vite forwards requests under `/api` to the backend.

### 3. Try the workflow

Register or log in, create a form, add fields, publish it, open its public link, submit a response, then view or export responses from the dashboard.

## REST API overview

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | /api/auth/register | Register |
| POST | /api/auth/login | Log in |
| POST | /api/auth/refresh | Refresh tokens |
| GET | /api/auth/me | Current user |
| GET / POST | /api/forms | List / create forms |
| GET / PUT / DELETE | /api/forms/{id} | Read / update / delete form |
| POST | /api/forms/{id}/draft | Create draft |
| POST | /api/forms/{id}/publish | Publish |
| POST | /api/forms/{id}/archive | Archive |
| GET / POST | /api/forms/{formId}/fields | List / create fields |
| PUT / DELETE | /api/forms/{formId}/fields/{fieldId} | Update / delete field |
| PUT | /api/forms/{formId}/fields/reorder | Reorder fields |
| GET | /api/public/forms/{slug} | Retrieve public form |
| POST | /api/public/forms/{slug}/submit | Submit response |
| GET | /api/forms/{formId}/responses | List responses |
| GET / DELETE | /api/forms/{formId}/responses/{responseId} | View / delete response |
| GET | /api/forms/{formId}/responses/export | Export CSV |

## Project structure

```text
Dynamic-Form-Builder/
├── formforge-backend/
│   ├── src/main/java/com/formforge/
│   │   ├── config/
│   │   ├── controller/
│   │   ├── dto/
│   │   ├── entity/
│   │   ├── repository/
│   │   ├── security/
│   │   └── service/
│   ├── src/main/resources/
│   ├── Dockerfile
│   └── pom.xml
└── formforge-frontend/
    ├── src/
    │   ├── api/
    │   ├── context/
    │   ├── layouts/
    │   └── pages/
    ├── package.json
    └── vite.config.js
```

## Build and verification

From the backend directory, run `mvn test` or `mvn clean package`. From the frontend directory, run `npm run build`.

The repository includes backend testing dependencies, but automated test coverage and successful local execution have not been verified for this documentation. This is a portfolio project, not a claim of production readiness.

## Future improvements

- Add automated integration and frontend tests.
- Add genuine application screenshots and a verified demo.
- Review committed logs and generated build artifacts.
- Harden deployment configuration and credential management.

## Author

**Thamu P.** — [GitHub profile](https://github.com/Thamu21)
