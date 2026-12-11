# Room Finder — JavaScript + Node.js + MySQL

This project uses the supplied Room Finder HTML/CSS designs, browser JavaScript, an Express/Node.js API, and MySQL. The profile avatar dropdown uses the requested green translucent menu style. The Node server serves the frontend and API from the same origin, so do not open HTML files with `file://` or use Live Server for this project.

## Requirements
- Node.js 18+
- MySQL or XAMPP (start MySQL in the XAMPP Control Panel)

## Setup
1. Copy `.env.example` to `.env` and set your MySQL credentials and a private `SESSION_SECRET`.
2. In phpMyAdmin, import `schema.sql`. This creates the `room_finder` database and its tables.
3. Open a terminal in this folder and run `npm install`.
4. Run `npm start`. Open `http://localhost:3000`.
5. The first server startup creates an administrator account when none exists. Default development credentials are `admin` / `admin`; change `ADMIN_PASSWORD` in `.env` before first startup for a non-demo setup.

## Included functions
- User registration/login/logout with hashed passwords and server-side sessions.
- Profile dropdown showing account name/image, profile settings, notifications, admin dashboard (admins), and logout.
- Profile settings (name, email, phone, optional profile picture and password update).
- Room listing search, admin add/delete room, dashboard statistics, room seeker/registration lists, activity log, contact message storage.
- MySQL schema and basic database health endpoint at `/api/health`.

## Notes
- Profile images are stored as data URLs in MySQL; keep uploads under 2 MB. For a production deployment, use dedicated file/object storage instead.
- The contact form saves messages to `contact_messages`; it does not send email automatically.
- Use a strong session secret and admin password before publishing the site.
