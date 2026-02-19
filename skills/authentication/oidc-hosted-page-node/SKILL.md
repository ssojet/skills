---
name: Implement SSOJet OIDC (Node.js)
description: Logic for implementing OIDC Authorization Code flow in Node.js applications using SSOJet.
---

# Implement SSOJet OIDC (Node.js)

This skill guides you through implementing the OIDC Authorization Code flow in a Node.js application (e.g., Express.js) with SSOJet.

## 1. Prerequisites
- **SSOJet Credentials**: Client ID, Client Secret, Redirect URI.
- **Packages**: `openid-client` or `passport-openidconnect`.

## 2. Implementation Steps

### Step 1: Install Dependencies
```bash
npm install openid-client express
```

### Step 2: Configure Client
Initialize the issuer and client using your SSOJet domain.

### Step 3: Define Routes
- `/login`: Redirects to SSOJet authorization URL.
- `/callback`: Handles the code exchange and retrieves user info.

## 3. Reference Code
See the `src/` directory for a complete Express.js example.
