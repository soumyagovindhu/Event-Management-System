# Event Management Major Project

A full-stack Event Management and Booking platform built with React, Vite, Django, and Django REST Framework.

## Structure

- `frontend/` - React + Vite frontend
- `backend/` - Django backend API

## Setup

### Prerequisites

- **MySQL Server** - Must be running on `localhost:3306`
- **Python 3.8+**
- **Node.js 16+**

### Backend Setup

1. Open a terminal in the `backend` directory
2. Create and activate a Python virtual environment
3. Run `pip install -r requirements.txt`
4. Update `core/settings.py` database configuration if needed (default is `localhost:3306` with user `root` and password `root`)
5. Run `python manage.py migrate` - Apply database migrations
6. Run `python manage.py seed_events` - **Important**: Populate the database with sample events
7. Run `python manage.py createsuperuser` - Create an admin account (optional)
8. Run `python manage.py runserver` - Start the backend server on `http://localhost:8000`

### Frontend Setup

1. Open a terminal in the `frontend` directory
2. Run `npm install`
3. Run `npm run dev` - Start development server on `http://localhost:5173`

## Important Notes

- **Database Seeding**: The `seed_events` command is essential for the application to work. It populates the database with sample event data from `backend/events/fixtures/sample_events.json`.
- The frontend uses Tailwind CSS for styling.
- The backend uses Django REST Framework and JWT authentication.
- If you encounter an "Event not found" error when booking, ensure:
  1. MySQL is running
  2. Migrations have been applied (`python manage.py migrate`)
  3. Sample events have been seeded (`python manage.py seed_events`)
  4. The backend server is running on port 8000

## Database Configuration

Default MySQL configuration in `backend/core/settings.py`:
- **HOST**: localhost
- **PORT**: 3306
- **USER**: root
- **PASSWORD**: root
- **DATABASE**: event_db

To use different credentials, update the `DATABASES` configuration in `backend/core/settings.py`.
# Event-Management
# Event-Booking-Management
