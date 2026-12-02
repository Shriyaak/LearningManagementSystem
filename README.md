# Corporate LMS

<p align=" ">
  <img src="https://raw.githubusercontent.com/Shriyaak/FullStack--LearningManagementSystem/830dab165905db970b6b03dedce926c74a48f83d/LMSprj.webp" width="800"/>
</p>

# Learning Platform: React + Django with Microsoft Entra ID and SharePoint

A full-stack corporate Learning Management System developed to centralise employee training and deliver role-specific learning content through Microsoft 365 integration.

The platform organises 30 trade-specific courses, with training videos and PDF resources hosted in SharePoint and embedded directly into the application.

Users authenticate using their Microsoft organisational accounts, while access to learning content is determined by their Microsoft 365 licence type (F3 for frontline engineers and E3 for office-based employees). A separate Microsoft group controls privileged content-management permissions, allowing designated employees to add, edit and delete learning resources through the frontend.

**Status:** Working system under testing. The application was deployed to a test environment and was being tested by team members, including authentication and learning-platform functionality. It was undergoing final checks before the planned production deployment. It was not yet in production, and this repository contains sample or generic content only.

## Highlights

- **Single sign-on with Microsoft Entra ID** using MSAL in the React application, allowing employees to authenticate with their organisational Microsoft accounts.
- **Licence-based role assignment.** The backend retrieves each user's Microsoft 365 licence information through Microsoft Graph and maps F3 and E3 licences to the appropriate learning-access roles.
- **Group-based content management.** Membership of a designated Microsoft group grants selected employees additional permissions to upload, modify and delete learning content through the frontend.
- **Server-side security.** The Django API validates Microsoft access tokens, including their signature, tenant and audience against Microsoft's published signing keys. Permissions are enforced by the backend rather than trusting frontend role information.
- **SharePoint as content storage.** Training videos and PDF documents are organised in SharePoint, while the Django backend maintains corresponding course and content records so the API can list, search and filter learning resources.
- **Secrets kept out of the code.** Client IDs, tenant IDs and the client secret are loaded from environment variables.

## Features

**Authentication and access**
- Microsoft sign-in through MSAL and Microsoft Entra ID.
- Automatic role assignment based on Microsoft 365 licence type (F3 frontline and E3 office).
- Course visibility and access controlled by the user's assigned role.
- Additional content-management permissions granted through designated Microsoft group membership.
- Backend-enforced authorisation for protected content-management operations.

**Content**
- 30 trade-specific courses containing training videos and PDF resources.
- Videos and documents embedded from SharePoint using embed codes.
- An uploads page for authorised users to add and manage learning content.
- Create, edit and delete permissions restricted to designated Microsoft group members.
- Course visibility and access governed by role-based permissions.

**Frontend (React, Vite)**
- Responsive interface, course search, course pages with an embedded video player, and an uploads page.
- Microsoft authentication integrated using MSAL.
- API integration with the Django backend.
- Content-management interface for authorised employees.

**Backend (Django REST Framework)**
- REST APIs for courses, content management and user roles.
- Microsoft access-token validation, including signature, tenant and audience checks.
- Microsoft Graph integration for licence and group membership lookups.
- Licence-based role mapping and group-based permission checks.
- Server-side enforcement of course access and content-management operations.
- SharePoint integration for learning-content storage and management.

## Architecture

```mermaid
flowchart LR
    U[Employee] --> R[React App<br/>Vite + MSAL]

    R -->|Sign in| E[Microsoft Entra ID]
    E -->|Access token| R

    R -->|API requests with access token| D[Django REST API]

    D -->|Validate token| E
    D -->|Licence and group lookup| G[Microsoft Graph]

    G -->|F3 / E3 licence information| D
    G -->|Group membership| D

    D -->|Enforce roles and permissions| B[Course and Content Logic]

    B -->|Course and content records| DB[(SQLite for local development)]
    B -->|Upload and manage resources| S[SharePoint]

    R -->|Embedded videos and documents| S
    B -->|Authorised course data| R
```

### Sign-in and role flow

```mermaid
sequenceDiagram
    participant U as Employee
    participant R as React App
    participant E as Microsoft Entra ID
    participant D as Django API
    participant G as Microsoft Graph
    participant S as SharePoint

    U->>R: Open the application
    R->>E: Sign in using MSAL
    E-->>R: Microsoft access token

    R->>D: API request with access token
    D->>D: Validate token signature, tenant and audience

    D->>G: Retrieve Microsoft 365 licence information
    G-->>D: F3 / E3 licence details

    D->>G: Check designated group membership
    G-->>D: Group membership information

    D->>D: Map licence to learning-access role
    D->>D: Determine content-management permissions

    D->>D: Enforce course and content permissions
    D-->>R: Return authorised courses and available actions

    opt User has content-management permissions
        U->>R: Add, edit or delete content
        R->>D: Submit content-management API request
        D->>D: Validate group-based permissions
        D->>S: Perform SharePoint content operation
        S-->>D: Operation result
        D-->>R: Return operation result
    end
```

## Tech stack

| Area | Technology |
|---|---|
| Frontend | React, Vite, JavaScript, CSS |
| Backend | Python, Django, Django REST Framework |
| Authentication | Microsoft Entra ID, MSAL |
| Token security | Microsoft access-token validation (JWT format) |
| Identity and licence data | Microsoft Graph |
| Authorisation | Licence-based RBAC and Microsoft group membership |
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

## Security notes

- Secrets come from environment variables. No credentials are committed.
- Microsoft access tokens are validated on the server for signature, tenant and audience.
- Licence-based roles are determined using Microsoft Graph information rather than trusting client-provided role values.
- Content-management permissions are checked server-side using membership of a designated Microsoft group.
- The frontend does not independently determine whether a user is authorised to modify or delete content.
- The Graph lookup uses an app-only (client credentials) token, so the client secret stays on the server.

## What this project shows

Working with Microsoft identity and enterprise services (Entra ID, MSAL, Microsoft Graph and SharePoint), token validation and layered role-based access control, a React and Django REST architecture, and integrating a third-party content platform behind a clean API.

The application was deployed to a test environment and used by team members for testing during the final stage of development. This project demonstrates how organisational identity and Microsoft 365 licence information can be used to automate learning-access decisions, while separate group-based permissions provide controlled content-management capabilities.

The system was undergoing final checks before the intended production deployment.
