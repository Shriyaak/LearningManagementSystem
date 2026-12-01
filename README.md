# Corporate LMS

<p align="center">
  <img src="https://raw.githubusercontent.com/Shriyaak/FullStack--LearningManagementSystem/830dab165905db970b6b03dedce926c74a48f83d/LMSprj.webp" width="800"/>
</p>


# Learning Platform: React + Django with Microsoft Entra ID and SharePoint

A full-stack learning management system prototype. Users sign in with their Microsoft account, and what they can see and do is decided automatically from their Microsoft 365 licence and group membership. Course videos and documents live in SharePoint and are embedded in the app.

**Status:** working prototype. It ran locally only. It was not deployed, had no live users, and this repository contains sample or generic content only.

![Course page](docs/course-page.png)
<!-- Add 3 screenshots made with sample content only: login, course list with search, course page with video, uploads page -->

## Highlights

- **Single sign-on with Microsoft Entra ID** using MSAL in the React app.
- **Roles that follow IT's own records.** The backend reads each user's Microsoft 365 licence type and group membership from Microsoft Graph and maps them to a role, so nobody manages a separate user list.
- **Server-side security.** The Django API validates every Microsoft access token (signature, tenant and audience) against Microsoft's published signing keys. The frontend is never trusted to decide permissions.
- **SharePoint as content storage.** Uploaded files go into a structured folder pattern in SharePoint, and the Django backend keeps matching records so the API can list, search and filter courses.
- **Secrets kept out of the code.** Client IDs, tenant IDs and the client secret are loaded from environment variables.

## Features

**Authentication and access**
- Microsoft sign-in through MSAL.
- Two roles, set from the user's Microsoft 365 licence type (frontline or office licence).
- Upload and management rights limited to members of a designated Microsoft group.
- A trainer area with its own permissions. [Describe what trainers can do, or delete this line.]

**Content**
- Videos and documents embedded from SharePoint using embed codes.
- An uploads page for authorised users to add and manage content.
- Course visibility and edit rights depend on role.

**Frontend (React, Vite)**
- Responsive interface, course search, course pages with an embedded video player, and an uploads page.

**Backend (Django REST Framework)**
- REST APIs for courses, content management and user roles.
- JWT is used for [say what, for example app sessions or API access], alongside Microsoft token validation, which is used for [say what]. Each has its own job.

## Architecture

```mermaid
flowchart LR
    U[User] --> R[React app\nVite + MSAL]
    R -->|Sign in| E[Microsoft Entra ID]
    R -->|API calls with access token| D[Django REST API]
    D -->|Validate token| E
    D -->|Licence and group lookup| G[Microsoft Graph]
    D -->|Upload and folder management| S[SharePoint]
    R -->|Embedded video and documents| S
    D --- DB[(SQLite for local development)]
```

### Sign-in and role flow

```mermaid
sequenceDiagram
    participant U as User
    participant R as React app
    participant E as Microsoft Entra ID
    participant D as Django API
    participant G as Microsoft Graph
    U->>R: Open the app
    R->>E: Sign in (MSAL)
    E-->>R: Access token
    R->>D: API request with token
    D->>D: Validate signature, tenant and audience
    D->>G: Read licence and group membership
    G-->>D: Licence SKUs and groups
    D->>D: Map licence and group to a role
    D-->>R: Only the courses and actions that role allows
```

## Tech stack

| Area | Technology |
|---|---|
| Frontend | React, Vite, JavaScript, CSS |
| Backend | Django, Django REST Framework |
| Authentication | Microsoft Entra ID, MSAL, JWT |
| Identity and licence data | Microsoft Graph |
| Content storage | SharePoint |
| Database | SQLite (local development) |
| Planned hosting | Google Cloud Platform |

## Project structure

```
backend/
  config/      Django settings and URLs
  courses/     course models, serializers, views, SharePoint integration
  users/       Microsoft token validation, Graph lookups, role logic
  training/    trainer permissions and views
frontend/
  src/
    auth/        MSAL configuration and sign-in
    pages/       course list, course page, uploads
    components/  shared UI components
    config/      frontend configuration
    api.js       API client
requirements.txt  Python dependencies
```

## Running it locally

You need your own Microsoft 365 tenant and an Azure app registration, because the app signs in through Microsoft.

1. Copy `.env.example` to `.env` and fill in your own values. Never commit `.env`.
   - Backend: `AZURE_CLIENT_ID_BACKEND`, `AZURE_TENANT_ID_BACKEND`, `AZURE_CLIENT_SECRET`, `AZURE_FRONTEND_CLIENT_ID`, `AZURE_API_AUDIENCE`, `SHAREPOINT_TENANT_HOST`, `DJANGO_SECRET_KEY`
   - Frontend: `VITE_AZURE_CLIENT_ID`, `VITE_AZURE_TENANT_ID`, `VITE_API_SCOPE`
2. Backend, from the project root:
   ```
   pip install -r requirements.txt
   cd backend
   python manage.py migrate
   python manage.py runserver
   ```
3. Frontend, in a second terminal:
   ```
   cd frontend
   npm install
   npm run dev
   ```

## Security notes

- Secrets come from environment variables. No credentials are committed.
- Tokens are checked on the server for signature, tenant and audience.
- Roles are worked out on the server from Microsoft data, never taken from the client.
- The Graph lookup uses an app-only (client credentials) token, so the client secret stays on the server.

## Limitations and next steps

- Runs locally only and has no public demo, because it needs a Microsoft 365 tenant.
- SQLite is for development. A production setup needs a server database.
- Planned but not done: deployment to Google Cloud Platform.
- [Say whether there are automated tests. The default `tests.py` files are empty, so if you have no tests, say so honestly.]

## What this project shows

Working with Microsoft identity (Entra ID, MSAL, Graph), token validation and role-based access control, a React and Django REST architecture, and integrating a third-party content platform (SharePoint) behind a clean API.
