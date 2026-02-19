---
name: Implement SSOJet OIDC (Go)
description: Logic for implementing OIDC Authorization Code flow in Go applications using SSOJet.
---

# Implement SSOJet OIDC (Go)

This skill guides you through implementing the OIDC Authorization Code flow in a Go application using the `coreos/go-oidc` library.

## 1. Prerequisites
- **SSOJet Credentials**: Client ID, Client Secret, Redirect URI.
- **Packages**: `github.com/coreos/go-oidc/v3/oidc`, `golang.org/x/oauth2`.

## 2. Implementation Steps

### Step 1: Initialize Provider
Connect to the SSOJet OIDC discovery endpoint to fetch configuration.

### Step 2: Configure OAuth2 Config
Set up the `oauth2.Config` with your credentials and scopes.

### Step 3: Handle Redirect and Callback
- Generate a state token and redirect user.
- Verify state and exchange code for token in the callback handler.

## 3. Reference Code
See the `src/` directory for a complete `main.go` example.
