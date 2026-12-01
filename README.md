# Collaborative Study Material and Quiz Platform

**PES University · UE24CS341A Software Engineering Mini Project · Team 13**

## Overview

The Collaborative Study Material and Quiz Platform is a web application for sharing course resources and conducting quizzes. Instructors can upload materials, manage a question bank, schedule quizzes, and grade submissions. Students can find study resources, take timed quizzes, and view their results.

## Problem Statement

When study materials are scattered across chats and shared drives, students spend time looking for the right resource. Instructors also have to manage questions, quiz schedules, grading, and results across multiple tools. This platform brings those workflows into one application.

## Key Features

| Area | Features |
| --- | --- |
| Study materials | Upload, search, preview, download, bookmark, rate, and comment on resources. Instructors can edit or delete their own uploads. |
| Question bank | Create multiple-choice, true/false, and short-answer questions. Filter by subject, topic, difficulty, type, or tag. Check for duplicates and import questions from CSV or Excel (`.xlsx`). |
| Quizzes | Create and schedule timed quizzes. Students can save answers during an attempt, submit it, and view their results. |
| Grading | Automatically grade multiple-choice and true/false answers. Grade short answers manually and export quiz submissions as CSV. |
| Accounts and notifications | Register as a student or instructor, sign in, reset passwords, and receive in-app notifications. Email delivery is available through SMTP. |
| Performance analytics | View seeded reports with charts, tables, and CSV/PDF export. The standalone Python service calculates individual and class reports. Live quiz data integration is planned. |

## User Roles and Permissions

| Role | Permissions |
| --- | --- |
| Student | Browse, preview, download, bookmark, rate, and comment on materials. Take available quizzes and view personal results. |
| Instructor | Upload and manage own materials, browse and comment on resources, manage questions, schedule quizzes, and grade and export quiz submissions. |
| Admin | Access question-bank, quiz-management, and grading APIs. Admin accounts are provisioned separately through the backend seed command. |

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React, Vite |
| Backend | Node.js, Express |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcrypt, role-based access control |
| File storage | Local filesystem |
| Analytics | Python, Flask |
| Continuous integration | GitHub Actions |

## System Architecture

```mermaid
flowchart TD
    UI["React web client"] -->|REST requests| API["Express API"]
    API --> DB["MongoDB"]
    API --> FILES["Local material files"]
```

The Express API handles authentication and application logic. MongoDB stores application records, and uploaded material files are kept on disk.

The Flask analytics service runs separately and computes reports from attempt data supplied to its endpoints. The React dashboard currently displays seeded reports.

## Project Structure

| Path | Purpose |
| --- | --- |
| [`frontend/`](frontend/) | React application for materials, quizzes, and analytics dashboards |
| [`backend/`](backend/) | Express REST API, Mongoose models, and backend tests |
| [`analytics-service/`](analytics-service/) | Flask report endpoints, calculations, and tests |
| [`docs/`](docs/) | Requirements, architecture and design, test plan, test reports, and feature guides |
| [`.github/workflows/`](.github/workflows/) | Continuous integration workflows |

## Database Design

| Entity | Data stored |
| --- | --- |
| Users | Account details, password hash, and role |
| Materials | Resource metadata, uploader reference, and file location |
| Bookmarks, ratings, and comments | User interactions linked to a material |
| Questions | Question text, type, answers, subject, topic, difficulty, and tags |
| Quizzes | Quiz settings, selected questions, marks, and availability window |
| Quiz attempts | Student and quiz references, saved answers, submission status, and grading results |
| Notifications | User-specific messages and read status |

## Installation and Setup

### Prerequisites

- Node.js 22.13 or later in the 22.x series and npm
- A MongoDB connection string from MongoDB Atlas or a local MongoDB instance
- Python 3 and pip to run the standalone analytics service

### Installation

Clone the repository and install the Node.js dependencies from the project root.

```bash
git clone https://github.com/Collaborative-Study-and-Quiz-Platform/Collaborative-Study-Material-and-Quiz-Platform.git
cd Collaborative-Study-Material-and-Quiz-Platform
npm --prefix backend ci
npm --prefix frontend ci
```

