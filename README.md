# Coderr/ Frontend Project

![Coderr Logo](assets/logo/logo_coderr.svg)

[![Live Demo](https://img.shields.io/badge/Live-Demo-168C9D?style=for-the-badge&logo=googlechrome&logoColor=white)](https://coderr.juergen-malinowski.de)

> **Deployment branch:**  
> This branch contains the configuration used for the public portfolio demo.  
> The [`main`](https://github.com/Juergen-Malinowski/Frontend-Project-Coderr/tree/main) branch preserves the original reviewed project version.

Dieses Projekt ist ein einfaches Frontend, das mit **Vanilla JavaScript** (reines JavaScript ohne Frameworks) erstellt wurde. Es wurde speziell entwickelt, um Schülern der **Developer Akademie** mit Backend-Erfahrung den Einstieg in kleinere Frontend-Anpassungen zu erleichtern.

The deployed version is a **non-commercial portfolio and demonstration project** for application and reference purposes.

---

## Live Demo

The deployed Coderr application is available at:

[Open the Coderr Live Demo](https://coderr.juergen-malinowski.de)

The live frontend communicates with the separately deployed Django REST Framework backend.

---

## Voraussetzungen

- Ein funktionierendes Django-Backend (`Coderr/`), das **nicht** in diesem Projekt enthalten ist.
- Visual Studio Code mit der **Live Server**-Erweiterung oder eine ähnliche Möglichkeit, die `index.html` lokal im Browser zu starten.
- A separate local backend repository is required for full functionality.
- For local development, the backend must run at:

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

## Nutzung

1. Stelle sicher, dass das Backend `Coderr/` läuft.
2. Öffne dieses Projekt in **Visual Studio Code**.
3. Rechtsklicke auf die Datei `index.html` und wähle **Open with Live Server**, um das Projekt zu starten.

---

## Guest Logins

The deployed demo provides predefined guest login buttons for testing.

Configured demo users:

```text
Customer:
username: CreativeCat
password: Testpass123

Business:
username: PixelForge
password: Testpass123
```

These accounts are created as part of the backend demo seed data and are intended exclusively for demonstration and testing.

---

## Frontend Configuration

Important configuration file:

```text
shared/scripts/config.js
```

In the `deployment` branch, the frontend communicates with the deployed backend:

```text
https://api.coderr.juergen-malinowski.de/api/
```

The `main` branch preserves the original local development configuration.

---

## Ziel des Projekts

Dieses Frontend wurde bewusst mit **Vanilla JavaScript** erstellt, um die folgenden Ziele zu erreichen:

- **Einfacher Einstieg**: Durch den Verzicht auf Frameworks wie React oder Angular bleibt der Code leicht verständlich und nachvollziehbar.
- **Lernen durch Anpassung**: Schüler können den Code anpassen, um kleine Änderungen vorzunehmen und Frontend-Konzepte besser zu verstehen.
- **Backend-Erweiterung**: Das Projekt lässt sich einfach an das bestehende Django-Backend `Coderr/` anbinden.

---

## Hinweis

Coderr wurde im Rahmen des Weiterbildungsprogramms der **Developer Akademie GmbH** entwickelt.

Die öffentliche Version dient ausschließlich als **nicht-kommerzielle Portfolio-Demo** zu Bewerbungs- und Referenzzwecken.

Für die von der Developer Akademie bereitgestellten Bestandteile gelten die Bedingungen der im Repository enthaltenen **Developer Akademie Lernlizenz (Nicht-kommerziell)**.

---

## JSDoc - ansehen

1. Navigiere in den Ordner `docs/`.
2. Du kannst das Projekt mit Doppelklick auf `docs/index.html` öffnen oder im Terminal:

Windows:

```text
start docs/index.html
```

macOS:

```text
open docs/index.html
```

Linux:

```text
xdg-open docs/index.html
```
