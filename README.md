# Parent Communication Portal

## 1. Project Description

The Parent Communication Portal is a full-stack school communication platform built to connect parents, teachers, and management staff through a single digital system. It is designed to simplify communication, improve visibility into student progress, centralize school operations, and make important academic and administrative information easier to access.

This project combines a modern React-based frontend with a Node.js and Express backend, a PostgreSQL database, Prisma ORM for data modeling, and Better Auth for secure authentication. Together, these layers create a reliable platform for managing communication, records, schedules, and school activity in one place.

The system is intended for real-world educational use, where parents need timely updates, teachers need a structured communication workflow, and management needs operational visibility and control.

## 2. What This Project Does

This application serves as a central hub for school communication and administration. The platform supports:

- Student and parent communication with teachers and administration
- School updates, notifications, and announcements
- Access to academic and timetable information
- Operational coordination for teaching and administrative staff
- Secure user access with role-based workflows
- Structured data storage and retrieval through a relational database

The project is not just a simple website. It is a multi-user application with separate responsibilities for different user groups and a backend service layer that handles business logic, authentication, routing, and database operations.

## 3. Core Features

### Parent Module

The parent experience is built to give guardians clear and practical access to school information.

- View student-related academic information
- Review timetable and exam-related data
- Receive school updates and important announcements
- Access communications from teachers or administration
- Track important deadlines and routine school activity

The parent module focuses on transparency, convenience, and easy access to information that matters most to families.

### Teacher Module

The teacher module provides a structured environment for instructional and communication tasks.

- Manage class-related information and student-facing data
- Coordinate with parents and administrators
- Share updates, notices, and academic information
- Organize school communication in a consistent workflow
- Support daily academic operations through a clear interface

The teacher module is designed to reduce friction in communication and make classroom-related coordination easier.

### Management Module

The management module supports administrators and school leadership with operational oversight.

- Manage users, roles, and school records
- Monitor communications and platform activity
- Oversee institutional data and administrative workflows
- Configure and supervise system behavior for day-to-day operations
- Support a centralized view of school communication processes

The management module ensures that the platform can be used as an administrative tool, not only as a public-facing application.

## 4. System Architecture

The project is divided into two main parts that work together:

```text
User Browser
    |
    v
Frontend (React 19 + Vite + TypeScript)
    |
    v
Backend API (Node.js + Express)
    |
    v
Database (PostgreSQL via Prisma ORM)
    |
    v
Authentication and session management (Better Auth)
```

### Frontend

The frontend is the user-facing part of the application. It is responsible for:

- Rendering the web interface for parents, teachers, and administrators
- Handling navigation and page-based workflows
- Presenting forms, lists, dashboards, and communication views
- Calling backend APIs for data retrieval and updates
- Providing a responsive and modern user experience

The frontend uses React 19 with Vite for fast development and TypeScript for safer code and better maintainability.

### Backend

The backend is the application engine behind the site. It is responsible for:

- Serving API endpoints for the frontend
- Managing authentication and session handling
- Processing business rules for communication, records, and school operations
- Interacting with the PostgreSQL database through Prisma ORM
- Validating requests, protecting routes, and organizing application logic

The backend is built with Node.js and Express and is structured to support feature-based development.

## 5. Tech Stack

The project uses a modern and scalable technology stack:

- Frontend: React 19
- Build Tool: Vite
- Language: TypeScript
- Backend: Node.js
- Web Framework: Express
- Database ORM: Prisma ORM
- Authentication: Better Auth
- Database: PostgreSQL

This stack provides strong typing, modern UI development, clear separation of concerns, secure authentication, and reliable database access.

## 6. Repository Structure

The repository is organized into two primary application folders plus root-level project files.

```text
SIP-Parent Communication Platform/
├── backend/
│   ├── prisma/
│   │   ├── schema.prisma
│   │   └── seed.ts
│   ├── src/
│   │   ├── app.ts
│   │   ├── server.ts
│   │   ├── auth/
│   │   ├── config/
│   │   ├── features/
│   │   ├── middleware/
│   │   ├── services/
│   │   └── utils/
│   ├── package.json
│   └── pnpm-lock.yaml
├── frontend/
│   ├── src/
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   ├── components/
│   │   ├── features/
│   │   ├── routes/
│   │   └── services/
│   ├── package.json
│   └── pnpm-lock.yaml
├── README.md
└── .gitignore
```

### Backend Folder

The backend folder contains the server-side application logic, database schema, authentication setup, and feature modules. It is where the API, business logic, and database access are implemented.

### Frontend Folder

The frontend folder contains the user interface application, page components, route definitions, reusable UI elements, and client-side services that connect the app to the backend.

## 7. Getting Started

Both the backend and frontend must be started for the full application to work locally.

### Prerequisites

Before starting, make sure the following tools are installed:

- Node.js 18 or newer
- pnpm
- PostgreSQL database access
- A terminal environment that can run shell commands

### Step 1: Install Dependencies

Open a terminal in the project root and install dependencies for both applications.

```bash
cd backend
pnpm install

cd ../frontend
pnpm install
```

### Step 2: Configure Environment Variables

Create environment configuration files before starting the app.

#### Backend environment

Create a file named .env inside the backend folder with values such as:

```env
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://<user>:<password>@<host>:<port>/<database>
BETTER_AUTH_SECRET=your-secret-key
BETTER_AUTH_URL=http://localhost:3000
FRONTEND_URL=http://localhost:5173
```

#### Frontend environment

Create a file named .env inside the frontend folder if your frontend needs custom API variables.

Example:

```env
VITE_API_URL=http://localhost:3000
```

### Step 3: Prepare the Database

If Prisma is used for database setup, run the following from the backend folder:

```bash
cd backend
pnpm prisma generate
pnpm prisma migrate dev
```

If you are using an existing database, make sure the Prisma schema matches the current database structure.

### Step 4: Start the Backend

Open one terminal and run:

```bash
cd backend
pnpm dev
```

This starts the API server. By default, it will run on the port defined in your backend environment configuration.

### Step 5: Start the Frontend

Open a second terminal and run:

```bash
cd frontend
pnpm dev
```

This starts the frontend development server, usually on:

```text
http://localhost:5173
```

### Step 6: Open the Application

Once both services are running:

- Open the frontend in your browser at the Vite URL
- Confirm the backend API is reachable from the frontend
- Verify authentication and data access work correctly

## 8. Development Notes

This project is structured for modular growth. The backend can be extended with additional features and services, while the frontend can be enhanced with new routes, views, and UI modules. The architecture supports future expansion, maintenance, and clearer separation of responsibilities.

## 9. Summary

The Parent Communication Portal is a complete educational communication system that brings together parents, teachers, and management staff through one platform. The backend handles business logic, security, and data access, while the frontend provides an interactive and user-friendly experience. With React, Vite, TypeScript, Node.js, Express, Prisma ORM, Better Auth, and PostgreSQL, the project is built to be modern, scalable, and practical for real-world use.
