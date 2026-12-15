SMART COLLEGE MANAGEMENT SYSTEM — UPDATED STARTER
==================================================

WHAT IS INCLUDED
----------------
- Existing Flask + MySQL modules: dashboard, students, teachers, courses,
  attendance, exams, results, fees, and admin-managed notices.
- Public, read-only notice board at /public/notices.
- Public visitors can open the home page and read notices.
- Admin-only management pages remain protected by login.
- Environment-based Flask secret, admin credentials, and DB settings.
- Gunicorn Procfile and corrected Python dependency file.

IMPORTANT LIMITATION
--------------------
This is an improved educational starter, not a fully production-ready
student information system. It still has one admin account, not separate
student/teacher accounts. Before handling real student data, add CSRF
protection, role-based access, stronger account management, audit logs,
backups, privacy controls, and security testing.

RUN LOCALLY ON WINDOWS / VS CODE
--------------------------------
1. Install Python 3.10+ and MySQL Server / MySQL Workbench.
2. Open this folder in VS Code.
3. In MySQL Workbench, open schema.sql and execute it.
4. In VS Code Terminal, run:

   python -m venv venv
   venv\Scripts\activate
   python -m pip install -r requirements.txt

5. Set database credentials in PowerShell for this terminal session:

   $env:DB_HOST="localhost"
   $env:DB_PORT="3306"
   $env:DB_USER="root"
   $env:DB_PASSWORD="YOUR_MYSQL_PASSWORD"
   $env:DB_NAME="college_management"

6. Set a local secret and admin credentials:

   $env:SECRET_KEY="replace-with-a-long-random-secret"
   $env:ADMIN_USERNAME="admin"
   $env:ADMIN_PASSWORD="choose-a-strong-password"

7. Start the app:

   python app.py

8. Open http://127.0.0.1:5000

PUBLIC PAGES
------------
Home:           http://127.0.0.1:5000/
Admin login:    http://127.0.0.1:5000/login
Public notices: http://127.0.0.1:5000/public/notices

If ADMIN_USERNAME and ADMIN_PASSWORD are not set, the local demo login is
admin / admin123. Change it before any public deployment.

PUBLISH ONLINE
--------------
A ZIP file does not publish the website by itself.
1. Push this project to GitHub.
2. Provision a hosted MySQL database and execute schema.sql against it.
3. Create a Flask Web Service on a host such as Render.
4. Build command: pip install -r requirements.txt
5. Start command: gunicorn app:app
6. Configure SECRET_KEY, ADMIN_USERNAME, ADMIN_PASSWORD, DB_HOST, DB_PORT,
   DB_USER, DB_PASSWORD, and DB_NAME as hosting environment variables.
   Do not commit secrets to GitHub.
7. Deploy and use the public URL supplied by your host.

Check current hosting prices, database availability, network access rules,
and free-tier limits. A local MySQL server on your PC is not automatically
available to an online deployment.

Official Render Flask guide:
https://render.com/docs/deploy-flask

