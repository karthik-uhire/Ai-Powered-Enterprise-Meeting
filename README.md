# 🤖 IntellMeet — AI-Powered Enterprise Meeting & Collaboration Platform

> An elegant, high-performance, and secure AI-driven enterprise collaboration platform featuring real-time WebRTC video conferencing, live speech-to-text transcriptions, post-meeting AI summaries, persistent chat channels, interactive Kanban board workspace, and comprehensive analytics.

---

## 📋 Table of Contents
1. [Key Features](#-key-features)
2. [Technology Stack](#-technology-stack)
3. [System Architecture](#-system-architecture)
4. [Getting Started](#-getting-started)
   - [Prerequisites](#prerequisites)
   - [Database & Cache Setup](#1-database--cache-setup)
   - [Backend API Setup](#2-backend-api-setup)
   - [Frontend Client Setup](#3-frontend-client-setup)
5. [Environment Variables](#-environment-variables)
   - [Backend Configuration](#backend-configuration)
   - [Frontend Configuration](#frontend-configuration)
6. [Running the Application](#-running-the-application)
   - [Local Development](#local-development)
   - [Seeding Demo Data](#seeding-demo-data)
   - [Running Tests](#running-tests)
   - [Docker Containers](#docker-containers)
7. [API Endpoints](#-api-endpoints)
8. [Real-Time WebSocket Architecture](#-real-time-websocket-architecture)
9. [Advanced Security & Performance](#-advanced-security--performance)
10. [Deployment](#-deployment)
11. [License & Credits](#-license--credits)

---

## ✨ Key Features

* **🎥 Real-Time Video Conferencing (WebRTC)**
  * Full-mesh multi-peer video and audio streaming.
  * Native screen sharing, hand-raise signaling, and user state controls.
  * Secure meeting locking, lobby entry authorization, and participant control.

* **🧠 Meeting Intelligence (OpenAI Integration)**
  * **Real-time Transcription:** Live Whisper-driven speech-to-text with speaker identification.
  * **AI Summaries:** Automated generation of concise summaries, key decisions, and action items.
  * **Interactive Meeting AI:** Post-meeting Q&A interface allowing users to converse with an AI trained on the meeting transcript.

* **💬 Persistent Chat Workspaces**
  * Direct messaging and channel-based group discussions.
  * Real-time message reactions, status updates, and file attachments via Cloudinary.

* **📋 Integrated Kanban Board**
  * Agile task management board to transition meeting action items directly into execution.
  * Drag-and-drop task movement, due-date reminders, task assignees, and comment threads.

* **📊 Enterprise Analytics**
  * Interactive dashboards built with Recharts displaying meeting hours, frequency, engagement, and team productivity metrics.

* **👥 Team & Workspace Management**
  * Multi-tenant workspace structures with invitation codes, role management (Admin, Member), and workspace logs.

---

## 🛠️ Technology Stack

### Frontend Client
* **Core:** React 19, TypeScript, Vite
* **Styling:** Tailwind CSS (v4)
* **State Management:** Zustand (Client state), Axios + custom hooks (Server state syncing)
* **UI Components:** Framer Motion (animations), Lucide React (icons), Recharts (data visualization)

### Backend API
* **Core:** Node.js, Express
* **Database & Cache:** MongoDB + Mongoose (structured data), Redis (session caching, WebSocket presence tracker, token blacklisting)
* **Real-Time Layer:** Socket.io (WebRTC signaling, chat, notification dispatch)
* **Security:** JWT (JSON Web Tokens), bcryptjs, Helmet, Express Rate Limit, Express Mongo Sanitize

### Third-Party Services
* **Artificial Intelligence:** OpenAI API (GPT-4o for meeting summaries & Chat, Whisper for speech-to-text)
* **Media & File Storage:** Cloudinary Storage API
* **Transactional Email:** SMTP / Nodemailer (password resets, team invitations)

---

## 🏗️ System Architecture

The project is structured as a unified monorepo where the root directory contains the frontend client and the subdirectories house the backend API and Vercel serverless configurations.

```
intellmeet-ai-meeting-platform/
├── api/                   # Vercel Serverless Function entry point
│   └── index.js           # Wraps Express app for serverless execution
├── backend/               # Express API Service
│   ├── src/
│   │   ├── config/        # MongoDB, Redis, Cloudinary, Env configurations
│   │   ├── controllers/   # Controllers containing business logic
│   │   ├── middleware/    # Auth, error handling, rate limiting, files upload, logger
│   │   ├── models/        # Mongoose database models (7 schemas)
│   │   ├── routes/        # Express API endpoints
│   │   ├── seeders/       # Database mock data seeder
│   │   ├── services/      # OpenAI, Nodemailer, JWT, Redis cache integrations
│   │   ├── socket/        # Socket.io handlers (meeting, chat, notifications, presence)
│   │   ├── tests/         # Jest test suites
│   │   └── app.js         # Express app initialization
│   ├── Dockerfile         # Docker configuration for production
│   ├── docker-compose.yml # Development containers (MongoDB & Redis)
│   ├── server.js          # Main Node.js server entry point
│   └── package.json
├── public/                # Static public assets
├── src/                   # React + TypeScript Frontend Application
│   ├── components/        # Reusable global layout elements (Sidebar, Topbar)
│   ├── data/              # Static mocks and constant configurations
│   ├── pages/             # 13 Application page views
│   ├── services/          # API communication wrappers (Axios services)
│   ├── store/             # Zustand global state store
│   ├── utils/             # Styling helper functions
│   ├── App.tsx            # Main application router and core layout
│   └── main.tsx           # Vite application entry point
├── package.json           # Root package file for Frontend client
├── vite.config.ts         # Vite bundler configurations
└── vercel.json            # Vercel routing, rewrite, and redirect configurations
```

---

## 🚀 Getting Started

### Prerequisites
* **Node.js** v18+ installed on your system.
* **MongoDB** (Local instance or MongoDB Atlas Cloud database).
* **Redis** (Local service running on port 6379, or Redis Cloud URI).
* **OpenAI API Key** (for speech-to-text transcriptions and summaries).
* **Cloudinary Account** (for saving user avatars and chat attachments).

---

### 1. Database & Cache Setup

You can run MongoDB and Redis locally, or use Docker to launch them instantly:

```bash
cd backend
docker-compose up -d
```
*This starts MongoDB on `localhost:27017` and Redis on `localhost:6379`.*

---

### 2. Backend API Setup

1. Navigate to the backend directory and install dependencies:
   ```bash
   cd backend
   npm install
   ```

2. Setup the environment configuration file:
   ```bash
   cp .env.example .env
   ```
   *Edit `.env` and fill in your connection strings and API keys (details below).*

---

### 3. Frontend Client Setup

1. Return to the root directory and install dependencies:
   ```bash
   cd ..
   npm install
   ```

2. Configure environment file (if customization is needed):
   Create a `.env` file at the root:
   ```env
   VITE_API_URL=http://localhost:5000/api
   ```

---

## 🔑 Environment Variables

### Backend Configuration (`backend/.env`)

Ensure the following variables are defined in your backend environment:

```env
# Server configuration
PORT=5000
NODE_ENV=development
CLIENT_URL=http://localhost:5173

# Databases
MONGO_URI=mongodb://localhost:27017/intellmeet
REDIS_URL=redis://localhost:6379

# JWT Security
JWT_SECRET=your_jwt_access_secret_key
JWT_REFRESH_SECRET=your_jwt_refresh_secret_key
JWT_ACCESS_EXPIRATION=15m
JWT_REFRESH_EXPIRATION=7d

# OpenAI Services
OPENAI_API_KEY=sk-proj-...

# Cloudinary Asset Storage
CLOUDINARY_CLOUD_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

# Transactional Email (SMTP Provider)
SMTP_HOST=smtp.mailtrap.io
SMTP_PORT=2525
SMTP_USER=your_smtp_username
SMTP_PASS=your_smtp_password
SMTP_FROM=noreply@intellmeet.com
```

### Frontend Configuration (`.env` in root)
```env
VITE_API_URL=http://localhost:5000/api
```

---

## 🏃 Running the Application

### Local Development

1. **Start Backend Server:**
   ```bash
   cd backend
   npm run dev
   ```
   *The backend starts at `http://localhost:5000`.*

2. **Start Frontend Server:**
   In a separate terminal (in the root directory):
   ```bash
   npm run dev
   ```
   *The frontend starts at `http://localhost:5173`.*

---

### Seeding Demo Data

To seed the database with mock workspaces, channels, user accounts, and tasks:

```bash
cd backend
npm run seed
```

Once seeded, you can sign in with these credentials:

| Role | Email | Password |
| :--- | :--- | :--- |
| **Admin** | `admin@intellmeet.com` | `Admin@123` |
| **Member (Alice)** | `alice@intellmeet.com` | `Alice@123` |
| **Member (Bob)** | `bob@intellmeet.com` | `Bob@1234` |

---

### Running Tests

Backend unit and integration tests are managed via Jest. To run the test suite:

```bash
cd backend
npm test
```

---

### Docker Containers

To compile and launch the entire backend API via Docker:

```bash
cd backend
# Build image
docker build -t intellmeet-backend .

# Run container
docker run -p 5000:5000 --env-file .env intellmeet-backend
```

---

## 🔗 API Endpoints

The API is fully versioned under `/api/` and `/api/v1/`.

| Component | Path | Actions / Methods | Description |
| :--- | :--- | :--- | :--- |
| **Authentication** | `/api/auth` | `POST /register`, `POST /login`, `POST /logout`, `POST /refresh-token` | Sign up, session management, token refresh |
| **Users** | `/api/users` | `GET /profile`, `PUT /profile`, `POST /avatar`, `GET /search` | View profile details, update user attributes and avatars |
| **Meetings** | `/api/meetings` | `GET /`, `POST /`, `GET /:id`, `DELETE /:id`, `POST /:id/join` | Create, retrieve, schedule, and join video conference rooms |
| **Messages** | `/api/messages` | `GET /channel/:channelId`, `POST /` | Fetch channel chat history and send workspace messages |
| **Tasks** | `/api/tasks` | `GET /`, `POST /`, `PUT /:id`, `PUT /:id/reorder`, `DELETE /:id` | Kanban board cards CRUD operations, stage transitions, comments |
| **Teams** | `/api/teams` | `GET /workspaces`, `POST /workspaces`, `POST /invite` | Create collaborative team environments, update member roles |
| **Notifications** | `/api/notifications`| `GET /`, `PUT /:id/read`, `PUT /read-all` | Manage user-specific system alerts, messages, and invites |
| **AI Services** | `/api/ai` | `POST /transcribe`, `POST /summarize`, `POST /chat` | Execute speech-to-text Whisper APIs, summarize audio, and query meeting AI |
| **Analytics** | `/api/analytics` | `GET /dashboard`, `GET /team-stats` | Recharts dashboard data aggregation (usage trends, sentiment) |

---

## 📡 Real-Time WebSocket Architecture

Socket.io runs parallel to the HTTP server to power the dynamic interactive components of IntellMeet:

### Namespaces
1. **`/meeting`**: Direct WebRTC signaling bridge (`offer`, `answer`, `ice-candidate`), peer tracking, camera/microphone muting states sync, and screenshare broadcasts.
2. **`/presence`**: User tracking to display current online, busy, in-meeting, or offline statuses across workspaces.
3. **`/notifications`**: Direct real-time dispatch of task assignments, system alerts, and workspace invites.

### Authentication
WebSockets are authenticated on connection using the standard access token:
```javascript
import { io } from 'socket.io-client';

const socket = io('http://localhost:5000/meeting', {
  auth: { token: accessToken }
});
```

---

## 🔐 Advanced Security & Performance

* **HttpOnly Cookie Authentication:** JWT tokens are sent to clients via `httpOnly`, `secure`, and `sameSite` cookies to prevent XSS-based token theft.
* **Token Rotation:** Silent refresh token rotation architecture invalidates old tokens upon exchange to avoid replay attacks.
* **Token Blacklisting:** Invalidation of logged-out or compromised sessions is tracked in Redis memory.
* **SQL/NoSQL Injection Prevention:** Body sanitization via `express-mongo-sanitize` strip queries of potential operator injections.
* **Strict Rate Limiting:** Prevent DDoS and brute force attacks on high-value paths:
  * General requests: 100 requests per 15 minutes.
  * Authentication requests: 10 requests per 15 minutes.
  * AI Service requests: 20 calls per hour.
* **Network Security Header Enforcement:** Helmet configured to mandate secure frame permissions, cross-origin policies, and HTTPS-only content.
* **Response Cache:** Redis caches analytical data and workspace structure logs to reduce database pressure.

---

## 🌐 Deployment

### Vercel Deployment

The application configuration includes a `vercel.json` file designed to run both the React SPA and the backend API as a Serverless function:

1. Connect the repository to Vercel.
2. The root folder is identified automatically.
3. Vercel routes `/api/*` and `/socket.io/*` dynamically redirect to `api/index.js` to process requests.
4. Make sure to define the Backend environment variables inside your Vercel Project Settings.

---

## 📄 License & Credits

Designed and developed by the **IntellMeet** engineering team.
* **Copyright © 2026 Zidio Development.** All rights reserved.
* Built under the standard enterprise licensing terms.
