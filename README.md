 <div align="center">

# 🚀 Pipeline AI – CRM Integration Platform

**A modular, full-stack integration platform connecting third-party business applications through OAuth 2.0 and REST APIs.**

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![OAuth 2.0](https://img.shields.io/badge/OAuth_2.0-Secure-2EA44F?style=for-the-badge)](https://oauth.net/2/)

[Overview](#-about-the-project) • [Features](#-key-features) • [Architecture](#-oauth-20-workflow) • [Tech Stack](#-technology-stack) • [Installation](#️-installation-and-setup)

</div>

---

## 📌 About the Project

**Pipeline AI** is a full-stack CRM integration platform designed to simplify the process of connecting external SaaS applications and retrieving business data through API integrations.

The application provides an interactive React interface where users can select an integration, authorize access to an external platform, and retrieve information through a FastAPI backend.

The primary implementation focuses on **HubSpot CRM integration**, using OAuth 2.0 authorization to connect HubSpot accounts and retrieve contact records.

The platform also includes integration modules for Airtable and Notion, following a modular architecture that supports extending the application with additional third-party connectors.

## ✨ Key Features

| Feature | Description |
|---|---|
| 🔐 OAuth 2.0 | HubSpot authorization code flow with state validation and token exchange. |
| 👥 CRM Data Retrieval | Retrieve contact records using the HubSpot CRM API. |
| ⚡ Redis Storage | Temporarily store OAuth state and credential responses. |
| 🔄 Standardized Data | Transform external API responses into a common `IntegrationItem` structure. |
| ⚛️ React Interface | Interactive frontend for connecting integrations and loading data. |
| 🚀 FastAPI Backend | Asynchronous backend endpoints for authentication and API communication. |
| 🧩 Modular Architecture | Separate integration modules for different third-party platforms. |

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, JavaScript, HTML5, CSS3 |
| Backend | Python 3.11+, FastAPI, Uvicorn |
| Authentication | OAuth 2.0 |
| External API | HubSpot CRM REST API |
| Temporary Storage | Redis, Memurai |
| Version Control | Git, GitHub |
| Development Environment | Visual Studio Code |

## 🔐 OAuth 2.0 Workflow

The HubSpot integration follows the OAuth 2.0 authorization code flow.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant FE as React Frontend
    participant BE as FastAPI Backend
    participant R as Redis
    participant HS as HubSpot

    User->>FE: Select HubSpot
    FE->>BE: Request authorization URL
    BE->>R: Store OAuth state
    BE-->>FE: Return authorization URL
    FE->>HS: Redirect to authorization page
    User->>HS: Grant requested permissions
    HS-->>BE: Authorization callback
    BE->>R: Retrieve and validate state
    BE->>HS: Exchange authorization code
    HS-->>BE: Return access token
    BE->>R: Temporarily store credentials
    BE->>HS: Request CRM contacts
    HS-->>BE: Return contact records
    BE-->>FE: Return IntegrationItems
    FE-->>User: Display retrieved data
```

## 🏗️ Project Structure

```text
Pipeline-AI/
│
├── backend/
│   ├── integrations/
│   │   ├── airtable.py
│   │   ├── hubspot.py
│   │   ├── integration_item.py
│   │   └── notion.py
│   │
│   ├── main.py
│   ├── redis_client.py
│   └── requirements.txt
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── integrations/
│   │   │   ├── airtable.js
│   │   │   ├── hubspot.js
│   │   │   ├── notion.js
│   │   │   └── slack.js
│   │   ├── App.js
│   │   ├── data-form.js
│   │   └── integration-form.js
│   │
│   └── package.json
│
├── Pipeline AI/
│   ├── src/
│   ├── AGENTS.md
│   ├── CLAUDE.md
│   ├── HUBSPOT_PROJECTS.md
│   └── hsproject.json
│
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.11 or later
- Node.js and npm
- Git
- Redis or Memurai (Windows)
- HubSpot Developer Account

### 1. Clone the Repository

```bash
git clone https://github.com/chandurohit2004-cpu/pipeline-ai-hubspot-integration.git

cd pipeline-ai-hubspot-integration
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the `backend/` directory.

Add your HubSpot application credentials:

```env
HUBSPOT_CLIENT_ID=your_hubspot_client_id
HUBSPOT_CLIENT_SECRET=your_hubspot_client_secret
```

Use the exact environment variable names configured in the backend source code.

Configure the HubSpot application's redirect URI:

```text
http://localhost:8000/integrations/hubspot/oauth2callback
```

Never commit your `.env` file or expose actual credentials.

### 4. Start Redis

Make sure Redis or Memurai is running and accessible at:

```text
localhost:6379
```

On Windows, Memurai can be used as a Redis-compatible alternative without Docker.

### 5. Start the Backend

From the backend directory:

```bash
uvicorn main:app --reload
```

Backend URL:

`http://127.0.0.1:8000`

Interactive API documentation:

`http://127.0.0.1:8000/docs`

### 6. Frontend Setup

Open a separate terminal and navigate to the frontend:

```bash
cd frontend
```

Install the dependencies:

```bash
npm install
```

Start the React application:

```bash
npm run start
```

Frontend URL:

`http://localhost:3000`

## 🔒 Security

- Store API credentials in environment variables.
- Exclude `.env` files from version control.
- Never publish access tokens, client secrets, or private credentials.
- Generate and validate OAuth state values during authorization.
- Request only the permissions required by the integration.
- Avoid committing Redis database dumps or other temporary credential data.

## 🎯 Learning Outcomes

This project demonstrates practical experience with full-stack application development, third-party API integration, OAuth 2.0 authentication, asynchronous programming, frontend-backend communication, and temporary data management.

It also provides a foundation for developing additional integrations and connecting multiple business applications through a modular architecture.

## 👨‍💻 Author

**Chandrahas**

Computer Science and Engineering Student

GitHub: [@chandurohit2004-cpu](https://github.com/chandurohit2004-cpu)

---

<div align="center">

**Built with React, FastAPI, Python, and Redis.**

⭐ If you find this project interesting, feel free to explore the repository!

</div>
