## January 29, 2025
Bran laid out 2 possibly tech stack possibilities. The first is all based on python(simpler) and the second is based on python and vue(more scalable but requires javascript and steeper learning curve).

We are still in discussions about which tech we will ultimately use. For the moment we are leaning towards a full tech stack so that we can focus more on the git/GitHub side of the project.


# Project Overview: Full Python Stack (Django-Based)
### Tech Stack:
Backend: Django with Django Rest Framework (DRF) (Python)
Frontend: Django templates with Jinja2 (Python) (or optional HTMX for interactivity)
Database: SQLite (for development) or PostgreSQL (for production)
Real-time Communication: Django Channels (Python WebSockets)
Authentication: Django built-in authentication (Python) with JWT or session-based authentication
Deployment: Railway, Fly.io, or Render for backend; static frontend hosted within Django

## Technology Breakdown:
#### Backend (Python-based)
Django (Python) – Full-stack web framework with built-in authentication, ORM, and templating.
Django Rest Framework (Python) – API support for frontend interaction.
Django Channels (Python) – WebSocket-based real-time messaging.
SQLite (Python) or PostgreSQL – Database for storing user data and messages.
JWT (Python - djangorestframework-simplejwt) – Authentication and user sessions.
Django Middleware (Python) – Handles security, authentication, and API request processing.
Django ORM (Python) – Built-in database interaction without raw SQL.
Jinja2 Templates (Python) – Server-rendered HTML for the frontend.

#### Frontend (Python-based)
Django Templates (Jinja2) – Backend-rendered HTML pages (no JavaScript required).
HTMX (Optional, Python-based) – Lightweight interactivity without JavaScript.
Bootstrap or Tailwind CSS – Frontend styling without JavaScript.

#### Real-time Communication
WebSockets (Python - Django Channels) – Real-time chat messages and notifications.

#### Deployment
Docker (optional) – Containerized Django app.
Railway / Fly.io / Render – Simple hosting for Python web applications.
Static files served via Django – No need for Vercel/Netlify.

##
##

# Project Overview: FastAPI + Vue.js Stack
### Tech Stack:
Backend: FastAPI (Python) with SQLAlchemy ORM
Frontend: Vue.js (JavaScript) for UI, using Axios for API requests
Database: SQLite (for development) or PostgreSQL (for production)
Real-time Communication: FastAPI WebSockets (Python) for chat messaging
Authentication: JWT authentication with FastAPI (Python)
Deployment: Vercel (frontend), Railway/Fly.io/Render (backend)

## Technology Breakdown:
#### Backend (Python-based)
FastAPI (Python) – High-performance API framework, auto-generates OpenAPI documentation.
SQLAlchemy ORM (Python) – Database ORM for interacting with SQLite/PostgreSQL.
SQLite (Python) or PostgreSQL – Database for storing users, messages, and channels.
WebSockets (Python - FastAPI WebSockets) – Real-time chat feature.
JWT (Python - pyjwt) – Authentication and user session management.
CORS Middleware (Python - FastAPI) – Allows frontend to interact with backend API.
Pydantic (Python) – Data validation and request serialization.
Dependency Injection (Python - FastAPI) – Simplifies API dependency management.

#### Frontend (JavaScript-based)
Vue.js (JavaScript) – Frontend framework for dynamic UI.
Vue Router (JavaScript) – Client-side navigation.
Pinia or Vuex (JavaScript) – State management for chat and user sessions.
Axios (JavaScript) – API requests to the FastAPI backend.
Tailwind CSS or Bootstrap (CSS) – UI styling.
WebSockets (JavaScript - Browser API) – Real-time chat updates.

#### Real-time Communication
WebSockets (Python - FastAPI WebSockets) – Backend handles chat messages.
Frontend WebSockets (JavaScript) – Vue.js WebSocket client for live updates.

#### Deployment
Docker (optional) – Containerized backend/frontend.
Vercel (frontend auto-deploy) – Free and simple hosting for Vue.js.