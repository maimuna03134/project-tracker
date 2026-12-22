# ProjectTrack: Student Project Collaboration and Progress Tracking System

A web application where **students** create projects, add team members, divide the work into tasks, discuss in comments and share files, and **teachers** see all projects, check the progress and give feedback and marks.

The project is built with **HTML, CSS, Python (Flask) and MySQL only**. No JavaScript is used.

<h1 align="center">ProjectTrack</h1>

<p align="center">
  <img src="screenshots/dashboard.png" alt="ProjectTrack Dashboard" width="900">
</p>

---

## 1. Overview

- Two types of users: **Student** and **Teacher**.
- A student can create projects, invite team members, add tasks, update task status, comment and upload files.
- A teacher can see all student projects, check the progress and deadlines, comment, and give feedback and marks.
- Every project shows a progress bar, a deadline status and its team members.
- All data is stored in a MySQL database with 8 tables (third normal form).

### Features

| Page | What it does |
|---|---|
| Login / Register | Create an account as Student or Teacher and log in |
| Dashboard | Total projects, pending tasks, completed tasks, my projects and my tasks |
| Projects | List of the projects of the logged-in student |
| My Tasks | Tasks assigned to me, with a filter (To Do, In Progress, Done) |
| Create / Edit Project | Title, description, deadline and team members |
| Add / Edit Task | Title, description, priority, status, due date and assigned member |
| Project Details | Task board, team, comments, files and teacher feedback |
| Teacher Dashboard | All projects of all students, with search and filter |

### Who can do what

| Action | Student | Teacher |
|---|---|---|
| Create a project | Yes | No |
| Edit / delete a project, remove a member | Project lead only | No |
| Add members, tasks and comments | Project members | Comment only |
| Upload files | Project members | No (can download) |
| Give feedback and marks | No | Yes |
| See projects | Own projects | All projects |

---

## 2. Tools Used

| Tool | Use in the project |
|---|---|
| HTML | Structure of all pages (Jinja2 templates) |
| CSS (Tailwind CSS) | Design of the pages. It is built once into one file: `static/css/style.css` |
| Python | Main programming language |
| Flask | Web framework: routes, sessions, page rendering |
| PyMySQL | Connects Python with MySQL |
| MySQL | Database |
| XAMPP and phpMyAdmin | Local MySQL server and a tool to manage the database |
| Visual Studio Code | Code editor |
| Git and GitHub | Version control and code sharing |
| Google Stitch | UI design of the pages |

---

## 3. Project Structure

```
project-tracker/
├── app.py               all routes (pages) of the project
├── db.py                MySQL connection settings and 3 helper functions
├── helpers.py           small helper functions (names, dates, colors)
├── database.sql         creates the database, 8 tables and sample data
├── requirements.txt     Python packages (flask, pymysql)
├── static/
│   ├── css/style.css    compiled Tailwind CSS
│   └── uploads/         uploaded project files are saved here
└── templates/
    ├── base.html, auth_base.html
    ├── login.html, register.html
    ├── dashboard.html, projects.html, my_tasks.html
    ├── project_form.html, task_form.html, project_detail.html
    ├── teacher_dashboard.html, confirm_delete.html, error.html
    └── components/      navbar, footer, messages, project_card, task_item
```

---

## 4. How to Clone and Run the Project

### Step 1: Install these first

| Software | Note |
|---|---|
| Python 3.10 or newer | Tick **"Add Python to PATH"** while installing |
| Git | To clone the project |
| XAMPP | For MySQL and phpMyAdmin |

### Step 2: Clone the project

Open a terminal (or VS Code terminal) in the folder where you want the project:

```bash
git clone https://github.com/maimuna03134/project-tracker.git
cd project-tracker
```

### Step 3: Create a virtual environment and install packages

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

**Mac / Linux**

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

You will see `(venv)` at the start of the terminal line when it is active.

### Step 4: Create the database

1. Open **XAMPP Control Panel** and click **Start** for **Apache** and **MySQL**.
2. Open `http://localhost/phpmyadmin` in the browser.
3. Click the **Import** tab at the top.
4. Click **Choose File** and select `database.sql` from the project folder.
5. Click **Go** at the bottom of the page.

This creates the database `project_tracker`, all 8 tables and some sample data. After importing, the left side of phpMyAdmin shows `project_tracker` with 8 tables:
`users`, `profiles`, `projects`, `project_members`, `tasks`, `comments`, `attachments`, `feedbacks`.

> Importing again will delete the old data and create everything fresh.

### Step 5: Connect the backend (Python and MySQL)

The connection settings are at the top of **`db.py`**:

```python
DB_HOST = 'localhost'
DB_USER = 'root'
DB_PASSWORD = ''              # XAMPP default is an empty password
DB_NAME = 'project_tracker'
```

- With default XAMPP these values already work. Nothing needs to change.
- If your MySQL has a password, write it in `DB_PASSWORD`.
- If your MySQL runs on another port (for example 3307), add `port=3307,` inside `pymysql.connect(...)` in `db.py`.

How the connection works:

1. `db.py` has three helper functions: `fetch_all()` (many rows), `fetch_one()` (one row) and `execute()` (INSERT, UPDATE, DELETE).
2. `app.py` imports them with `from db import fetch_all, fetch_one, execute`.
3. Every page (route) in `app.py` runs its SQL query with these functions and sends the result to a template in the `templates/` folder.

### Step 6: Run the project

Keep MySQL running in XAMPP, then:

```bash
python app.py
```

Open **http://127.0.0.1:5000** in the browser. To stop the server press `Ctrl + C`.

### Test accounts

The password of all sample accounts is **123456**.

| Role | Email |
|---|---|
| Student | student@test.com |
| Student | jahid@test.com, tanvir@test.com, sadia@test.com, rafi@test.com |
| Teacher | teacher@test.com |

You can also create a new Student or Teacher account from the **Register** page.

 <h2>Login Page</h2>
<p align="center">
  <img src="../../screenshorts/login.png" width="100%" alt="Banner" />
</p>

---

## 5. Common Problems

| Problem | Solution |
|---|---|
| `Can't connect to MySQL server` | MySQL is not running. Start it in the XAMPP Control Panel |
| `Unknown database 'project_tracker'` | `database.sql` is not imported yet. Do Step 4 |
| `Access denied for user 'root'` | Put your MySQL password in `DB_PASSWORD` in `db.py` |
| `ModuleNotFoundError: No module named 'flask'` | The virtual environment is not active. Activate it and run `pip install -r requirements.txt` |
| `Address already in use` (port 5000) | Close the other program that uses port 5000, or run `flask --app app run --port 5001` |
| Page looks without design | Check that `static/css/style.css` exists |

---

## 6. Database (8 tables, 3NF)

| Table | Stores |
|---|---|
| `users` | name, email, hashed password |
| `profiles` | role of each user (student or teacher) |
| `projects` | title, description, deadline, project lead (`created_by`) |
| `project_members` | which user is a member of which project |
| `tasks` | task details, priority, status, due date, assigned user |
| `comments` | discussion messages of a project |
| `attachments` | names of uploaded files (the real file is in `static/uploads/`) |
| `feedbacks` | teacher feedback text and marks |

---

## 7. Team

- Raikatun Naim Maimuna
- Sobat Binte Mannan
- Farjana Akter
