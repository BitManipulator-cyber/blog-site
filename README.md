# Blog Site – Django Web Application

## Overview
This repository contains a Django-based web application for a blog platform.  
The project follows standard Django and Git best practices and is structured to support scalability, maintainability, and clean development workflows.

The application is intended as a learning and demonstration project, focusing on Django fundamentals such as project structure, app separation, templating, routing, and database integration.

---

## Technology Stack

- **Backend Framework:** Django
- **Programming Language:** Python
- **Database:** SQLite (default, configurable)
- **Version Control:** Git
- **Environment Management:** Python virtual environment

---

## Project Structure

```bash
    Django/
    ├── my_project/
    │ ├── manage.py
    │ ├── my_project/
    │ │ ├── init.py
    │ │ ├── asgi.py
    │ │ ├── settings.py
    │ │ ├── urls.py
    │ │ └── wsgi.py
    │ └── blog/
    │ ├── migrations/
    │ ├── init.py
    │ ├── admin.py
    │ ├── apps.py
    │ ├── models.py
    │ ├── tests.py
    │ └── views.py
    ├── .gitignore
    └── README.md
```

**Note:** The virtual environment (`venv/`) is intentionally excluded from version control.

---

## Setup Instructions

### Prerequisites
- Python 3.10 or higher
- Git
- Virtual environment support (`venv` module)

---

### Local Development Setup

1. **Clone the repository**
   ```bash
   git clone git@github.com:BitManipulator-cyber/blog-site.git
   cd blog-site
   ```

2. **Create and activate a virtual environment**
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```

3. **Install dependencies**
    ```bash
    pip install -r requirements.txt
    ```

4. **Apply database migrations**
    ```bash
    python manage.py migrate
    ```

5. **Run the development server**
    ```bash
    python manage.py runserver
    ```

6. **Access the application**
    ```bash
    http://127.0.0.1:8000/ or http://localhost:8000/
    ```
