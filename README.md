# Library Management System

A Django 5.x web application for managing library books, students, and book issuance.

## Tech Stack
- Python 3.10+
- Django 5.0.6
- SQLite (default, swap to PostgreSQL for production)
- django-widget-tweaks

## Features
- Admin: add books, issue books, view students, view issued books, calculate fines
- Student: sign up, log in, view issued books, return books
- Contact form (email via Gmail SMTP)

## Quick Start

### 1. Clone / unzip the project
```bash
cd librarymanagement-master
```

### 2. Create a virtual environment
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Mac/Linux
source venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Run migrations
```bash
python manage.py migrate
```

### 5. Create a superuser (admin)
```bash
python manage.py createsuperuser
```

### 6. Run the server
```bash
python manage.py runserver
```

Open: http://127.0.0.1:8000

## URL Routes
| URL | Description |
|---|---|
| / | Home page |
| /adminlogin | Admin login |
| /studentlogin | Student login |
| /studentsignup | Student registration |
| /addbook | Add a book (admin) |
| /viewbook | View all books (admin) |
| /issuebook | Issue a book to student (admin) |
| /viewissuedbook | View all issued books + fines (admin) |
| /viewstudent | View all students (admin) |
| /viewissuedbookbystudent | Student's issued books |
| /aboutus | About page |
| /contactus | Contact form |
| /admin/ | Django admin panel |

## Environment Variables (for production)
```bash
export EMAIL_HOST_USER=youremail@gmail.com
export EMAIL_HOST_PASSWORD=your_app_password
```

## Upgrading from old version
Changes made from Django 3.0 → Django 5.x:
- `from django.conf.urls import url` → `from django.urls import path`
- `os.path` → `pathlib.Path` in settings
- `LogoutView` now uses `next_page` instead of `template_name`
- Added `DEFAULT_AUTO_FIELD` to suppress warnings
- Credentials moved to environment variables
- Fine calculation cleaned up with `strftime` and `max()`