### Environment Variables

Copy `backend/.env.example` to `backend/.env` and set `MONGODB_URI` and `JWT_SECRET`.

| Location | Variable | Purpose |
| --- | --- | --- |
| `backend/.env` | `MONGODB_URI` | MongoDB connection string |
| `backend/.env` | `JWT_SECRET` | Secret used to sign access tokens |
| `backend/.env` | `FRONTEND_URL` | Frontend URL used in links such as password resets |
| `backend/.env` | `SMTP_*` | Optional email delivery settings |
| `frontend/.env` | `VITE_API_URL` | Override when the backend runs at a different URL |
| Analytics service environment | `ANALYTICS_PORT` | Optional port override. The default is `8000`. |

See the [backend README](backend/README.md) for admin account setup and additional settings.

### Running the Application

Run the components in separate terminals from the repository root.

#### Backend

```bash
cd backend
npm run dev
```

The API runs at <http://localhost:5000>. To check the database connection, open <http://localhost:5000/api/health/ready>.

#### Frontend

```bash
cd frontend
npm run dev
```

Open <http://localhost:5173>.

#### Analytics Service

```bash
cd analytics-service
python -m venv .venv
```

Activate the virtual environment with `source .venv/bin/activate` on macOS or Linux, or `.\.venv\Scripts\Activate.ps1` in Windows PowerShell. Then run:

```bash
python -m pip install -r requirements.txt
python -m app.server
```

Check the standalone service at <http://127.0.0.1:8000/health>.

## Usage

- **Instructor** — Upload study materials, create or import questions, schedule a quiz, and grade short-answer submissions.
- **Student** — Browse and bookmark resources, open an available quiz, submit answers, and view the result.

For bulk imports, use the [question import guide](docs/question-import.md) and [CSV template](docs/templates/question-import-template.csv).

## API Documentation

Send `Authorization: Bearer <access-token>` when calling protected backend endpoints.

| Method and endpoint | Purpose |
| --- | --- |
| `POST /api/auth/register` | Register a student or instructor |
| `POST /api/auth/login` | Sign in and obtain tokens |
| `GET /api/materials` | List or search materials |
| `POST /api/materials` | Upload a study material |
| `GET /api/questions` | Browse or filter the question bank |
| `POST /api/questions/import` | Import questions from CSV or Excel |
| `POST /api/quizzes` | Create a quiz |
| `PUT /api/quizzes/:id/schedule` | Set quiz availability |
| `GET /api/quizzes/available` | List quizzes available to students |
| `POST /api/quizzes/:quizId/attempt/start` | Start a quiz attempt |
| `PUT /api/quizzes/:quizId/attempt/answers` | Save answers during an attempt |
| `POST /api/quizzes/:quizId/attempt` | Submit an attempt |
| `GET /api/quizzes/:quizId/attempt/result` | View the result |
| `PUT /api/quizzes/:quizId/submissions/:attemptId/grades` | Save manual grades |
| `GET /api/quizzes/:quizId/submissions/export` | Export submissions as CSV |
| `GET /api/notifications` | List the signed-in user's notifications |

The standalone Flask service exposes `POST /analytics/individual` and `POST /analytics/class`. See the [backend API reference](backend/README.md) and [analytics API reference](analytics-service/README.md) for request and response details.

## Testing

| Component | Commands to run from its directory |
| --- | --- |
| Backend | `npm test` or `npm run test:coverage` |
| Frontend | `npm test`, `npm run lint`, and `npm run build` |
| Analytics service | `python -m unittest -v` |

[GitHub Actions](.github/workflows/ci.yml) runs backend coverage checks, frontend lint and build, and analytics tests.

See the [test summary](docs/testing/Final_Test_Summary_Report.md) and [system validation report](docs/testing/System_Validation_Report.md) for recorded results. The [project documentation](docs/README.md) lists the requirements, architecture, and test plan.

## Contributors

Developed by **Team 13** for **UE24CS341A Software Engineering** at PES University. See the [repository contributors](https://github.com/Collaborative-Study-and-Quiz-Platform/Collaborative-Study-Material-and-Quiz-Platform/graphs/contributors) for individual contributions.

