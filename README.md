# Collaborative Study Material and Quiz Platform


A web platform where instructors share study materials, manage question banks, and run quizzes. Students can find resources, take scheduled quizzes, and view their results.

## Features

| Area | What the platform supports |
| --- | --- |
| Study materials | Instructors can upload, edit, and delete resources. Students can search, view, download, bookmark, rate, and comment on materials. |
| Question bank | Create MCQs, true/false questions, and short-answer questions. Search and filter by subject, topic, difficulty, type, or tag. Check for duplicates and import questions in bulk from CSV or Excel (`.xlsx`). |
| Quizzes and grading | Create and schedule timed quizzes. Students can save answers and submit attempts. MCQs and true/false questions are graded automatically, while instructors grade short answers and can export quiz results as CSV. |
| Accounts and notifications | Student and instructor registration, JWT sessions, role-based access, password reset, and in-app notifications for registration and quiz submission. Email delivery is available with SMTP configuration. |
| Performance analytics | The Python service computes individual and class reports. The web dashboard displays seeded reports with charts, tables, and CSV/PDF export. Live reports from quiz attempts are a planned integration. |

## Project Structure

| Directory | Purpose |
| --- | --- |
| [`frontend/`](frontend/) | React and Vite web client |
| [`backend/`](backend/) | Node.js and Express REST API. MongoDB stores application data, and uploaded files are stored on local disk. |
| [`analytics-service/`](analytics-service/) | Standalone Python and Flask service for performance reports |
| [`docs/`](docs/) | Requirements, architecture, test plan, test reports, and feature notes |

## Run Locally

Use Node.js 22.13 or later in the 22.x series, npm, and a MongoDB connection string.

### 1. Start the backend

From the repository root, open `backend/`, copy `.env.example` to `.env`, and set `MONGODB_URI` and `JWT_SECRET`. Then run:

```bash
npm ci
npm run dev
```

The API uses port `5000` by default. Open <http://localhost:5000/api/health/ready> to check the MongoDB connection.

### 2. Start the frontend

In a second terminal, open `frontend/` and run:

```bash
npm ci
npm run dev
```

Open <http://localhost:5173> and register as a student or instructor. If the backend uses a different URL, set `VITE_API_URL` in `frontend/.env`. For admin account setup, see the [backend README](backend/README.md).

The [analytics service README](analytics-service/README.md) has separate setup instructions for the Python service.

## Testing and CI

| Component | Commands |
| --- | --- |
| Backend | `npm test` or `npm run test:coverage` from `backend/` |
| Frontend | `npm test`, `npm run lint`, and `npm run build` from `frontend/` |
| Analytics | `python -m unittest -v` from `analytics-service/` after installing its dependencies |

[GitHub Actions](.github/workflows/ci.yml) runs backend coverage checks, frontend lint and build, and analytics tests.

## Documentation

- [Project documentation](docs/README.md) for the SRS, architecture and design, and test plan
- [Final test summary](docs/testing/Final_Test_Summary_Report.md) and [system validation report](docs/testing/System_Validation_Report.md)
- [Question import guide](docs/question-import.md) and [CSV template](docs/templates/question-import-template.csv)
- [Implementation differences from the original design](docs/Deviations_from_SRS_and_SAD.md)
