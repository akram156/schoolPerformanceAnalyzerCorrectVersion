# School Performance Analyzer

A full-stack application for analyzing student results from Excel exports of the Algerian education platform. It generates class and subject performance reports, helps compare trimester results, and lets users save and revisit analyses.

## Features

- Import `.xls` and `.xlsx` student result files.
- Select the school level, academic year, grade, stream (for high school), and trimester.
- Review class averages, student rankings, subject-level statistics, pass/fail rates, and student distributions.
- Compare trimester results and export analysis reports as PDF.
- Create an account, verify an email address, sign in, and manage saved analyses and profile settings.
- Use the interface in English, French, or Arabic.

## Tech stack

- **Frontend:** React 19, Vite, React Router, Bootstrap, Recharts
- **Backend:** Node.js, Express 5, MongoDB/Mongoose, JWT
- **Reports and files:** XLS/XLSX import, PDF export, Cloudinary profile images

## Requirements

- Node.js and npm
- MongoDB (local or hosted)
- Email account/SMTP credentials for email verification and password-reset messages
- Cloudinary credentials if profile image uploads are needed

## Run locally

### 1. Configure the backend

```bash
cd backend
npm install
```

Create `backend/.env`:

```dotenv
PORT=9825
DB_URI=mongodb://127.0.0.1:27017/school-performance-analyzer
SECRET_KEY=replace-with-a-long-random-secret
EMAIL_USER=your-sender@example.com
EMAIL_PASSWORD=your-email-app-password
CLOUD_NAME=your-cloudinary-cloud-name
API_KEY=your-cloudinary-api-key
API_SECRET=your-cloudinary-api-secret
```

`EMAIL_USER` and `EMAIL_PASSWORD` are used for verification and password-reset emails. The `CLOUD_*` values are used for profile image uploads. Keep real credentials in `.env` and never commit them.

Start MongoDB, then run the API:

```bash
npm run dev
```

The backend listens on port `9825` by default; set `PORT` to change it.

### 2. Configure and run the frontend

In a second terminal:

```bash
cd frontend
npm install
```

Create `frontend/.env`:

```dotenv
VITE_API_URL=http://localhost:9825
```

Start the development server:

```bash
npm run dev
```

Vite prints the local frontend URL in the terminal. The frontend sends API requests to the URL in `VITE_API_URL`.

## Production build

Build the frontend with:

```bash
cd frontend
npm run build
```

The production files are written to `frontend/dist`. Set `VITE_API_URL` to the deployed backend URL when building for production. Configure the backend environment variables and MongoDB connection in the hosting provider; do not put server secrets in frontend variables.

## Input file

Use an Excel workbook exported from the Algerian education platform. The analyzer expects the platform's student and subject columns, including student names and trimester averages. Choose the matching level, grade, stream where applicable, and trimester before generating a report. Files with a different layout may not be analyzed correctly.

## Privacy

Student spreadsheets may contain personal information. Use sample or anonymized files for public demonstrations, and do not commit student records, database data, or environment files to the repository.

## Repository structure

```text
backend/   Express API, MongoDB models, authentication, analysis and file handling
frontend/  React application and user interface
```
