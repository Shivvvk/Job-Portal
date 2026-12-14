
# 💼 Job Portal – Full Stack Recruitment Platform

A full-stack recruitment platform built using the MERN stack that connects job seekers and recruiters through a centralized, responsive web application.

The project demonstrates practical knowledge of full-stack development, REST API integration, authentication, database management and frontend state management.

## 🚀 Live Demo

[Explore Job Portal](https://job-portal-dun-alpha.vercel.app)

## 🛠️ Technology Stack

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Redux](https://img.shields.io/badge/Redux-764ABC?style=for-the-badge&logo=redux&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

## 📌 Project Overview

Job Portal aims to simplify the recruitment process by providing a digital platform for discovering employment opportunities and managing recruitment activities.

The application follows a client-server architecture, with React handling the frontend, Node.js and Express.js powering the backend, and MongoDB managing persistent data.

## ✨ Key Features

- User registration and authentication.
- JWT-based authentication mechanism.
- Dedicated interfaces for job seekers and recruiters.
- Job discovery and recruitment workflows.
- Dashboard-based user experience.
- Centralized state management using Redux Toolkit.
- RESTful API integration.
- Responsive and user-friendly interface.
- MongoDB-based data persistence.
- Frontend deployment using Vercel.

## ⚙️ Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Component-based frontend development |
| JavaScript | Application logic and interactivity |
| HTML5 & CSS3 | Web page structure and styling |
| Redux Toolkit | Global state management |
| Node.js | Backend runtime environment |
| Express.js | Server-side logic and REST APIs |
| MongoDB | NoSQL database management |
| JWT | Token-based authentication |
| Git & GitHub | Version control |
| Vercel | Frontend deployment |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Job Seeker / Recruiter] --> B[React Frontend]
    B --> C[Redux Toolkit]
    B <-->|HTTP Requests / Responses| D[Express REST API]
    D --> E[JWT Authentication]
    E --> F[Application Logic]
    F <--> G[(MongoDB Database)]
```

## 📂 Project Structure

High-level organization:

```text
Job-Portal/
├── frontend/       # React client application
├── backend/        # Node.js and Express server
└── README.md       # Project documentation
```

## 💻 Getting Started

### Prerequisites

Ensure the following tools are installed:

- Node.js
- npm
- MongoDB or MongoDB Atlas
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Shivvvk/Job-Portal.git
cd Job-Portal
```

### 2. Configure the backend

```bash
cd backend
npm install
```

Configure the required environment variables according to the backend source code, including the database connection and authentication secret.

Use the start or development command defined in the backend `package.json`.

### 3. Configure the frontend

Open a separate terminal:

```bash
cd Job-Portal/frontend
npm install
```

Configure the backend API URL if required and run the development script specified in the frontend `package.json`.

Use the localhost URL displayed in the terminal to access the application.

## 🔐 Authentication and Security

The application uses JWT-based authentication to manage user access and authenticate protected requests.

Sensitive information, including database credentials and authentication secrets, should be stored in environment variables and excluded from version control.

## ☁️ Deployment

The frontend is hosted using Vercel.

A related infrastructure and DevOps project explores containerization, deployment automation and CI/CD workflows for the Job Portal application.

[Explore DevOps Project](https://github.com/Shivvvk?tab=repositories)

## 📚 Technical Skills Demonstrated

- MERN Stack Development
- Frontend and Backend Integration
- REST API Development
- Database Management
- JWT Authentication
- Redux State Management
- Responsive Web Development
- Client-Server Architecture
- Git and GitHub
- Application Deployment
- Debugging and Problem Solving

## 🔮 Future Enhancements

- Advanced job search and filtering.
- AI-powered job recommendations.
- Resume analysis and job matching.
- Email notifications.
- Enhanced application tracking.
- Automated unit and integration testing.
- Improved security and performance.
- Expanded CI/CD automation.

## 🤝 Contributions

Suggestions, bug reports and improvement ideas are welcome through GitHub Issues and Pull Requests.

## 👨‍💻 Developer

Developed by Shiv Kumar.

[GitHub Profile](https://github.com/Shivvvk)

---

⭐ If you find this project useful, consider starring the repository.
