# Course Content Upload System

Simple app for uploading course files like PDFs, videos and images. Built with React and Spring Boot.

## Features

- Upload files (PDF, MP4, JPG, PNG)
- See file info
- Download files
- Login with JWT
- Nice UI with Tailwind

## What You Need

- Java 17+
- Node.js 16+
- Docker (or run manually)

## Project Structure

```
practical-assignment/
├── backend/          # Spring Boot application
├── frontend/        # React TypeScript application
└── docker-compose.yml
```

## Running with Docker

Easiest way to run everything:

1. Make sure you have Docker installed
2. (Optional) Copy `.env.example` to `.env` if you want to change settings:
   ```bash
   cp .env.example .env
   ```
3. Run this from project root:

```bash
./run.sh
```

Or use docker-compose directly:
```bash
docker-compose up --build
```

This starts:
- Database on port 5432
- Backend API on port 8080  
- Frontend on port 3000

## Running Without Docker

### Backend

1. Go to backend folder:
```bash
cd backend
```

2. Create database:
```sql
CREATE DATABASE coursecontent;
```

3. Update `application.properties` if needed

4. Run:
```bash
./mvnw spring-boot:run
```

Backend runs on `http://localhost:8080`

### Frontend

1. Go to frontend folder:
```bash
cd frontend
```

2. Install packages:
```bash
npm install
```

3. Start:
```bash
npm start
```

Frontend runs on `http://localhost:3000`

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login and get JWT token

### File Operations
- `POST /api/files/upload` - Upload a file (requires authentication)
- `GET /api/files` - Get all file metadata (requires authentication)
- `GET /api/files/{id}` - Get file metadata by ID (requires authentication)
- `GET /api/files/{id}/download` - Download a file (requires authentication)

## Getting Started

### Option 1: Use Default Admin (Easier)

1. Seed database with admin user:
   ```bash
   cd db/seeds
   npm install
   cp .env.example .env  # optional
   npm run seed
   ```

2. Login with:
   - Username: `admin`
   - Password: `password123`

### Option 2: Register New Account

1. Click "Register here" on login page
2. Create your account
3. Login and start uploading files

## Tech Stack

Backend: Spring Boot, Spring Security, JWT, PostgreSQL, Maven

Frontend: React, TypeScript, Tailwind CSS, React Query, Axios

## File Upload Limits

- Maximum file size: 50MB
- Allowed file types: PDF, MP4, JPG, PNG

## Notes

- Files saved in `backend/uploads/` folder
- Tokens expire after 24 hours
- Need to include token in requests for file operations

