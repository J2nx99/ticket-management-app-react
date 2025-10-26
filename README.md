# TicketApp — Polished React (Tailwind + Framer Motion)

## Overview
This is a polished React implementation (light theme) using Tailwind CSS and Framer Motion. It keeps the same app flows: Landing, Auth (signup/login), Dashboard, Ticket CRUD. Auth and tickets are stored in localStorage.

Session key: `ticketapp_session`
Tickets key: `ticketapp_tickets`
Users key: `ticketapp_users`

## Setup
1. Unzip
2. `npm install`
3. `npm run dev`
4. Open http://localhost:5173

## Notes
- Signup accepts any email/password (including Gmail) and registers the user locally.
- Login accepts registered users only.
- Colors for statuses (from task): open → green (#22C55E), in_progress → amber (#F59E0B), closed → gray (#6B7280).
