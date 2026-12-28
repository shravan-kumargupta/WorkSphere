# Job Portal – MERN Stack Application

A full-stack job portal application built using the MERN stack that connects job seekers with recruiters through dedicated dashboards, secure authentication, and job application management.

## Overview

Job Portal is a web-based platform designed to simplify the recruitment process. It provides separate functionalities for students (job seekers) and recruiters (job providers).

Students can create profiles, upload resumes, explore job opportunities, and track applications. Recruiters can register companies, publish job openings, review applications, and manage candidates.

## Features

### Student Dashboard
- User registration and secure login.
- Update personal profile and bio.
- Upload profile pictures and resumes.
- Add and manage skills.
- Browse available job opportunities.
- Apply for jobs.
- Track application status.
- Manage personal information.

### Recruiter Dashboard
- Recruiter registration and login.
- Register and manage companies.
- Create and publish job postings.
- View applicants for posted jobs.
- Review candidate applications.
- Accept or reject applications.

### Additional Features
- JWT-based authentication.
- Role-based access management.
- Cloudinary integration for file storage.
- Responsive user interface.
- State management using Redux Toolkit.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript |
| State Management | Redux Toolkit, React Redux |
| Styling | Tailwind CSS, ShadCN UI |
| UI Components | Radix UI, Lucide React |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JSON Web Tokens (JWT), bcryptjs |
| File Storage | Cloudinary, Multer |
| API Communication | Axios |
| API Testing | Postman |
| Build Tool | Vite |

## Project Structure

```text
Job-Portal/
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middlewares/
│   ├── utils/
│   └── index.js
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── redux/
│   │   ├── hooks/
│   │   └── assets/
│   ├── index.html
│   └── package.json
│
├── package.json
├── package-lock.json
└── README.md
```

*Note: This is a high-level representation of the project structure.*

## Getting Started

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- MongoDB database (local or MongoDB Atlas)
- Cloudinary account

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd Job-Portal
```

### 2. Install Backend Dependencies

From the project root:

```bash
npm install
```

### 3. Install Frontend Dependencies

```bash
cd frontend
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the `backend` directory.

Add the following environment variables:

```env
PORT=8000

MONGODB_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

Replace the example values with your actual credentials.

**Important:** Never upload your `.env` file or expose API keys, database credentials, or JWT secrets on GitHub.

### 5. Run the Backend

Open a terminal in the project root:

```bash
npm run dev
```

### 6. Run the Frontend

Open another terminal:

```bash
cd frontend
npm run dev
```

The Vite development server will provide a local URL, usually:

```text
http://localhost:5173
```

## Available Scripts

### Backend

| Command | Description |
|---|---|
| `npm run dev` | Start backend using Nodemon |
| `npm start` | Start backend using Node.js |
| `npm run build` | Install dependencies and build frontend |

### Frontend

Run these commands inside the `frontend` directory.

| Command | Description |
|---|---|
| `npm run dev` | Start Vite development server |
| `npm run build` | Create production build |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint |

## Application Workflow

1. Students and recruiters register on the platform.
2. Users log in and access their respective dashboards.
3. Students complete their profiles and upload resumes.
4. Recruiters register companies and publish job openings.
5. Students browse and apply for available jobs.
6. Recruiters review applications and update candidate status.
7. Students track their application progress.

## Deployment

The application can be deployed using the following services:

| Component | Suggested Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | MongoDB Atlas |
| File Storage | Cloudinary |

Configure all required environment variables in the respective hosting platforms before deployment.

## Future Enhancements

- Real-time application notifications.
- Advanced job search and filtering.
- Recruiter analytics dashboard.
- Email notifications for application updates.
- Improved candidate recommendations.
- Enhanced mobile responsiveness.

## Author

**Shravan Kumar Gupta**

- GitHub: [shravan-kumargupta](https://github.com/shravan-kumargupta)

---

*Connecting Talent with Opportunities – Your Career Starts Here.*