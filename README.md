# ZTNA Gateway (Reverse Proxy Based)

## Overview

Zero Trust Network Access (ZTNA) is a modern security model where no
user or device is trusted by default, even if they are inside the
network.

This project implements a **ZTNA Gateway using a Reverse Proxy
architecture** to securely control access to internal resources. The
gateway verifies user identity and access policies before allowing
requests to reach protected services.

The system enforces **Zero Trust principles** by ensuring that every
request is authenticated, authorized, and logged.

------------------------------------------------------------------------

## Key Features

-   Secure access to internal resources
-   Reverse proxy based gateway architecture
-   Policy-based access control
-   User authentication and authorization
-   Admin dashboard for policy and user management
-   Access logging and monitoring
-   Implementation of Zero Trust security principles

------------------------------------------------------------------------

## Architecture

The system follows a **Zero Trust Architecture** where every request
passes through a gateway that enforces security policies.

User → Reverse Proxy Gateway → Policy Engine → Protected Resource

### Components

**User** - Requests access to protected resources.

**Reverse Proxy Gateway (PEP -- Policy Enforcement Point)** -
Implemented using **Nginx** - Intercepts incoming requests - Sends
access validation request to the policy engine.

**Policy Decision Point (PDP)** - Evaluates access policies - Determines
whether the request should be allowed or denied.

**Admin Dashboard** - Allows administrators to: - Manage users -
Configure policies - Monitor access logs

**Protected Resources** - Internal services that users want to access
securely.

------------------------------------------------------------------------

## Technologies Used

### Frontend

-   React
-   Tailwind CSS

### Backend

-   Python / Flask

### Gateway

-   Nginx Reverse Proxy

### Database

-   SQLite / PostgreSQL / MySQL

### Security Concepts

-   Zero Trust Network Access (ZTNA)
-   Reverse Proxy Architecture
-   Policy-Based Access Control

------------------------------------------------------------------------

## Project Structure

    ztna-gateway
    │
    ├── backend
    │   ├── api
    │   ├── policy_engine
    │   └── authentication
    │
    ├── frontend
    │   └── admin_dashboard
    │
    ├── nginx
    │   └── gateway_config
    │
    ├── database
    │
    └── README.md

------------------------------------------------------------------------

## How It Works

1.  User sends a request to access a protected resource.
2.  Request reaches the **Nginx Reverse Proxy Gateway**.
3.  The gateway forwards an access validation request to the **Policy
    Decision Point (PDP)**.
4.  The PDP checks:
    -   User identity
    -   Access policy
    -   Requested resource
5.  If access is allowed, the gateway forwards the request to the
    protected service.
6.  If access is denied, the request is blocked.
7.  All access attempts are logged for monitoring and auditing.

------------------------------------------------------------------------

## Installation

### Clone the repository

``` bash
git clone https://github.com/afaq-ali1/ztna-gateway.git
cd ztna-gateway
```

### Install dependencies

``` bash
npm install
```

### Run backend

``` bash
python app.py
```

### Start frontend

``` bash
npm run dev
```

### Run Nginx gateway

``` bash
nginx
```

------------------------------------------------------------------------

## Screenshots

Add screenshots such as:

-   Login Page
-   Admin Dashboard
-   Policy Management
-   Access Logs

Example:

    screenshots/
    login.png
    dashboard.png
    policy.png
    logs.png

------------------------------------------------------------------------

## Learning Outcomes

-   Understanding Zero Trust security architecture
-   Implementing reverse proxy gateways
-   Policy-based access control
-   Secure authentication workflows
-   Full stack system design

------------------------------------------------------------------------

## Future Improvements

-   Multi-factor authentication (MFA)
-   Device posture verification
-   OAuth / SSO integration
-   Real-time monitoring dashboard

------------------------------------------------------------------------

## Author

**Afaq Ali**\
Final Year Project -- BS Software Engineering
