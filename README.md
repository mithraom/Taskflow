# TaskFlow

A full-stack, real-time collaborative project management application built with the **MERN stack** (MongoDB, Express.js, React.js, Node.js). Teams organize work into **Workspaces → Boards → Lists → Cards**, and every change is synchronized instantly across all connected users using WebSockets.

**Live Demo:** `<your-vercel-url>`
**Backend API:** `https://taskflow-api-w9ht.onrender.com`

> The backend runs on Render's free tier, so the first request after a period of inactivity may take up to ~50 seconds while the server wakes up.

---

## Problem Statement

Most simple task-tracking tools are either single-user, or collaborative but stale: changes only appear after a manual refresh. Teams end up working from outdated information, duplicating work, or asking "who moved this?". TaskFlow solves this by making the shared board a live view, so every collaborator sees the same state at the same moment.

---

## Features

**Authentication & Accounts**
- Signup / login with bcrypt-hashed passwords
- JWT authentication (short-lived access token + long-lived refresh token)
- Protected routes on both the API (middleware) and the frontend (route guards)
- Profile page: edit name/email, change password
- Form validation, show/hide password toggle, password strength meter

**Project Management**
- Create / delete Workspaces and Boards
- Create / delete Lists and Cards
- Card detail modal with description, due date, and comment thread
- Drag-and-drop cards within a list and across lists (position persisted to the database)
- Search cards across all boards (debounced)

**Collaboration**
- Invite teammates to a workspace by email
- Team page showing members and roles (Owner / Member); owners can remove members
- Real-time sync for workspaces, boards, lists, and cards
- Live presence indicators showing who is currently viewing a board
- Cards briefly highlight when changed by another user

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS, React Router, dnd-kit, Axios, Socket.io-client |
| Backend | Node.js, Express.js, TypeScript, Socket.io |
| Database | MongoDB Atlas, Mongoose ODM |
| Auth | JSON Web Tokens (jsonwebtoken), bcryptjs |
| Deployment | Vercel (frontend), Render (backend), MongoDB Atlas (database) |
| Version Control | Git & GitHub |

---

## Architecture

```
┌──────────────┐   HTTPS (REST)    ┌──────────────────┐   Mongoose   ┌───────────────┐
│  React app   │ ────────────────► │  Express API     │ ───────────► │ MongoDB Atlas │
│  (Vercel)    │                   │  (Render)        │              └───────────────┘
│              │ ◄──────────────── │                  │
│              │   WebSocket       │  Socket.io       │
│              │ ◄───────────────► │  (rooms/board)   │
└──────────────┘                   └──────────────────┘
```

**How a real-time update works:** a user drags a card → the client sends `PUT /api/cards/:id` → the server updates MongoDB → the server emits `card:updated` to the Socket.io room for that board → every other client in the room receives the event and updates its React state without refreshing.

### Data Model

```
User
Workspace  ── members[] (embedded: user ref + role)
  └── Board     (ref: Workspace)
        └── List     (ref: Board)
              └── Card     (ref: List, optional assignee ref: User)
                    └── Comment  (ref: Card, ref: User)
```

---

## Project Structure

```
project-manager-app/
├── client/
│   └── src/
│       ├── api/            # Axios instance (reads VITE_API_URL)
│       ├── components/     # CardModal, SearchBar
│       ├── context/        # AuthContext
│       └── pages/          # Landing, Login, Signup, Dashboard,
│                           # BoardView, Profile, TeamMembers
└── server/
    └── src/
        ├── middleware/     # JWT authenticate middleware
        ├── models/         # User, Workspace, Board, List, Card, Comment
        ├── routes/         # auth, workspaces, boards, lists, cards, comments
        ├── socket.ts       # Socket.io setup, rooms, presence
        └── index.ts        # App entry point
```

---

## Getting Started (Local Development)

### Prerequisites
- Node.js 18+
- A MongoDB instance (local MongoDB or a free MongoDB Atlas cluster)

### 1. Clone the repository

```bash
git clone https://github.com/mithraom/Taskflow.git
cd Taskflow
```

### 2. Set up the backend

```bash
cd server
npm install
```

Create `server/.env`:

```
MONGODB_URI=mongodb://localhost:27017/taskflow
JWT_SECRET=replace-with-a-long-random-string
JWT_REFRESH_SECRET=replace-with-a-different-long-random-string
PORT=5000
```

Start the development server:

```bash
npm run dev
```

### 3. Set up the frontend

```bash
cd ../client
npm install
```

Create `client/.env`:

```
VITE_API_URL=http://localhost:5000
```

Start the frontend:

```bash
npm run dev
```

Open `http://localhost:5173`.

