# 🎓 UNIBOOK – University Examination & Learning Management Platform

**A Smart University Learning, Examination, and Performance Management System**

![Project](https://img.shields.io/badge/Project-UNIBOOK-purple)
![Frontend](https://img.shields.io/badge/Frontend-HTML%20%7C%20CSS%20%7C%20JavaScript-orange)
![Backend](https://img.shields.io/badge/Backend-Python%20Flask-blue)
![Database](https://img.shields.io/badge/Database-PostgreSQL-blue)
![Status](https://img.shields.io/badge/Status-Development-yellow)

---

# 1. Project Overview

UNIBOOK is a university-focused online learning and examination management platform inspired by modern educational platforms such as Testbook.

The platform provides a centralized environment where students can access university subjects, study materials, previous-year question papers, practice questions, online examinations, test series, and performance reports.

Faculty members can create and manage examinations, maintain question banks, schedule tests, evaluate student submissions, and analyze student performance.

Administrators can manage students, faculty, departments, subjects, courses, examinations, and the overall university platform.

## Main Objective

To develop a complete digital university ecosystem that simplifies academic learning, online examinations, assessment management, and student performance tracking.

## Project Scope

- University-specific learning platform.
- Online examination management.
- Student and faculty portals.
- Admin management dashboard.
- Competitive examination preparation.
- Automated evaluation and result generation.
- Academic performance analytics.

---

# 2. Main Features

## A. Student Portal

Students can:

1. Register and log in securely.
2. Access their personalized dashboard.
3. View and update their profiles.
4. Explore university departments.
5. View academic years and semesters.
6. Access subjects and syllabus.
7. Download study materials.
8. Access previous-year question papers.
9. Practice questions topic-wise.
10. Attempt online examinations.
11. Participate in free and paid test series.
12. Bookmark important questions.
13. Create personal study plans.
14. Receive notifications.
15. View examination results.
16. Analyze subject-wise performance.
17. View leaderboards and achievements.

## B. University Module

Features:

- University dashboard.
- Department listing.
- Academic year management.
- Semester management.
- Subject listing.
- Subject details.
- Syllabus management.
- Study material access.
- Previous-year question papers.
- Question bank.

## C. Competitive Examination Module

Supported categories:

- GATE
- UPSC
- SSC
- Banking
- TNPSC
- Railway
- Placement Preparation
- Aptitude

Features:

- Competitive examination categories.
- Topic-wise practice.
- Mock tests.
- Previous-year questions.
- Test series.
- Performance analysis.

## D. Test Series Module

Features:

- Free test series.
- Paid test series.
- Subject-wise tests.
- Chapter-wise tests.
- Test instructions.
- Online test interface.
- Automatic evaluation.
- Result analysis.

## E. Online Examination System

Features:

- Examination creation.
- Examination scheduling.
- Start and end time management.
- Examination instructions.
- Countdown timer.
- Question navigation.
- Multiple-choice questions.
- Answer selection.
- Mark for review.
- Automatic answer saving.
- Automatic submission.
- Examination evaluation.
- Result generation.
- Detailed answer review.

## F. Faculty Portal

Faculty members can:

1. Log in securely.
2. Access faculty dashboard.
3. Create examinations.
4. Edit examinations.
5. Schedule examinations.
6. Manage examinations.
7. Create question banks.
8. Add questions.
9. Upload questions in bulk.
10. Edit and delete questions.
11. View student attempts.
12. Evaluate descriptive answers.
13. Generate student reports.
14. View examination results.
15. Analyze examination performance.

## G. Admin Portal

Administrators can:

1. Access the admin dashboard.
2. Manage student accounts.
3. Manage faculty accounts.
4. Create departments.
5. Manage academic years.
6. Manage semesters.
7. Create and manage subjects.
8. Manage courses.
9. Create and manage examinations.
10. Manage questions.
11. Manage study materials.
12. Generate reports.
13. View analytics.
14. Configure platform settings.

---

# 3. Technologies Used

## Frontend

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Website styling |
| JavaScript ES6+ | Interactive functionality |
| LocalStorage | Temporary client-side storage |
| JSON | Demo data and API communication |

## Backend

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | REST API development |
| Flask-SQLAlchemy | Database ORM |
| Flask-Migrate | Database migrations |
| Flask-CORS | Cross-origin requests |
| Flask-JWT-Extended | Authentication |
| Bcrypt | Password hashing |
| psycopg | PostgreSQL connectivity |
| python-dotenv | Environment configuration |
| Email-validator | Email validation |
| Pytest | Backend testing |

## Database

**PostgreSQL**

Database name:

```sql
unibook_db
```

PostgreSQL stores:

- User information.
- Student information.
- Faculty information.
- Departments.
- Academic years and semesters.
- Subjects and courses.
- Questions and answers.
- Examinations.
- Examination attempts.
- Student submissions.
- Results.
- Study materials.
- Notifications.

---

# 4. Software Requirements – What to Install

Install the following software before starting development.

| Software | Purpose | Download |
|---|---|---|
| Visual Studio Code | Code editor | https://code.visualstudio.com/ |
| Python 3.11+ | Backend development | https://www.python.org/downloads/ |
| PostgreSQL | Database server | https://www.postgresql.org/download/ |
| pgAdmin 4 | Database management | https://www.pgadmin.org/download/ |
| Git | Version control | https://git-scm.com/downloads |
| Postman | API testing | https://www.postman.com/downloads/ |
| Google Chrome | Frontend testing | https://www.google.com/chrome/ |

## Optional Software

| Software | Purpose |
|---|---|
| Docker Desktop | Containerization |
| Node.js | Optional frontend tooling |
| GitHub Desktop | Visual Git management |

**Important:** Node.js is not mandatory for the current HTML, CSS, JavaScript and Flask architecture.

---

# 5. Complete Project Folder Structure

```text
UNIBOOK/
│
├── README.md
├── .gitignore
├── .env.example
│
├── frontend/
│   │
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── forgot-password.html
│   ├── about.html
│   ├── contact.html
│   ├── privacy-policy.html
│   ├── terms-and-conditions.html
│   │
│   ├── student/
│   │   │
│   │   ├── dashboard.html
│   │   ├── profile.html
│   │   ├── notifications.html
│   │   ├── my-courses.html
│   │   ├── my-tests.html
│   │   ├── bookmarks.html
│   │   ├── study-plan.html
│   │   │
│   │   ├── university/
│   │   │   ├── university.html
│   │   │   ├── departments.html
│   │   │   ├── academic-years.html
│   │   │   ├── semesters.html
│   │   │   ├── subjects.html
│   │   │   ├── subject-details.html
│   │   │   ├── syllabus.html
│   │   │   ├── study-materials.html
│   │   │   ├── previous-papers.html
│   │   │   └── question-bank.html
│   │   │
│   │   ├── competitive/
│   │   │   ├── competitive.html
│   │   │   ├── gate.html
│   │   │   ├── upsc.html
│   │   │   ├── ssc.html
│   │   │   ├── banking.html
│   │   │   ├── tnpsc.html
│   │   │   ├── railway.html
│   │   │   ├── placement.html
│   │   │   └── aptitude.html
│   │   │
│   │   ├── test-series/
│   │   │   ├── test-series.html
│   │   │   ├── test-details.html
│   │   │   ├── free-tests.html
│   │   │   ├── paid-tests.html
│   │   │   ├── subject-tests.html
│   │   │   └── chapter-tests.html
│   │   │
│   │   ├── exams/
│   │   │   ├── exams.html
│   │   │   ├── upcoming-exams.html
│   │   │   ├── available-exams.html
│   │   │   ├── exam-instructions.html
│   │   │   ├── exam-interface.html
│   │   │   ├── exam-submitted.html
│   │   │   └── exam-review.html
│   │   │
│   │   ├── practice/
│   │   │   ├── practice.html
│   │   │   ├── topic-practice.html
│   │   │   ├── daily-quiz.html
│   │   │   ├── previous-year-questions.html
│   │   │   └── question-solutions.html
│   │   │
│   │   └── results/
│   │       ├── results.html
│   │       ├── result-details.html
│   │       ├── performance.html
│   │       ├── subject-analysis.html
│   │       ├── leaderboard.html
│   │       └── achievements.html
│   │
│   ├── faculty/
│   │   ├── dashboard.html
│   │   ├── profile.html
│   │   ├── create-exam.html
│   │   ├── edit-exam.html
│   │   ├── manage-exams.html
│   │   ├── schedule-exam.html
│   │   ├── question-bank.html
│   │   ├── add-question.html
│   │   ├── bulk-upload.html
│   │   ├── manage-questions.html
│   │   ├── student-attempts.html
│   │   ├── evaluate-answers.html
│   │   ├── student-reports.html
│   │   ├── results.html
│   │   └── analytics.html
│   │
│   ├── admin/
│   │   ├── dashboard.html
│   │   ├── students.html
│   │   ├── faculty.html
│   │   ├── departments.html
│   │   ├── academic-years.html
│   │   ├── semesters.html
│   │   ├── subjects.html
│   │   ├── courses.html
│   │   ├── examinations.html
│   │   ├── question-management.html
│   │   ├── content-management.html
│   │   ├── reports.html
│   │   ├── analytics.html
│   │   └── settings.html
│   │
│   ├── pages/
│   │   ├── search.html
│   │   ├── courses.html
│   │   ├── study-materials.html
│   │   ├── testbook-style-categories.html
│   │   ├── pricing.html
│   │   └── help-center.html
│   │
│   ├── components/
│   │   ├── navbar.html
│   │   ├── footer.html
│   │   ├── sidebar.html
│   │   ├── exam-card.html
│   │   ├── course-card.html
│   │   ├── test-card.html
│   │   ├── question-card.html
│   │   ├── notification.html
│   │   └── modal.html
│   │
│   ├── assets/
│   │   ├── images/
│   │   │   ├── logo/
│   │   │   ├── banners/
│   │   │   ├── courses/
│   │   │   ├── exams/
│   │   │   ├── university/
│   │   │   └── illustrations/
│   │   ├── icons/
│   │   ├── fonts/
│   │   └── videos/
│   │
│   ├── css/
│   │   ├── main.css
│   │   ├── variables.css
│   │   ├── reset.css
│   │   ├── typography.css
│   │   ├── animations.css
│   │   ├── responsive.css
│   │   │
│   │   ├── components/
│   │   │   ├── navbar.css
│   │   │   ├── footer.css
│   │   │   ├── cards.css
│   │   │   ├── buttons.css
│   │   │   ├── forms.css
│   │   │   ├── modals.css
│   │   │   └── sidebar.css
│   │   │
│   │   ├── pages/
│   │   │   ├── home.css
│   │   │   ├── login.css
│   │   │   ├── register.css
│   │   │   ├── dashboard.css
│   │   │   ├── university.css
│   │   │   ├── competitive.css
│   │   │   ├── test-series.css
│   │   │   ├── exam-interface.css
│   │   │   ├── results.css
│   │   │   ├── faculty.css
│   │   │   └── admin.css
│   │   │
│   │   └── themes/
│   │       ├── light.css
│   │       └── dark.css
│   │
│   └── js/
│       ├── app.js
│       ├── config.js
│       ├── router.js
│       ├── api.js
│       ├── auth.js
│       ├── storage.js
│       ├── validation.js
│       ├── search.js
│       ├── notifications.js
│       ├── theme.js
│       │
│       ├── components/
│       │   ├── navbar.js
│       │   ├── sidebar.js
│       │   ├── modal.js
│       │   ├── dropdown.js
│       │   ├── carousel.js
│       │   ├── cards.js
│       │   └── toast.js
│       │
│       ├── modules/
│       │   ├── university.js
│       │   ├── competitive.js
│       │   ├── courses.js
│       │   ├── subjects.js
│       │   ├── materials.js
│       │   ├── question-bank.js
│       │   ├── test-series.js
│       │   ├── exams.js
│       │   ├── practice.js
│       │   ├── results.js
│       │   ├── analytics.js
│       │   └── leaderboard.js
│       │
│       ├── exam-engine/
│       │   ├── engine.js
│       │   ├── timer.js
│       │   ├── question-navigation.js
│       │   ├── answer-manager.js
│       │   ├── question-renderer.js
│       │   ├── marking.js
│       │   ├── autosave.js
│       │   ├── submission.js
│       │   ├── evaluation.js
│       │   └── exam-report.js
│       │
│       ├── student/
│       │   ├── dashboard.js
│       │   ├── profile.js
│       │   └── performance.js
│       │
│       ├── faculty/
│       │   ├── dashboard.js
│       │   ├── exam-builder.js
│       │   ├── question-manager.js
│       │   └── reports.js
│       │
│       ├── admin/
│       │   ├── dashboard.js
│       │   ├── user-manager.js
│       │   └── content-manager.js
│       │
│       └── data/
│           ├── demo-users.js
│           ├── demo-courses.js
│           ├── demo-exams.js
│           ├── demo-questions.js
│           └── demo-results.js
│
├── backend/
│   ├── app.py
│   ├── run.py
│   ├── config.py
│   ├── extensions.py
│   ├── requirements.txt
│   │
│   ├── app/
│   │   ├── __init__.py
│   │   │
│   │   ├── models/
│   │   │   ├── user.py
│   │   │   ├── student.py
│   │   │   ├── faculty.py
│   │   │   ├── department.py
│   │   │   ├── semester.py
│   │   │   ├── subject.py
│   │   │   ├── course.py
│   │   │   ├── question.py
│   │   │   ├── examination.py
│   │   │   ├── test_series.py
│   │   │   ├── attempt.py
│   │   │   ├── answer.py
│   │   │   ├── result.py
│   │   │   ├── material.py
│   │   │   └── notification.py
│   │   │
│   │   ├── routes/
│   │   │   ├── auth_routes.py
│   │   │   ├── student_routes.py
│   │   │   ├── faculty_routes.py
│   │   │   ├── admin_routes.py
│   │   │   ├── university_routes.py
│   │   │   ├── competitive_routes.py
│   │   │   ├── course_routes.py
│   │   │   ├── subject_routes.py
│   │   │   ├── exam_routes.py
│   │   │   ├── question_routes.py
│   │   │   ├── attempt_routes.py
│   │   │   ├── result_routes.py
│   │   │   ├── analytics_routes.py
│   │   │   └── material_routes.py
│   │   │
│   │   ├── services/
│   │   │   ├── auth_service.py
│   │   │   ├── exam_service.py
│   │   │   ├── evaluation_service.py
│   │   │   ├── result_service.py
│   │   │   ├── analytics_service.py
│   │   │   ├── notification_service.py
│   │   │   └── upload_service.py
│   │   │
│   │   ├── utils/
│   │   │   ├── decorators.py
│   │   │   ├── validators.py
│   │   │   ├── helpers.py
│   │   │   └── permissions.py
│   │   │
│   │   └── schemas/
│   │       ├── user_schema.py
│   │       ├── exam_schema.py
│   │       ├── question_schema.py
│   │       └── result_schema.py
│   │
│   ├── migrations/
│   ├── uploads/
│   │   ├── profiles/
│   │   ├── materials/
│   │   ├── question-images/
│   │   └── submissions/
│   │
│   └── tests/
│       ├── test_auth.py
│       ├── test_students.py
│       ├── test_exams.py
│       ├── test_questions.py
│       └── test_results.py
│
├── database/
│   ├── schema.sql
│   ├── seed.sql
│   ├── indexes.sql
│   ├── views.sql
│   └── stored-procedures.sql
│
├── docs/
│   ├── project-overview.md
│   ├── requirements.md
│   ├── architecture.md
│   ├── database-design.md
│   ├── api-documentation.md
│   ├── frontend-guide.md
│   └── deployment-guide.md
│
└── deployment/
    ├── Dockerfile
    ├── docker-compose.yml
    ├── nginx.conf
    └── deployment-notes.md
```

---

# 6. Database Architecture

UNIBOOK uses PostgreSQL as its primary relational database.

## Database Configuration

Database name:

```text
unibook_db
```

Create the database using pgAdmin 4 or PostgreSQL Query Tool.

```sql
CREATE DATABASE unibook_db;
```

## Main Database Tables

| Table | Description |
|---|---|
| users | Login and authentication information |
| students | Student-specific information |
| faculty | Faculty-specific information |
| departments | University departments |
| academic_years | Academic year records |
| semesters | Semester records |
| subjects | Subject information |
| courses | Course information |
| examinations | Examination details |
| questions | Examination questions |
| attempts | Student examination attempts |
| answers | Student submitted answers |
| results | Examination results |
| test_series | Test series information |
| materials | Study materials |
| notifications | User notifications |

## Database Relationship Overview

```text
USERS
  |
  ├── STUDENTS
  |
  └── FACULTY

DEPARTMENTS
  |
  └── SUBJECTS
        |
        └── COURSES

EXAMINATIONS
  |
  └── QUESTIONS
        |
        └── ANSWERS

STUDENTS
  |
  └── ATTEMPTS
        |
        └── RESULTS
```

The actual relationships, foreign keys and constraints are defined in the backend SQLAlchemy models and database schema.

---

# 7. Backend Installation and Setup

## Step 1: Open the Project

Open Visual Studio Code.

Select:

```text
File → Open Folder → UNIBOOK
```

Open the VS Code terminal.

## Step 2: Navigate to Backend

```bash
cd backend
```

## Step 3: Create Python Virtual Environment

Windows:

```bash
python -m venv venv
```

Activate the virtual environment.

PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

Command Prompt:

```cmd
venv\Scripts\activate
```

## Step 4: Upgrade pip

```bash
python -m pip install --upgrade pip
```

## Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

## Step 6: Configure Environment Variables

Create a `.env` file inside the backend directory.

Example:

```env
FLASK_APP=run.py
FLASK_DEBUG=1

SECRET_KEY=replace_with_a_secure_secret
JWT_SECRET_KEY=replace_with_a_secure_jwt_secret

DATABASE_URL=postgresql+psycopg://postgres:YOUR_PASSWORD@localhost:5432/unibook_db
```

Replace `YOUR_PASSWORD` with your actual PostgreSQL password.

**Security:** Never upload `.env` or real passwords to GitHub.

## Step 7: Initialize Database Migrations

If Flask-Migrate is configured:

```bash
flask db init
```

For an existing migrations directory, do not run this command again.

Generate migration:

```bash
flask db migrate -m "Initial database migration"
```

Apply migration:

```bash
flask db upgrade
```

## Step 8: Start Backend Server

Depending on your configured entry point, run:

```bash
python run.py
```

Expected server address:

```text
http://127.0.0.1:5000/
```

Test the health endpoint:

```text
http://127.0.0.1:5000/api/health
```

A successful response should indicate that the backend is running and the database connection is healthy.

---

# 8. Frontend Installation and Setup

The frontend uses HTML, CSS and JavaScript.

No frontend package installation is required for the current architecture.

## Step 1: Open a New VS Code Terminal

Keep the backend terminal running.

## Step 2: Navigate to Frontend

From the project root:

```bash
cd frontend
```

## Step 3: Start Frontend Server

Run:

```bash
python -m http.server 5500
```

## Step 4: Open the Website

Visit:

```text
http://127.0.0.1:5500/
```

The frontend will be served locally.

**Important:** Do not open HTML files directly using `file://` when the application needs API requests. Use the local HTTP server.

---

# 9. How to Connect Frontend with Backend

The frontend communicates with the Flask backend through REST APIs.

Backend API base URL:

```text
http://127.0.0.1:5000/api
```

Configure the API URL in:

```text
frontend/js/config.js
```

Example:

```javascript
const API_BASE_URL = "http://127.0.0.1:5000/api";

export default API_BASE_URL;
```

The exact export format should match the application's JavaScript module structure.

## Example API Request

```javascript
fetch(`${API_BASE_URL}/health`)
    .then(response => response.json())
    .then(data => {
        console.log(data);
    })
    .catch(error => {
        console.error("API Error:", error);
    });
```

The frontend should use backend APIs for authentication, student information, examinations, questions, and results.

---

# 10. API Testing Using Postman

Postman is used to test the backend REST APIs.

## Step 1

Open Postman.

## Step 2

Create a new HTTP request.

## Step 3

Enter the backend endpoint.

Example:

```text
GET http://127.0.0.1:5000/api/health
```

## Step 4

For POST requests:

Select:

```text
Body → raw → JSON
```

Example JSON:

```json
{
    "email": "student@example.com",
    "password": "YourPassword"
}
```

## Step 5

Click Send.

Check the response status and JSON data.

For protected APIs, include the JWT access token in:

```text
Authorization → Bearer Token
```

---

# 11. Authentication and Security

UNIBOOK supports role-based authentication.

## User Roles

- Student
- Faculty
- Admin

## Security Features

- Secure password hashing.
- JWT-based authentication.
- Role-based access control.
- Protected API endpoints.
- Input validation.
- Database constraints.
- CORS configuration.
- Environment-based configuration.

Passwords must never be stored as plain text.

---

# 12. Examination Engine

The examination engine manages the complete online test process.

## Examination Workflow

```text
Faculty Creates Examination
          |
          v
Faculty Adds Questions
          |
          v
Faculty Schedules Examination
          |
          v
Admin/Faculty Publishes Examination
          |
          v
Student Views Available Exams
          |
          v
Student Reads Instructions
          |
          v
Student Starts Examination
          |
          v
Questions Are Displayed
          |
          v
Student Submits Answers
          |
          v
Automatic/Manual Evaluation
          |
          v
Result Generation
          |
          v
Student Views Performance
```

## Examination Engine Components

| File | Responsibility |
|---|---|
| engine.js | Main examination engine |
| timer.js | Countdown timer |
| question-navigation.js | Question navigation |
| answer-manager.js | Answer management |
| question-renderer.js | Question display |
| marking.js | Marking and scoring |
| autosave.js | Automatic answer saving |
| submission.js | Examination submission |
| evaluation.js | Evaluation |
| exam-report.js | Examination report |

---

# 13. How to Run the Complete Project

Follow these steps whenever you want to start UNIBOOK.

## Terminal 1 – Start PostgreSQL

Ensure the PostgreSQL database service is running.

Check that `unibook_db` exists.

## Terminal 2 – Start Backend

Open a new VS Code terminal:

```powershell
cd backend

.\venv\Scripts\Activate.ps1

python run.py
```

Backend:

```text
http://127.0.0.1:5000/
```

## Terminal 3 – Start Frontend

Open another VS Code terminal from the project root:

```bash
cd frontend

python -m http.server 5500
```

Frontend:

```text
http://127.0.0.1:5500/
```

## Terminal 4 – API Testing

Open Postman and test the available backend endpoints.

## Final Running Architecture

```text
                 STUDENT / FACULTY / ADMIN
                            |
                            v
                     FRONTEND WEBSITE
                    HTML + CSS + JS
                            |
                            v
                        REST APIs
                            |
                            v
                     FLASK BACKEND
                            |
                            v
                    SQLALCHEMY ORM
                            |
                            v
                     POSTGRESQL DB
                            |
                            v
                      DATA STORAGE
```

---

# 14. GitHub Setup

Initialize Git from the project root:

```bash
git init
```

Add project files:

```bash
git add .
```

Commit changes:

```bash
git commit -m "Initial UNIBOOK project setup"
```

Connect GitHub repository:

```bash
git remote add origin YOUR_GITHUB_REPOSITORY_URL
```

Push project:

```bash
git branch -M main
git push -u origin main
```

## Recommended .gitignore

```gitignore
# Python
__pycache__/
*.py[cod]
venv/
.env

# Flask
instance/

# Uploads
backend/uploads/*

# IDE
.vscode/
.idea/

# Operating System
.DS_Store
Thumbs.db

# Logs
*.log

# Testing
.pytest_cache/
.coverage
htmlcov/
```

Do not commit private credentials, database passwords, virtual environments or real user data.

---

# 15. Deployment

UNIBOOK can be deployed using:

## Frontend

- Vercel
- Netlify
- Nginx

## Backend

- Render
- Railway
- VPS
- Docker

## Database

- Hosted PostgreSQL
- Supabase PostgreSQL
- Managed PostgreSQL services

For production, configure environment variables, HTTPS, secure JWT secrets, database backups, and appropriate CORS settings.

---

# 16. Future Enhancements

Planned improvements include:

1. AI-powered personalized study recommendations.
2. AI-based question generation.
3. Advanced performance prediction.
4. Automatic descriptive answer evaluation.
5. Live examination monitoring.
6. Advanced student analytics.
7. Mobile-responsive PWA.
8. Email and notification integration.
9. Payment gateway for paid test series.
10. Advanced leaderboard system.
11. File and document management.
12. AI-powered doubt-solving assistant.

---

# 17. Project Development Phases

| Phase | Development |
|---|---|
| Phase 1 | Project foundation and frontend |
| Phase 2 | Backend architecture |
| Phase 3 | PostgreSQL database integration |
| Phase 4 | Authentication and authorization |
| Phase 5 | Student portal |
| Phase 6 | Faculty portal |
| Phase 7 | Admin portal |
| Phase 8 | Examination engine |
| Phase 9 | Results and analytics |
| Phase 10 | Testing and deployment |

---

# 18. Troubleshooting

## Problem 1: PostgreSQL Connection Error

Check:

- PostgreSQL service is running.
- Database name is correct.
- Username and password are correct.
- Port is correct (default: 5432).
- Database URL is configured correctly.

## Problem 2: Module Not Found

Activate your virtual environment and run:

```bash
pip install -r requirements.txt
```

## Problem 3: Frontend API Error

Check:

- Flask server is running.
- API URL is correct.
- CORS is configured.
- API endpoint exists.
- Request body contains valid JSON.

## Problem 4: Database Table Does Not Exist

Run:

```bash
flask db upgrade
```

Make sure migrations have been created and are configured correctly.

## Problem 5: Port Already in Use

Run the application using another available port.

For Flask:

```bash
python run.py
```

Configure the port in your Flask application if necessary.

---

# 19. Project Information

**Project Name:** UNIBOOK

**Project Type:** University Learning and Examination Management System

**Frontend:** HTML, CSS, JavaScript

**Backend:** Python Flask

**Database:** PostgreSQL

**ORM:** Flask-SQLAlchemy

**Authentication:** JWT

**API Testing:** Postman

**Development Environment:** Visual Studio Code

**Version Control:** Git and GitHub

---

# 20. Conclusion

UNIBOOK aims to bring university learning, examination management, and academic performance tracking into a single digital platform.

It provides separate environments for students, faculty members, and administrators while maintaining centralized academic data management.

The platform is designed to be scalable, modular, responsive, and suitable for future integration with artificial intelligence and advanced educational technologies.

**UNIBOOK – Learn Smarter. Practice Better. Perform Higher.**

---

**Developed as a University Academic Technology Project.**
