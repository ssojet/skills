---
name: Implement SSOJet OIDC (Python)
description: Logic for implementing OIDC Authorization Code flow in Python applications using SSOJet.
---

# Implement SSOJet OIDC (Python)

This skill guides you through implementing the OIDC Authorization Code flow in a Python application (e.g., Flask) with SSOJet.

## 1. Prerequisites
- **SSOJet Credentials**: Client ID, Client Secret, Redirect URI.
- **Packages**: `authlib` or `flask-oidc`.

## 2. Implementation Steps

### Step 1: Install Dependencies
```bash
pip install authlib flask requests
```

### Step 2: Configure OAuth Registry
Register SSOJet as an OAuth provider using Authlib.

### Step 3: Define Routes
- `/login`: Triggers the OAuth redirect.
- `/callback`: Exchanges the authorization token for an access token.

## 3. Reference Code
See the `src/` directory for a complete Flask example.
