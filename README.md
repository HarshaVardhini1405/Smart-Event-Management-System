# Smart Event Management System

**Student submission folder:** 231FA04B99  
**Project type:** Full-stack web application (MERN stack)

## Project overview

This project is an event management and booking web application. The supplied codebase includes attendee, organizer, and administrator workflows; event listing and management; registrations; ticket/QR functionality; and a React frontend with an Express/MongoDB backend. Confirm the exact behavior locally before describing any feature as working in the submitted build.

## Technology stack in the supplied codebase

- Frontend: React, Vite, React Router, Tailwind CSS, Axios
- Backend: Node.js, Express, Mongoose
- Database: MongoDB
- Authentication: JWT and bcrypt

## Folder structure

```text
client/       React frontend
server/       Express API and database models
assets/       Existing project screenshots
README.md     This project guide
LICENSE       Original MIT license
```

## Setup

Prerequisites: Node.js 18 or later, npm, and a MongoDB database.

1. Open this folder in VS Code.
2. Configure the environment variables using `server/.env.example` as a reference. Create `server/.env`; do not commit real passwords, tokens, or database credentials.
3. Install and start the backend:

   ```bash
   cd server
   npm install
   npm run dev
   ```

4. In a second terminal, install and start the frontend:

   ```bash
   cd client
   npm install
   npm run dev
   ```

5. Open the local URL printed by Vite. Configure `CLIENT_URL` and the database connection as required by the backend configuration.

## Academic adaptation and attribution

This submission folder is based on the publicly available **Event Booking System** codebase by **Serkanby**. The original MIT license is retained in `LICENSE`, and the original author information remains in the package metadata. Renaming the folder or browser title does not make the underlying code original work.

For an academic submission, record the specific changes you personally implement in `STUDENT_CONTRIBUTIONS.md`, cite the upstream repository, and follow your department's rules for using third-party code. Do not claim unimplemented features or tests as completed.

## Verification status

The source files have been organized and the browser title has been updated. Dependency installation, database configuration, runtime behavior, and automated tests have **not** been verified in this prepared copy. Complete the checklist in `TESTING_CHECKLIST.md` before submission and report the actual results.
