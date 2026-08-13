# Coderr/ Frontend Project

![Coderr Logo](assets/logo/logo_coderr.svg)

[![Live Demo](https://img.shields.io/badge/Live-Demo-168C9D?style=for-the-badge&logo=googlechrome&logoColor=white)](https://coderr.juergen-malinowski.de)

> **Live deployment:**  
> The public live demo is based on the [`deployment`](https://github.com/Juergen-Malinowski/Frontend-Project-Coderr/tree/deployment) branch.  
> This `main` branch preserves the original reviewed project version.

This project is a simple frontend built with **Vanilla JavaScript** (plain JavaScript without frameworks). It was specifically developed to help **Developer Akademie** students with backend experience get started with smaller frontend adjustments.

---

## Requirements

- A working Django backend (`Coderr/`) that is **not** included in this project.
- Visual Studio Code with the **Live Server** extension or a similar way to launch `index.html` locally in the browser.
- A separate local backend repository is required for full functionality.
- The backend must run locally at:

```text
http://127.0.0.1:8000/api/
```

---

## Project Structure

This frontend is part of a separated full-stack project setup.

Recommended local structure:

```text
project_coderr/
├── frontend/
└── backend/
```

---

## Usage

1. Make sure the `Coderr/` backend is running.
2. Open this project in **Visual Studio Code**.
3. Right-click the `index.html` file and select **Open with Live Server** to start the project.

---

## Guest Logins

The frontend provides predefined guest login buttons for testing.

Configured guest users:

```text
Customer:
username: KarlKalle
password: Dagi1234

Business:
username: WillWill
password: Dagi1234
```

---

## Frontend Configuration

Important configuration file:

```text
shared/scripts/config.js
```

---

## Project Purpose

This frontend was intentionally built with **Vanilla JavaScript** to achieve the following goals:

- **Easy introduction:** By avoiding frameworks such as React or Angular, the code remains easy to understand and follow.
- **Learning through customization:** Students can modify the code to make smaller adjustments and better understand frontend concepts.
- **Backend integration:** The project can easily be connected to the existing Django backend `Coderr/`.

---

## Notice

This project is intended **exclusively for students of Developer Akademie** and is not released for unrestricted use or redistribution.

---

## View JSDoc

1. Navigate to the `docs/` directory.
2. You can open the project by double-clicking `docs/index.html` or by using the terminal:

   Windows: `start docs/index.html`  
   macOS: `open docs/index.html`  
   Linux: `xdg-open docs/index.html`
