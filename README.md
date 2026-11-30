
# 🚀 CareerConnect — Full-Stack Job Portal

### Connecting Talent with Opportunities

![Java](https://img.shields.io/badge/Java-25-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/Security-JWT-blue)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Render](https://img.shields.io/badge/Render-Deployment-black)
![Vercel](https://img.shields.io/badge/Vercel-Deployment-black)

## 📌 Project Overview

CareerConnect is a full-stack recruitment platform designed to bridge the gap between job seekers and recruiters.

The platform enables recruiters to manage companies and publish job opportunities, while job seekers can explore available positions, search for relevant jobs, and submit applications.

The application is built using React.js, Spring Boot, Spring Security, and MySQL, with JWT-based authentication, role-based authorization, and cloud deployment.

---

## 🌐 Live Demo

- **Frontend:** [Live Application](YOUR_FRONTEND_URL)
- **Backend:** [Backend Service](https://careerconnect-backend-gt1a.onrender.com)
- **API Documentation:** [Swagger UI](https://careerconnect-backend-gt1a.onrender.com/swagger-ui/index.html)

> Note: The backend may take some time to respond after inactivity when hosted on Render's free tier.

---

## ✨ Key Features

### 👨‍💼 Recruiter Module

- Secure registration and login.
- Create and manage companies.
- Create, update, and delete job postings.
- Manage recruitment workflows.
- Role-based access to protected operations.

### 👨‍💻 Job Seeker Module

- Secure registration and login.
- Browse available job opportunities.
- Search jobs by title.
- View detailed job descriptions.
- Apply for available job positions.

### 🔐 Security Features

- JWT-based authentication.
- Role-based authorization.
- BCrypt password hashing.
- Protected REST API endpoints.
- Stateless authentication.
- Spring Security integration.
- CORS configuration.

### ⚙️ Backend Features

- RESTful API architecture.
- Controller-Service-Repository architecture.
- Spring Data JPA integration.
- Entity relationship management.
- Input validation.
- Global exception handling.
- Swagger API documentation.

---

## 🛠️ Technology Stack

| Category | Technologies |
|----------|-------------|
| Programming Languages | Java, JavaScript |
| Frontend | React.js, HTML5, CSS3, Vite |
| Backend | Spring Boot, Spring Web |
| Security | Spring Security, JWT, BCrypt |
| ORM | Hibernate, Spring Data JPA |
| Database | MySQL, TiDB Cloud |
| API Integration | Axios, REST APIs |
| API Testing | Swagger UI, Postman |
| Build Tools | Maven, npm |
| Deployment | Docker, Render, Vercel |
| Version Control | Git, GitHub |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    U[Recruiter / Job Seeker] --> F[React Frontend]
    F -->|REST API / Bearer JWT| S[Spring Security]
    S --> C[Controller Layer]
    C --> B[Service Layer]
    B --> R[Repository Layer]
    R -->|JPA / JDBC| D[(MySQL / TiDB Cloud)]
```

### Architecture Overview

- **Frontend Layer:** Handles user interactions and communicates with the backend using Axios.
- **Security Layer:** Validates JWT tokens and manages authentication and authorization.
- **Controller Layer:** Handles incoming HTTP requests.
- **Service Layer:** Implements business logic.
- **Repository Layer:** Performs database operations using Spring Data JPA.
- **Database Layer:** Stores users, companies, jobs, and applications.

---

## 🔑 Authentication and Authorization

CareerConnect implements JWT-based authentication using Spring Security.

### Authentication Workflow

1. The user registers with an appropriate role.
2. The password is securely hashed using BCrypt.
3. The user logs in using email and password.
4. Spring Security validates the credentials.
5. The backend generates a signed JWT.
6. The frontend stores the JWT in sessionStorage.
7. Axios attaches the token to protected API requests.
8. JwtAuthenticationFilter validates the incoming token.
9. SecurityContext stores the authenticated user.
10. Role-based authorization determines access permissions.

```mermaid
flowchart TD
    A[User Login] --> B[Authentication Manager]
    B --> C[Validate Credentials]
    C --> D{Valid Credentials?}
    D -->|Yes| E[Generate JWT]
    D -->|No| F[Authentication Failed]
    E --> G[Store Token in Frontend]
    G --> H[Send Protected API Request]
    H --> I[JWT Authentication Filter]
    I --> J[Security Context]
    J --> K[Role-Based Authorization]
    K --> L[Access Protected Resource]
```

### Supported Roles

| Role | Permissions |
|------|-------------|
| RECRUITER | Manage companies and job postings |
| JOB_SEEKER | Browse jobs and submit applications |

### Authorization Header

```http
Authorization: Bearer <JWT_TOKEN>
```

---

## 🗄️ Database Design

The application uses a relational database with the following core entities:

| Entity | Description |
|--------|-------------|
| User | Stores user information and roles |
| Company | Stores company information |
| Job | Stores job posting details |
| Application | Stores job application information |

### Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ COMPANY : manages
    COMPANY ||--o{ JOB : publishes
    USER ||--o{ APPLICATION : submits
    JOB ||--o{ APPLICATION : receives
```

---

## 📡 REST API Endpoints

### Authentication APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/auth/signup` | Register a new user |
| POST | `/auth/login` | Authenticate user and generate JWT |
| GET | `/auth/me` | Retrieve authenticated user details |

### Company APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/company/create` | Create a company |
| GET | `/company/allCompanies` | Retrieve all companies |

### Job APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/job/create` | Create a new job |
| GET | `/job/getAll` | Retrieve all jobs |
| GET | `/job/getJobById/{id}` | Retrieve job by ID |
| GET | `/job/getJobByTitle/{title}` | Search jobs by title |

For complete API endpoints, request bodies, and response details, refer to Swagger UI.

---

## 🚦 HTTP Status Codes

The application uses standard HTTP status codes for API responses.

| Status Code | Description |
|-------------|-------------|
| 200 | Successful request |
| 201 | Resource created |
| 400 | Invalid request or validation error |
| 401 | Authentication required or invalid credentials |
| 403 | Insufficient permissions |
| 404 | Resource not found |
| 409 | Resource conflict |
| 500 | Internal server error |

---

## 📥 Installation and Local Setup

### Prerequisites

Make sure the following software is installed:

- Java 25
- Maven
- Node.js
- npm
- MySQL
- Git
- IDE (Eclipse, IntelliJ IDEA, or VS Code)

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd CareerConnect
```

### Step 2: Create the Database

Open MySQL Workbench and execute:

```sql
CREATE DATABASE careerconnect;
```

### Step 3: Configure the Backend

Navigate to the Spring Boot backend directory containing `pom.xml`.

Configure the following environment variables:

```env
DB_URL=jdbc:mysql://localhost:3306/careerconnect
DB_USERNAME=your_database_username
DB_PASSWORD=your_database_password
JWT_SECRET=your_secure_random_secret_key
FRONTEND_URL=http://localhost:5173
```

Make sure the `application.properties` file references the environment variables.

Never commit actual database credentials or JWT secrets to GitHub.

### Step 4: Run the Backend

For Windows:

```bash
.\mvnw.cmd spring-boot:run
```

For Linux or macOS:

```bash
./mvnw spring-boot:run
```

Alternatively, using Maven:

```bash
mvn spring-boot:run
```

Backend URL:

```text
http://localhost:9000
```

Swagger UI:

```text
http://localhost:9000/swagger-ui/index.html
```

### Step 5: Configure the Frontend

Navigate to the frontend directory:

```bash
cd frontend/job-portal-frontend
```

Install dependencies:

```bash
npm install
```

Create a `.env.local` file:

```env
VITE_API_BASE_URL=http://localhost:9000
```

### Step 6: Run the Frontend

```bash
npm run dev
```

Open the application:

```text
http://localhost:5173
```

### Production Build

```bash
npm run build
```

---

## ☁️ Cloud Deployment

CareerConnect uses cloud-based infrastructure for application deployment and database management.

| Component | Platform |
|-----------|----------|
| Frontend | Vercel / Render Static Site |
| Backend | Render Web Service |
| Database | TiDB Cloud |
| Containerization | Docker |
| Source Code | GitHub |

### Deployment Architecture

```mermaid
flowchart TD
    A[User Browser] --> B[React Frontend - Vercel or Render]
    B -->|HTTPS / REST APIs| C[Spring Boot - Render]
    C -->|Spring Data JPA / JDBC| D[(TiDB Cloud)]
    E[GitHub Repository] --> B
    E --> C
```

### Database Deployment — TiDB Cloud

- Create a TiDB Cloud cluster.
- Create the application database.
- Import the required database schema.
- Configure secure database connectivity using TLS.
- Store database credentials in backend environment variables.

### Backend Deployment — Render

- Create a Render Web Service.
- Connect the GitHub repository.
- Select the backend root directory.
- Configure the Docker runtime.
- Add the required environment variables.
- Deploy the Spring Boot application.
- Verify the deployed APIs using Swagger UI.

### Frontend Deployment — Vercel or Render

Configure the following build settings:

| Setting | Value |
|---------|-------|
| Framework | Vite |
| Root Directory | frontend/job-portal-frontend |
| Build Command | npm run build |
| Output Directory | dist |

Add the environment variable:

```env
VITE_API_BASE_URL=https://careerconnect-backend-gt1a.onrender.com
```

For Vercel, configure SPA routing using `vercel.json`:

```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

For Render Static Sites, configure a rewrite:

```text
Source: /*
Destination: /index.html
Action: Rewrite
```

Finally, update the backend's `FRONTEND_URL` environment variable with the deployed frontend URL and redeploy the backend.

---

## 📸 Project Screenshots

<!--
Create a screenshots folder in the repository root.
Add your actual project screenshots.
Remove the HTML comment markers to display them.
-->

<!--

### 🏠 Landing Page

![Landing Page](screenshots/landing.png)

### 🔐 Login Page

![Login Page](screenshots/login.png)

### 👨‍💼 Recruiter Dashboard

![Recruiter Dashboard](screenshots/recruiter-dashboard.png)

### 👨‍💻 Job Seeker Dashboard

![Job Seeker Dashboard](screenshots/job-seeker-dashboard.png)

### 💼 Job Listings

![Job Listings](screenshots/jobs.png)

### 📄 Swagger API Documentation

![Swagger UI](screenshots/swagger.png)

-->

---

## 📚 Learning Outcomes

Building CareerConnect helped me gain practical experience in:

- Full-stack application development using Java and React.
- Designing and implementing RESTful APIs.
- Implementing JWT-based authentication and authorization.
- Applying role-based security using Spring Security.
- Designing relational database schemas.
- Managing entity relationships using Spring Data JPA.
- Implementing layered backend architecture.
- Handling exceptions and validating user requests.
- Integrating frontend and backend applications.
- Troubleshooting CORS and database connectivity issues.
- Containerizing applications using Docker.
- Deploying applications on cloud platforms.
- Managing environment variables and application configurations.

---

## 🔮 Future Enhancements

- [ ] Advanced job filtering.
- [ ] AI-powered job recommendations.
- [ ] Resume upload and management.
- [ ] Interview scheduling.
- [ ] Email notifications.
- [ ] Recruiter analytics dashboard.
- [ ] Enhanced application status tracking.
- [ ] Automated unit and integration testing.

---

## 👩‍💻 Author

### Yochitha Raparthi

AI & Data Science Graduate | Aspiring Java Full-Stack Developer

Passionate about building scalable web applications, solving problems, and exploring modern software development technologies.

- GitHub: [GitHub Profile](YOUR_GITHUB_PROFILE_URL)
- LinkedIn: [LinkedIn Profile](YOUR_LINKEDIN_PROFILE_URL)

---

## 🤝 Feedback and Contributions

Feedback, suggestions, and ideas for improvement are always welcome.

If you find any issues or have suggestions for new features, feel free to open an issue in this repository.

---

## ⭐ Support

If you find this project useful or interesting, consider giving the repository a star!

Thank you for exploring CareerConnect.

**Built with Java, Spring Boot, React.js, and a passion for learning. ❤️**
