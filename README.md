
 Parent Communication Portal
An AI-powered, full-stack Parent Communication Portal designed to strengthen communication between schools, teachers, parents, and administrators through intelligent automation, real-time monitoring, and data-driven insights.

The platform combines modern web technologies with AI agents to streamline school communication, monitor student performance, automate administrative workflows, and provide personalized assistance to all stakeholders.

 Features
 Parent Portal
Secure Authentication
Student Profile
Attendance Monitoring
Academic Performance
Assignment Tracking
Fee Management
Notifications
AI Assistant
PTM Scheduling
 Teacher Portal
Student Management
Attendance Management
Marks Entry
Assignment Creation
Parent Communication
AI-generated Performance Insights
 Management Portal
Dashboard & Analytics
Student & Teacher Management
Class Management
School-wide Notifications
Fee Monitoring
AI-powered Reports
 AI Features
AI Parent Assistant
Performance Analysis
Attendance Analysis
Student Progress Reports
Parent Query Assistant
AI Recommendations
Intelligent Alerts
 Tech Stack
Frontend
React 19
Vite
TypeScript
Tailwind CSS
shadcn/ui
TanStack Router
Zustand
TanStack Query
Axios
Recharts
Apache ECharts
React Hook Form
Zod
Backend
Node.js
Express.js
TypeScript
PostgreSQL
Prisma ORM
Better Auth
Biome
AI
AI Agents
REST APIs
Modular Service Architecture
 Repository Structure
Parent-Communication-Portal
│
├── parent-frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── README.md
│
├── parent-communication-backend/
│   ├── src/
│   ├── prisma/
│   ├── package.json
│   └── README.md
│
└── README.md
Getting Started
Prerequisites
Node.js v20+
pnpm
PostgreSQL
 Clone Repository
git clone https://github.com/sahithichallagundla-12/Parent-Communication-Portal.git

cd Parent-Communication-Portal
 Backend Setup
cd parent-communication-backend

pnpm install

cp .env.example .env

pnpm prisma generate

pnpm prisma migrate dev

pnpm dev
Backend runs at:

http://localhost:3000
Frontend Setup
Open another terminal.

cd parent-frontend

pnpm install

cp .env.example .env

pnpm dev
Frontend runs at:

http://localhost:5173
 Environment Variables
Backend
NODE_ENV=development

PORT=3000

DATABASE_URL=

BETTER_AUTH_SECRET=

BETTER_AUTH_URL=http://localhost:3000
Frontend
VITE_API_BASE_URL=http://localhost:3000
 System Architecture
                Parent
                   │
                   │
Teacher ─────── Backend API ─────── Admin
                   │
             Better Auth
                   │
              Prisma ORM
                   │
             PostgreSQL DB
                   │
              AI Services
Request Flow
User
   ↓
Frontend
   ↓
Axios
   ↓
Backend API
   ↓
Authentication
   ↓
Business Logic
   ↓
Prisma ORM
   ↓
PostgreSQL
   ↓
Response
 Authentication
The application uses Better Auth with secure cookie-based authentication.

Features include:

Email & Password Login
Google OAuth
Session Management
Protected Routes
Role-Based Authorization
Core Modules
Authentication
Parent Dashboard
Teacher Dashboard
Management Dashboard
Attendance Management
Academic Performance
Student Profiles
Assignments
Notifications
Fee Management
AI Assistant
 Development Principles
Feature-Based Architecture
Type Safety First
Clean Code
Modular Components
Secure by Default
Service-Oriented Design
Separation of Concerns
Scalable Architecture
 Available Scripts
Backend
pnpm dev

pnpm build

pnpm start

pnpm prisma generate

pnpm prisma migrate dev

pnpm prisma studio
Frontend
pnpm dev

pnpm build

pnpm preview
 Contributing
Contributions, feature requests, and improvements are welcome.

Please ensure:

Code follows project conventions.
Build passes successfully.
No TypeScript or linting errors.
New features remain modular.
License
This project is developed for educational and research purposes.

 Support
If you found this project useful, consider giving the repository a  on GitHub.
