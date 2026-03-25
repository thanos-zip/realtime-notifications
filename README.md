> ⚠️ This repo is a starting point, not a solution. 
> You will get stuck. That's the point. Google is your best friend.

# Real Time Notifications

> Trigger and receive live notifications between users without ever refreshing the page.

## What You Will Learn
- How WebSockets work and why they exist
- How to build real time features with Socket.io
- How to manage connected users on a backend
- How to integrate real time events into a React frontend

## Tech Stack
- Node.js
- Express
- Socket.io
- PostgreSQL
- React
- Railway (backend deployment)
- Vercel (frontend deployment)

## Getting Started

### Prerequisites
- Node.js 18+ installed
- PostgreSQL installed or Railway database

### Installation
```bash
# Backend
git clone https://github.com/thanos.zip/realtime-notifications
cd realtime-notifications/backend
npm install
cp .env.example .env
npm run dev

# Frontend
cd ../frontend
npm install
npm run dev
```

## Project Structure
```
realtime-notifications/
├── backend/
│   ├── index.js                  # Server and Socket.io setup here
│   ├── events/
│   │   └── notifications.js      # Socket event handlers here
│   ├── db/
│   │   └── index.js             # Database connection here
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── App.jsx              # Main component
│   │   ├── socket.js            # Socket.io client setup here
│   │   └── components/
│   │       └── NotificationBell.jsx  # UI component here
│   └── package.json
└── README.md
```

## What To Build
- Set up a Socket.io server alongside Express
- Let users connect with a username
- Build a trigger endpoint — POST /notify sends a notification to a specific user
- Display incoming notifications in real time in the React frontend
- Show a notification bell with unread count
- Mark notifications as read on click
- Deploy backend on Railway, frontend on Vercel

## Stretch Goals
- Add notification persistence — store in PostgreSQL so they survive refresh
- Add notification types — info, warning, success
- Build a broadcast feature — send to all connected users at once

## Resources
- https://socket.io/docs/v4/
- https://socket.io/docs/v4/client-api/
- https://railway.app/docs

---
Built for [@thanos.zip](https://instagram.com/thanos.zip) followers.
