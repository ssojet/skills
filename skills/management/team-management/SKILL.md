---
name: Implement SSOJet Team Management
description: Logic for implementing team management features using the SSOJet API, including creating teams, adding members, and sending invitations.
---

# Implement SSOJet Team Management

This skill covers the implementation of team and organization management features using the SSOJet Management API.

## 1. API Configuration
- **Base URL**: `https://api.ssojet.com/v1`
- **Authentication**: Bearer Token (Machine-to-Machine token with `management` scopes).

## 2. Core Features

### Create a Team
Use the `POST /teams` endpoint to create a new team (tenant).
```json
{
  "name": "Acme Corp",
  "domain": "acme.com"
}
```

### Add a Member
Use the `POST /teams/{team_id}/members` endpoint to add a user to a team.

### Invite a Member
Use the `POST /teams/{team_id}/invitations` endpoint to send an email invitation.

## 3. Best Practices
- **Role-Based Access Control (RBAC)**: Assign roles (Admin, Member, Viewer) immediately upon adding a member.
- **Audit Logs**: Log all team management actions for security and compliance.
