# replit.md

## Overview

This is a real-time camera streaming application built with Python/Flask and WebSockets. It allows an admin to manage up to 5 camera links, each with its own authentication credentials. Mobile devices (likely phones with OTG/USB cameras) stream video frames via WebSocket to a server, which relays them to viewers in real-time. The interface is in Vietnamese, suggesting it's built for Vietnamese users.

**Core workflow:**
1. Admin logs in to a dashboard to manage 5 camera links and their credentials
2. Each camera link (`/1` through `/5`) requires its own login (set by admin)
3. A streamer connects to a camera link and sends video frames via WebSocket
4. Viewers watch the live stream at `/viewer/<link_id>`

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Backend: Flask + Flask-SocketIO (Python)
- **Framework:** Flask serves as the web framework for HTTP routes and template rendering
- **Real-time communication:** Flask-SocketIO with eventlet async mode handles WebSocket connections for live video streaming
- **Monkey patching:** eventlet.monkey_patch() is called at the top of main.py to enable cooperative multithreading, which is required for SocketIO with eventlet
- **Session-based auth:** Flask sessions handle both admin authentication and per-link authentication (stored as `session['admin_logged_in']` and `session[f'link_{id}_auth']`)

### Frontend: Server-rendered templates (Jinja2)
- **templates/login.html** — Shared login form used for both admin and camera link authentication
- **templates/admin.html** — Admin dashboard with a grid of 5 camera link management cards; allows updating credentials per link
- **templates/index.html** — Camera streamer page (for the phone/device capturing video via OTG/USB camera)
- **templates/viewer.html** — Viewer page that displays the live stream, with status indicator and control buttons
- **Styling:** All CSS is inline within templates; dark theme throughout

### Database: PostgreSQL
- **Connection:** Direct psycopg2 connection using `DATABASE_URL` environment variable
- **Cursor:** Uses `RealDictCursor` for dictionary-style row access
- **Purpose:** Stores camera link credentials (username/password per link_id, with link_id 1-5)
- **Schema (inferred):** A credentials table with at minimum `link_id`, `username`, and `password` columns

### Authentication
- **Admin auth:** Username/password from environment variables (`ADMIN_USERNAME`, `ADMIN_PASSWORD`), defaults to admin/123
- **Link auth:** Per-link credentials stored in PostgreSQL, managed through admin dashboard
- **Decorator:** `@login_required` decorator protects admin routes by checking `session['admin_logged_in']`

### Routing Structure
- `/` — Redirects to admin login
- `/admin_login` — Admin login page (implied by redirect)
- `/admin` — Admin dashboard (implied)
- `/<int:link_id>` — Camera streamer page (1-5), requires link-specific auth
- `/link_login/<link_id>` — Login page for individual camera links (implied)
- `/viewer/<link_id>` — Live stream viewer page
- `/logout` — Admin logout

### WebSocket Architecture
- Video frames are sent from the streamer (index.html) to the server via SocketIO
- The server relays frames to all connected viewers in the appropriate room
- Rooms are likely organized by link_id so each camera stream is isolated

### Note on Node.js Files
- `package.json` and `index.js` exist but are essentially unused — the project is Python-based
- The Node.js setup only has `@types/node` as a dependency and an empty `index.js`
- The actual application entry point is `main.py`

## External Dependencies

### Python Packages (requirements.txt)
- **flask** — Web framework
- **flask-socketio** — WebSocket support for real-time streaming
- **eventlet** — Async networking library used as SocketIO's async backend
- **psycopg2-binary** — PostgreSQL database driver
- **gunicorn** — Production WSGI server

### Environment Variables Required
| Variable | Purpose | Default |
|----------|---------|---------|
| `DATABASE_URL` | PostgreSQL connection string | None (required) |
| `SECRET_KEY` | Flask session encryption key | `'secret!'` |
| `ADMIN_USERNAME` | Admin login username | `'admin'` |
| `ADMIN_PASSWORD` | Admin login password | `'123'` |

### Database
- **PostgreSQL** — Used for storing per-link authentication credentials
- Must be provisioned and `DATABASE_URL` set before the app can function

### Runtime
- Python 3.10.13 (specified in runtime.txt)