# 🧠 GenCD UI — Frontend

## 🌐 Overview

The **GenCD Frontend** is a **modern, responsive web application** built with **React + TailwindCSS + Vite**.
It provides interactive views for managing projects, repositories, AI documentation generation, and user roles — all seamlessly integrated with the **GenCD API (Django backend)**.

This application focuses on:

* 🚀 **Managing Projects and GitHub Repositories**
* 📄 **Generating Documentation ("Gen Docs Now")**
* 🔐 **Role-Based Access Control (RBAC)**
* 📊 **Analytics & Insights Dashboard**
* 🔔 **Notifications and Invitations System**

---

## ⚙️ Core Features

### 🧭 Dashboard

* Overview of key system metrics: total projects, repositories, generated docs, and users.
* Interactive analytics charts (e.g., total documentation generated, repository types).
* Export analytics as **PDF or HTML**.

---

### 🧩 Projects Management

* Full **CRUD** operations: add, edit, delete, and view projects.
* Displays repository count per project.
* Quick access to related repositories.

---

### 🗂 Repositories Management

* Global repository listing (across all projects).
* Advanced filtering by:

  * Project association
  * Repository type (Public / Private)
* Full CRUD operations.
* **"Gen Docs Now"** button to trigger documentation generation.
* Real-time **console-style live logs** with progress tracking and ETA.
* Editable repository config file with syntax highlighting.

---

### 🧑‍💼 User Management

* Manage all users in the system.
* Edit roles, deactivate, or delete accounts.
* View detailed user info and access levels.

---

### 🧾 Roles & Permissions

* Create, edit, or delete **custom roles**.
* Define **JSON-based permission structures**.
* Built-in protected roles (e.g., Super Admin).

---

### 📩 Invitations

* Invite users via email.
* Assign roles during invitations.
* Manage pending invitations with expiration handling.

---

### ⚙️ Settings

* Configure SSH keys and environment parameters.
* View backend-generated public key.
* Customize frontend preferences and theme controls.

---

### 🔔 Notifications

* Real-time notifications for events (e.g., “Docs generated successfully”).
* Integrated toast and dashboard-level notifications.

---

## 🧱 Tech Stack

| Category               | Technology                |
| ---------------------- | ------------------------- |
| **Frontend Framework** | React (Vite)              |
| **UI Styling**         | TailwindCSS + shadcn/ui   |
| **Charts**             | Recharts                  |
| **Animations**         | Framer Motion             |
| **State Management**   | Zustand                   |
| **Routing**            | React Router v6           |
| **API Communication**  | Axios (REST API)          |
| **Auth Handling**      | JWT Tokens via backend    |
| **Deployment**         | Vercel / Netlify / Docker |

---

## 📁 Directory Structure

```
GenCD_frontend/
│
├── public/                   # Static assets
├── src/
│   ├── components/           # Reusable UI components
│   ├── hooks/                # Custom hooks (auth, API)
│   ├── layouts/              # Dashboard and Auth layouts
│   ├── pages/
│   │   ├── Dashboard/
│   │   ├── Projects/
│   │   ├── Repositories/
│   │   ├── Docs/
│   │   ├── Users/
│   │   ├── Roles/
│   │   ├── Invitations/
│   │   ├── Settings/
│   │   └── Auth/
│   ├── store/                # Zustand global store
│   ├── utils/                # Utility helpers
│   ├── App.jsx               # Main entry
│   └── main.jsx              # Vite entrypoint
│
├── .env                      # Environment variables
├── package.json
├── vite.config.js
└── tailwind.config.js
```

---

## ⚙️ Environment Variables

Create a `.env` file in the project root:

```
VITE_API_BASE_URL=https://api.gencd.com
VITE_ENV=development
VITE_APP_NAME=GenCD
VITE_USE_HTTPS=true
```

---

## 🧑‍💻 Setup Instructions

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/gencdgit/gencd-ui.git
cd gencd-frontend
```

### 2️⃣ Install Dependencies

```bash
npm install
```

### 3️⃣ Run Development Server

```bash
npm run dev
```

### 4️⃣ Build for Production

```bash
npm run build
```

### 5️⃣ Preview Production Build

```bash
npm run preview
```

---

## 🔗 Backend Integration

* Communicates directly with the **GenCD API (Django backend)**.
* Handles authentication via **JWT tokens**.
* All API requests auto-attach authentication headers.
* Configurable **API base URL** via environment variables.

---

## 🚀 Deployment Options

| Platform    | Command / Method                   |
| ----------- | ---------------------------------- |
| **Vercel**  | Connect GitHub repo → Auto Deploy  |
| **Netlify** | `npm run build` → Deploy `dist/`   |
| **Docker**  | `docker build -t gencd-frontend .` |

---

## 🏁 Conclusion

The **GenCD Frontend** delivers a **powerful, intuitive, and modular interface** for managing projects, repositories, and AI documentation generation — all integrated seamlessly with RBAC and real-time monitoring.

---




## Testing Block
test 02