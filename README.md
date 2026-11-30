# TaskFlow

A full-stack project and task management workspace using Vanilla HTML/CSS/JS, Express, MongoDB/Mongoose, JWT, bcrypt and Socket.IO.

## Run locally
1. Install Node.js 20+.
2. Run `npm install`.
3. Copy `.env.example` to `.env` and fill in MongoDB Atlas URI and a long random JWT secret.
4. Run `npm run dev` and open `http://localhost:4000`.

## Deploy
**Backend + realtime:** deploy this repository as a Render Web Service. Build: `npm install`; start: `npm start`. Set `MONGODB_URI`, `JWT_SECRET`, and `CLIENT_ORIGIN` (your exact Vercel site origin). Health check: `/api/health`.

**Frontend:** import this repository into Vercel; Framework: Other; Output Directory: `public`; Build command: empty. Set `public/config.js` to your Render service origin before deployment. Socket.IO requires a persistent Node host; Vercel Functions do not provide a WebSocket server, so the backend is intentionally deployed separately.

Never commit `.env`. Restrict Atlas network access to your backend and use HTTPS in production. Before public launch, add email verification, password reset, transactional email and stronger abuse controls.

## Included
JWT registration/login, user profile, project creation/edit/delete, adding existing users by email, task creation/edit/delete, assignment, priorities, deadlines, Kanban drag-and-drop, task comments, notifications, project-room Socket.IO updates and responsive layouts.
