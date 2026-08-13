# Coderr Frontend

![Coderr Logo](assets/logo/logo_coderr.svg)

[![Live Demo](https://img.shields.io/badge/Live-Demo-168C9D?style=for-the-badge&logo=googlechrome&logoColor=white)](https://coderr.juergen-malinowski.de)

> **Deployment branch:**  
> This branch contains the configuration used for the public portfolio demo.  
> The [`main`](https://github.com/Juergen-Malinowski/Frontend-Project-Coderr/tree/main) branch preserves the original reviewed project version.

Coderr is the frontend of a freelancer platform that connects customers with business users offering development services.

The frontend is built with **Vanilla JavaScript** and communicates with a separate Django REST Framework backend.

The deployed version is a **non-commercial portfolio and demonstration project** intended exclusively for application and reference purposes.

---

## Live Demo

The deployed Coderr application is available here:

[Open the Coderr Live Demo](https://coderr.juergen-malinowski.de)

The live frontend communicates with the separately deployed Django REST Framework backend.

Backend repository:

[Backend-Project-Coderr](https://github.com/Juergen-Malinowski/Backend-Project-Coderr)

---

## Local Requirements

- A running Coderr Django backend
- Visual Studio Code with the **Live Server** extension or a similar local web server
- The frontend and backend repositories available locally

For local development, the backend is expected at:

```text
http://127.0.0.1:8000/api/
```

---

## Project Structure

The frontend and backend are maintained in separate repositories.

Recommended local structure:

```text
project_coderr/
├── frontend/
└── backend/
```

---

## Local Setup

1. Start the Coderr backend.
2. Open the frontend project in **Visual Studio Code**.
3. Open `index.html` with **Live Server**.
4. Use the application in the browser.

---

## Guest Logins

The deployed demo provides predefined guest accounts for testing.

```text
Customer:
Username: CreativeCat
Password: Testpass123

Business:
Username: PixelForge
Password: Testpass123
```

These accounts are created through the backend demo seed data and are intended exclusively for demonstration and testing.

---

## Frontend Configuration

The central frontend configuration is located in:

```text
shared/scripts/config.js
```

In the `deployment` branch, the frontend communicates with the deployed backend:

```text
https://api.coderr.juergen-malinowski.de/api/
```

The `main` branch preserves the original local development configuration.

---

## Project Purpose

The frontend provides the user interface for the Coderr platform and connects to the backend REST API.

It supports the main platform workflows, including:

- User registration and login
- Customer and business profiles
- Service offers
- Orders
- Reviews
- Guest access for demonstration purposes

The frontend was provided as part of the Developer Akademie training project and was connected to the independently implemented Coderr backend.

---

## Deployment

The public demo uses a separated deployment architecture:

```text
Browser
├── Frontend → ALL-INKL
└── Backend  → Hetzner VM → Nginx → Gunicorn → Django REST Framework
```

Frontend:

```text
https://coderr.juergen-malinowski.de
```

Backend API:

```text
https://api.coderr.juergen-malinowski.de/api/
```

---

## License and Portfolio Use

Coderr was developed as part of the **Developer Akademie GmbH** training program.

The public deployment is provided exclusively as a **non-commercial portfolio demo** for application and reference purposes.

Components provided by Developer Akademie are subject to the **Developer Akademie Learning License (Non-commercial)** included in this repository.

See [`LICENSE.md`](LICENSE.md) for details.
