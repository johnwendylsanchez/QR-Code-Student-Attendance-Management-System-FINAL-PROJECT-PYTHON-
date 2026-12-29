QR Code Student Attendance & Management SystemA web-based student management and attendance tracking system built with Python (Flask) and SQLite. It allows administrators to manage student profiles, capture or upload student photos, and record daily attendance via QR code scanning.FeaturesQR Code Attendance TrackingScan a student's QR code (/scan_qr/<idno> or /check?idno=<idno>) to automatically log their ID, name, course, year level, and timestamp.View attendance logs with date filtering and 12-hour (AM/PM) formatted timestamps.Automatic database migration on startup to standardize legacy timestamps into 24-hour ISO format.Student Management (CRUD)Add, view, edit, and delete student records (ID Number, Last Name, First Name, Course, Year Level).Supports both standard image file uploads (PNG, JPG, JPEG, GIF) and live camera/webcam snapshots (Base64) saved to static/uploads/.Built-in validation for required fields, numeric IDs, and duplicate ID prevention.User Authentication & Admin PanelSession-based login, registration, and logout with role-based redirection (admin vs. standard user).Admin dashboard to add, update, and delete system user accounts.Tech StackBackend: Python, Flask, WerkzeugDatabase: SQLite (db/users.db for accounts, db/school.db for students and attendance)Frontend: HTML / Jinja2 TemplatesProject Structure├── app.py                     # Main Flask application and routes
├── db/
│   ├── dbhelper.py            # Database helper functions
│   ├── users.db               # SQLite database for user accounts
│   └── school.db              # SQLite database for students & attendance
├── static/
│   └── uploads/               # Stored student profile photos
└── templates/
    ├── base.html              # Base layout template
    ├── index.html             # Home / landing page
    ├── login.html             # User login and registration modal
    ├── admin.html             # Admin user management dashboard
    ├── studentmanagement.html # Student list and quick-edit panel
    ├── student.html           # Add/edit student form with camera capture
    ├── attendance.html        # Attendance logs with date filtering
    └── scan_result.html       # QR code scan confirmation page
Setup & InstallationClone the repositorygit clone <your-repo-url>
cd <your-project-folder>
Install dependenciespip install flask werkzeug
Run the applicationpython app.py
The application will start in debug mode at http://127.0.0.1:5000/.Default Admin CredentialsOn first run, the system automatically initializes db/users.db with a default admin account:Email: admin@school.comPassword: admin123Main RoutesRouteMethodDescription/GETLanding page (clears active session)/loginGET, POSTUser login/registerPOSTRegister a new admin account/logoutGETLog out and clear session/adminGETAdmin user management dashboard/studentmanagementGETMain student management dashboard/student/addGETAdd student page (with camera capture)/student/edit/<idno>GETEdit student page/attendanceGETView attendance records (supports ?date=YYYY-MM-DD)/scan_qr/<idno>GETRecord attendance via QR scan and redirect to logs/checkGETRecord attendance via ?idno=<idno> and show confirmation

https://github.com/user-attachments/assets/e93da988-f109-4d96-abdf-d881bf2420e9

