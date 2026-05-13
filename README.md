# Cittilenz

- Backend: [Cittilenz-backend](https://github.com/narendranvelaga24/Cittilenz-backend)
- AI Model: [Cittilenz_Model](https://github.com/narendranvelaga24/Cittilenz_Model)

Cittilenz is a web-based civic issue reporting and visualization platform. It helps citizens report local infrastructure and public service issues with location data, image evidence, and AI-assisted classification. Reported issues are routed to the right ward and department, assigned to officials, tracked through SLA-driven lifecycles, and escalated when deadlines are missed.

This repository is the main React + Vite web application for the Cittilenz platform.

## Platform Overview

The complete Cittilenz system is made of three main services:

- Web app: role-based React interface for Citizens, Officials, Ward Superiors, and Admins.
- Backend API: Spring Boot service with JWT authentication, issue lifecycle management, user management, analytics, ward routing, SLA logic, and notifications.
- AI model service: Python microservice using YOLOv8 and MobileNetV2 for image-based issue type prediction.

Core platform capabilities:

- Citizen self-registration and login.
- JWT-based authenticated sessions.
- Role-protected dashboards and routes.
- Geo-tagged issue reporting with image upload.
- AI-assisted issue type prediction with manual fallback.
- Ward lookup from latitude and longitude.
- Department selection from the confirmed issue type.
- Duplicate issue detection within a 50-metre radius.
- Official assignment by ward and department.
- SLA-based issue lifecycle tracking.
- Ward Superior intervention for repeated soft SLA failures and hard SLA escalations.
- Admin management for users, issue types, issues, and analytics.
- Email notifications across registration, assignment, status changes, escalations, and account events.

## Tech Stack

- React 19
- Vite 7
- React Router 7
- TanStack Query
- Axios
- React Hook Form
- Zod
- Framer Motion / Motion
- Radix UI primitives
- Recharts
- Tailwind CSS

The wider platform uses:

- Java Spring Boot backend
- PostgreSQL with PostGIS for spatial queries
- Python AI microservice
- OpenStreetMap Nominatim for reverse geocoding
- Email notification service

## Project Structure

```text
src
├── api           # API clients for auth, issues, users, admin, analytics, wards, AI
├── app           # app providers and router
├── components    # shared layout, routing, issue, auth, and UI components
├── features      # route-level modules grouped by role/domain
├── hooks         # shared React hooks
├── lib           # env, storage, guards, roles, formatting, validation, helpers
├── styles        # global styles
└── main.jsx      # application entry point

doc              # supporting API, JWT, workflow, and module documentation
public           # static assets
```

## User Roles and Workflows

The workflows below summarize the behavior described in `Cittilenz_Platform_Workflow_Documentation.pdf`.

### Citizen

Citizens create their own accounts through the platform. Registration collects username, full name, email address, mobile number, password, and password confirmation. After successful registration, the citizen receives an email confirmation.

After login, the Citizen Dashboard shows citizen-specific analytics:

- Total issues reported by the citizen.
- Issues currently in `ASSIGNED` status.
- Issues currently in `RESOLVED` status.
- Issues currently in `ESCALATED` status.
- The citizen's issue list in reverse chronological order.
- Filters for ward, department, and status.

Citizen issue reporting flow:

1. Enter issue title and description.
2. Grant browser location permission so the app can capture latitude and longitude.
3. Upload a clear issue image.
4. Run AI analysis on the image.
5. Auto-select the detected issue type when confidence is `>= 0.7`.
6. Show manual issue type selection when confidence is low or AI is unavailable.
7. Submit the issue to the backend as multipart form data.

After submission, the backend determines ward, maps issue type to department, checks for duplicates within 50 metres, creates the issue when no duplicate exists, reverse-geocodes the address asynchronously, assigns the issue to an available official when possible, and sends relevant email notifications.

Citizens can also manage their profile, update personal information, change password, deactivate their account, or permanently delete their account.

### Official

Official accounts are created by the Admin. Officials log in with username/email and password, then work from a dashboard focused on assigned and department/ward-related issues.

The Official Dashboard shows:

- Issues in `ASSIGNED` status.
- Issues in `IN_PROGRESS` status.
- Issues in `ESCALATED` status.
- Issues in `RESOLVED` status.
- Assigned issues and same ward/department issues.
- Filters by reporter and status.

Normal issue lifecycle:

```text
ASSIGNED -> IN_PROGRESS -> RESOLVED
```

Officials start an assigned issue, which changes the status to `IN_PROGRESS` and starts the hard SLA timer. When work is complete, the official resolves the issue and uploads a resolved image as proof.

Soft SLA breach flow:

- Applies when an assigned issue is not started within the 2-hour soft SLA window.
- The backend auto-reassigns the issue to another available official in the same ward and department.
- Status remains `ASSIGNED`.
- The soft SLA deadline is recalculated.
- Auto-reassignment can happen twice.
- After two soft SLA breaches, the Ward Superior is notified and must trigger backend-driven reassignment.

Hard SLA breach flow:

```text
ASSIGNED -> IN_PROGRESS -> ESCALATED -> REASSIGNED -> ASSIGNED -> IN_PROGRESS -> RESOLVED
```

Hard SLA applies after the official starts work. If the issue is not resolved before the hard SLA deadline, the issue becomes `ESCALATED`, the Ward Superior is notified, and reassignment must be triggered. After reassignment, the issue transitions back to `ASSIGNED` and the lifecycle resumes for the new official.

Officials cannot manage their own accounts. Admin handles updates, password resets, deactivation, and deletion.

### Ward Superior

Ward Superior accounts are created by the Admin. Ward Superiors oversee escalations and SLA failures for their ward.

The Ward Superior Dashboard shows:

- Count of escalated issues for the Ward Superior's ward.
- Escalated issues and same-ward issues in reverse chronological order.
- Filters by reporter and status.

Ward Superior intervention is required for two cases:

- Soft SLA limit breach: an issue has already been auto-reassigned twice because officials did not start work on time.
- Hard SLA escalation: an official started work but did not resolve the issue before the hard SLA deadline.

In both cases, the Ward Superior triggers reassignment, but the backend chooses the replacement official automatically. Ward Superiors do not manually select officials.

Ward Superior account updates, password resets, deactivation, and deletion are handled by Admin.

### Admin

The Admin account is created directly in the database. Admins log in through the normal login page and manage the overall platform.

The Admin Dashboard shows platform-wide analytics:

- Total citizens.
- Total officials.
- Total Ward Superiors.
- Total issues.
- All platform issues in reverse chronological order.
- Filters by ward, department, reporter, and status.

Admin capabilities:

- View all users.
- Create Official and Ward Superior accounts.
- Update Official and Ward Superior information.
- Reset Official and Ward Superior passwords.
- Deactivate or delete Official and Ward Superior accounts.
- View wards and departments.
- Look up a ward by latitude and longitude.
- Create, update, activate, and deactivate issue types.
- View and filter issue and SLA analytics.

Admin profile and account status are managed directly in the database, not through the application UI.

## Routes

Public routes:

- `/`
- `/login`
- `/register`

Shared authenticated routes:

- `/welcome`
- `/profile`

Citizen routes:

- `/citizen/dashboard`
- `/citizen/report-issue`
- `/citizen/issues`
- `/citizen/issues/:id`

Official routes:

- `/official/dashboard`
- `/official/issues`
- `/official/issues/:id`

Ward Superior routes:

- `/superior/dashboard`
- `/superior/issues`
- `/superior/issues/:id`
- `/analytics`

Admin routes:

- `/admin/dashboard`
- `/admin/users`
- `/admin/issue-types`
- `/admin/issues`
- `/admin/analytics`

## Environment Configuration

Create `.env.local` in the project root:

```bash
VITE_BASE_URL=http://localhost:8080
VITE_AI_URL=http://localhost:8000
```

Environment variables:

- `VITE_BASE_URL`: Spring Boot backend API base URL.
- `VITE_AI_URL`: direct AI service base URL.

Defaults used by the app when variables are not provided:

- `VITE_BASE_URL=http://localhost:8080`
- `VITE_AI_URL=http://localhost:8000`

Restart the Vite dev server after changing environment variables.

## Getting Started

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The app runs at:

```text
http://localhost:3000
```

For the full platform flow, also run:

- Backend API on `http://localhost:8080`
- AI model service on `http://localhost:8000`

## Available Scripts

- `npm run dev`: starts the Vite dev server on port `3000`.
- `npm run build`: creates a production build in `dist/`.
- `npm run preview`: serves the production build locally on port `3000`.
- `npm run lint`: runs ESLint.

## Authentication and API Behavior

- Login uses `POST /auth/login`.
- Citizen registration uses `POST /users/register`.
- JWT tokens are stored in local storage under `cittilenz_token`.
- User details are stored in local storage under `cittilenz_user`.
- Axios automatically attaches `Authorization: Bearer <token>` to authenticated requests.
- A `401` response clears the session and redirects the user.
- Backend responses are expected to follow the shared wrapper format: `success`, `message`, `data`, and `timestamp`.
- Normal APIs use JSON.
- Issue creation and image upload flows use `multipart/form-data`.

## Main API Areas Used by the App

- Auth: login, logout, current user, forgot password, citizen registration.
- Users: profile, profile update, password change, deactivate, delete.
- Issues: create issue, list issues, role-based issue views, issue details, start, resolve, reassign, duplicate linking.
- Admin: dashboard, users, staff account creation, password reset, issue type management.
- Wards: list wards, get ward by ID, lookup ward from coordinates.
- Departments: department reference data.
- Issue types: issue type lists and admin management.
- Analytics: SLA, last 7 days, last 30 days, filtered analytics.
- AI: image prediction through backend `/ai/predict` or direct model service `/predict`.

## Email Notification Events

The platform sends email notifications for important account and issue lifecycle events:

- Citizen registration.
- Issue created and submitted.
- Issue assigned to an official.
- Official starts work.
- Official resolves an issue.
- Soft SLA auto-reassignment.
- Soft SLA limit reached and Ward Superior notified.
- Ward Superior reassignment.
- Hard SLA escalation.
- Ward Superior processing of escalated issues.
- Citizen password change, account deactivation, and account deletion.
- Official or Ward Superior account creation by Admin.
- Official or Ward Superior password reset, deactivation, and deletion by Admin.

## Build Output

Production builds are generated in:

```text
dist/
```

## Notes for Development

- Most screens are role-aware and depend on the authenticated user's role.
- Route protection is defined in `src/app/router.jsx` and `src/components/routing/ProtectedRoute.jsx`.
- Shared Axios configuration lives in `src/api/client.js`.
- Environment defaults are defined in `src/lib/env.js`.
- Local storage helpers live in `src/lib/storage.js`.
- API response unwrapping lives in `src/lib/apiResponse.js`.
- Supporting backend/module documentation is available in the `doc/` folder.
