https://github.com/user-attachments/assets/e93da988-f109-4d96-abdf-d881bf2420e9
# QR Code Student Attendance & Management System

A web-based system for managing students and tracking attendance, built with Python (Flask) and SQLite. Administrators can manage student profiles, capture or upload photos, and record daily attendance by scanning QR codes.

## Features

### QR Code Attendance Tracking
- Scan a student's QR code (`/scan_qr/<idno>` or `/check?idno=<idno>`) to log their ID, name, course, year level and timestamp.
- View attendance logs with date filtering and 12-hour (AM/PM) timestamps.
- Legacy timestamps are automatically migrated to 24-hour ISO format on startup.

### Student Management
- Add, view, edit and delete student records (ID number, last name, first name, course, year level).
- Upload a photo (PNG, JPG, JPEG, GIF) or take a webcam snapshot, saved to `static/uploads/`.
- Validation for required fields, numeric IDs and duplicate IDs.

### Authentication & Admin Panel
- Session-based login, registration and logout, with role-based redirection (admin or standard user).
- Admin dashboard to add, update and delete user accounts.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Python, Flask, Werkzeug |
| Database | SQLite |
| Frontend | HTML, Jinja2 templates |

## Project Structure

```
├── app.py                      # Main Flask application and routes
├── db/
│   ├── dbhelper.py             # Database helper functions
│   ├── users.db                # User accounts
│   └── school.db               # Students and attendance
├── static/
│   └── uploads/                # Student profile photos
└── templates/
    ├── base.html               # Base layout
    ├── index.html              # Landing page
    ├── login.html              # Login and registration modal
    ├── admin.html              # User management dashboard
    ├── studentmanagement.html  # Student list and quick edit
    ├── student.html            # Add/edit form with camera capture
    ├── attendance.html         # Attendance logs
    └── scan_result.html        # Scan confirmation page
```

## Setup & Installation

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd <your-project-folder>
   ```
2. Install the dependencies:
   ```bash
   pip install flask werkzeug
   ```
3. Run the application:
   ```bash
   python app.py
   ```
4. Open http://127.0.0.1:5000/ (runs in debug mode).

## Default Admin Account

Created automatically on first run. For local testing only; change the password before real use.

- **Email:** `admin@school.com`
- **Password:** `admin123`

## Main Routes

| Route | Method | Description |
|-------|--------|-------------|
| `/` | GET | Landing page (clears the session) |
| `/login` | GET, POST | User login |
| `/register` | POST | Register a new admin account |
| `/logout` | GET | Log out |
| `/admin` | GET | User management dashboard |
| `/studentmanagement` | GET | Student management dashboard |
| `/student/add` | GET | Add student page |
| `/student/edit/<idno>` | GET | Edit student page |
| `/attendance` | GET | Attendance records (supports `?date=YYYY-MM-DD`) |
| `/scan_qr/<idno>` | GET | Record attendance and go to logs |
| `/check?idno=<idno>` | GET | Record attendance and show confirmation |

https://github.com/user-attachments/assets/e93da988-f109-4d96-abdf-d881bf2420e9