---

## Environment Variables

| File | Variable | Description |
|---|---|---|
| `server/.env` | `MONGODB_URI` | MongoDB connection string |
| `server/.env` | `JWT_SECRET` | Secret for signing access tokens |
| `server/.env` | `JWT_REFRESH_SECRET` | Secret for signing refresh tokens |
| `server/.env` | `PORT` | Server port (default 5000) |
| `client/.env` | `VITE_API_URL` | Base URL of the backend (no trailing slash) |

`.env` files are git-ignored and must never be committed.

---

## Deployment

| Service | Platform | Notes |
|---|---|---|
| Database | MongoDB Atlas | Network access set to `0.0.0.0/0` so the hosted backend can connect |
| Backend | Render | Root directory `server`; build: `npm install && npm run build`; start: `npm run start` |
| Frontend | Vercel | Root directory `client`; environment variable `VITE_API_URL` set to the Render URL |

The backend is compiled to JavaScript ahead of time (`tsc` → `dist/`) and run with plain `node`, since live TypeScript compilation (`ts-node`) exceeds the free tier's memory limit.

---

## API Reference

All routes except signup/login/refresh require the header `Authorization: Bearer <accessToken>`.

**Auth** — `/api/auth`

| Method | Route | Description |
|---|---|---|
| POST | `/signup` | Create an account |
| POST | `/login` | Log in |
| POST | `/refresh` | Get a new access token |
| GET | `/me` | Get current user |
| PUT | `/me` | Update name / email |
| PUT | `/me/password` | Change password |

**Workspaces** — `/api/workspaces`

| Method | Route | Description |
|---|---|---|
| POST | `/` | Create workspace |
| GET | `/` | List workspaces the user belongs to |
| GET | `/:id` | Get one workspace |
| GET | `/:id/members` | List members (populated) |
| PUT | `/:id` | Rename workspace |
| POST | `/:id/invite` | Invite a user by email |
| DELETE | `/:id/members/:userId` | Remove a member |
| DELETE | `/:id` | Delete workspace |

**Boards** — `/api/boards`

| Method | Route | Description |
|---|---|---|
| POST | `/` | Create board |
| GET | `/workspace/:workspaceId` | Boards in a workspace |
| GET | `/:id` | Get one board |
| PUT | `/:id` | Update board |
| DELETE | `/:id` | Delete board |

**Lists** — `/api/lists`

| Method | Route | Description |
|---|---|---|
| POST | `/` | Create list |
| GET | `/board/:boardId` | Lists in a board |
| PUT | `/:id` | Update list |
| DELETE | `/:id?boardId=` | Delete list |

**Cards** — `/api/cards`

| Method | Route | Description |
|---|---|---|
| POST | `/` | Create card |
| GET | `/search?q=` | Search cards by title |
| GET | `/list/:listId` | Cards in a list |
| PUT | `/:id` | Update / move card |
| DELETE | `/:id?boardId=` | Delete card |

**Comments** — `/api/comments`

| Method | Route | Description |
|---|---|---|
| GET | `/card/:cardId` | Comments on a card |
| POST | `/` | Add a comment |
| DELETE | `/:id?boardId=` | Delete a comment |

---

## Real-Time Events (Socket.io)

**Client → Server**

| Event | Payload | Purpose |
|---|---|---|
| `join-board` | `{ boardId, userName }` | Join a board's room and register presence |
| `leave-board` | `boardId` | Leave the room |

**Server → Client**

| Event | Scope | Purpose |
|---|---|---|
| `presence:update` | Board room | Current viewers of the board |
| `card:created` / `card:updated` / `card:deleted` | Board room | Card changes |
| `list:created` / `list:updated` / `list:deleted` | Board room | List changes |
| `comment:created` / `comment:deleted` | Board room | Comment changes |
| `workspace:created` / `workspace:updated` / `workspace:deleted` | All clients | Workspace changes |
| `board:created` / `board:updated` / `board:deleted` | All clients | Board changes |

---

## Known Limitations

- Workspace and board events are broadcast to all connected clients rather than scoped per user or workspace; board-level events are room-scoped.
- Workspace access checks on some routes rely on authentication only; per-workspace authorization (beyond Owner/Member roles for member management) is a planned improvement.
- The free-tier backend sleeps after inactivity, causing a delayed first request.

## Future Improvements

- Per-workspace authorization on all board/list/card routes
- Card assignment UI, labels, and notifications
- Activity log and analytics dashboard
- File attachments on cards
- Automatic access-token refresh on the client

---

## Author

Built as a Full Stack Development lab project.
GitHub: [@mithraom](https://github.com/mithraom)
