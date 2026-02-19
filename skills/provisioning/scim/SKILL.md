---
name: Implement SSOJet SCIM
description: Logic for implementing SCIM 2.0 provisioning to sync users and groups from an Identity Provider (IdP) to SSOJet.
---

# Implement SSOJet SCIM

This skill guides you through setting up SCIM (System for Cross-domain Identity Management) to automatically provision users from an IdP (e.g., Okta, Azure AD) into your application via SSOJet.

## 1. SCIM Endpoints
You need to implement (or configure SSOJet to use) standard SCIM 2.0 endpoints:

- **GET /Users**: List users (supports pagination).
- **POST /Users**: Create a new user.
- **PATCH /Users/{id}**: Update a user (e.g., change attributes).
- **DELETE /Users/{id}**: Deactivate/Delete a user.

- **GET /Groups**: List groups.
- **POST /Groups**: Create a new group.
- **PATCH /Groups/{id}**: Update group membership.

## 2. Security
- **Bearer Token**: Protect your SCIM endpoints with a secret token shared only with the IdP.
- **HTTPS**: All SCIM traffic must be encrypted over HTTPS.

## 3. Handling IdP Webhooks
If using SSOJet's built-in SCIM processing, listen for webhooks:
- `user.created`
- `user.updated`
- `user.deleted`

Ensure your application logic handles these events idempotently.
