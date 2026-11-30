CareerConnect — Full-Stack Job Portal
Connecting talent with opportunities.
CareerConnect is a full-stack recruitment platform that connects job seekers with recruiters. It provides role-based workflows for managing companies, publishing job opportunities, browsing vacancies, and submitting applications. The application combines a React frontend with a Spring Boot REST API and a cloud-hosted MySQL-compatible database.
Live Demo
- Frontend: Add your active frontend URL here
- Backend API: Render
- API documentation: Swagger UI
The backend may take a short time to respond after inactivity if hosted on a free Render instance.

Key Features
Recruiter	Job Seeker
Register and log in	Register and log in
Create and manage companies	Browse available jobs
Create, update and delete job postings	Search jobs by title
Manage recruitment workflows	Submit job applications

Security and Backend
- JWT-based authentication and role-based authorization with Spring Security.
- BCrypt password hashing and protected REST endpoints.
- Layered architecture with Controller, Service and Repository layers.
- Spring Data JPA for persistence and entity relationships.
- Input validation and centralized exception handling.
- Swagger UI for API exploration and testing.
Technology Stack
Layer	Technologies
Frontend	React.js, Vite, HTML, CSS, JavaScript, Axios
Backend	Java, Spring Boot, Spring Web, Spring Data JPA
Security	Spring Security, JWT, BCrypt
Database	MySQL, TiDB Cloud
API testing	Swagger UI, Postman
Deployment	Docker, Render, Vercel
Version control	Git, GitHub

System Architecture
```mermaid
flowchart TD
    U[Recruiter / Job Seeker] --> F[React Frontend]
    F -->|HTTPS REST API / Bearer JWT| S[Spring Security]
    S --> C[Controller Layer]
    C --> B[Service Layer]
    B --> R[Repository Layer]
    R -->|JPA / JDBC| D[(MySQL / TiDB Cloud)]
```
The frontend communicates with the backend through REST APIs. Spring Security authenticates protected requests before the controller delegates business logic to the service layer. Repositories handle database operations.
Authentication and Authorization
1. A user registers with an appropriate role. The password is stored as a BCrypt hash.
2. During login, Spring Security verifies the submitted credentials.
3. The backend generates a signed JWT after successful authentication.
4. The frontend stores the token in sessionStorage and attaches it to protected requests using an Axios interceptor.
5. The JWT authentication filter validates the token and establishes authentication in the SecurityContext.
6. Role-based rules such as @PreAuthorize restrict recruiter-only operations.
Authorization: Bearer <access-token>
A job seeker must not be permitted to create jobs through recruiter-only endpoints. Missing or invalid authentication should return 401, while insufficient permissions should return 403.
Database Design
The core domain includes:
- User: Account information and role (RECRUITER or JOB_SEEKER).
- Company: Company information associated with a recruiter.
- Job: Job posting associated with a company.
- Application: Connects a job seeker with a job and tracks application information.
```mermaid
erDiagram
    USER ||--o{ COMPANY : manages
    COMPANY ||--o{ JOB : publishes
    USER ||--o{ APPLICATION : submits
    JOB ||--o{ APPLICATION : receives
```
REST API Overview
Selected routes from the project are listed below. Refer to Swagger UI for the complete API contract, request bodies and access requirements.
Method	Endpoint	Purpose
POST	/auth/signup	Register a user
POST	/auth/login	Authenticate and obtain JWT
GET	/auth/me	Retrieve authenticated user
POST	/company/create	Create a company
GET	/company/allCompanies	List companies
POST	/job/create	Publish a job
GET	/job/getAll	List jobs
GET	/job/getJobById/{id}	Retrieve job details
GET	/job/getJobByTitle/{title}	Search jobs by title


Getting Started Locally
Prerequisites
- JDK compatible with the backend (Java 25 for the deployment configuration)
- Maven or Maven Wrapper
- Node.js and npm
- MySQL or a TiDB Cloud database
- Git
1. Clone the repository
git clone <your-github-repository-url>
cd <repository-folder>
2. Configure the database
For local MySQL, create a database:
CREATE DATABASE careerconnect;
Alternatively, create the schema in TiDB Cloud and use the connection details supplied by its Connect dialog, including the required TLS configuration.
3. Configure and run the backend
Open the backend folder containing pom.xml. Set the following environment variables in your IDE run configuration or terminal. Example local values:
Variable	Example
DB_URL	jdbc:mysql://localhost:3306/careerconnect
DB_USERNAME	Your local database username
DB_PASSWORD	Your database password
JWT_SECRET	A strong randomly generated key in the format expected by the JWT implementation
FRONTEND_URL	http://localhost:5173


Ensure application.properties references the corresponding environment variables. Never commit actual credentials or signing keys.

Run on Windows:
.\mvnw.cmd spring-boot:run
On Linux/macOS:
./mvnw spring-boot:run
If the wrapper is unavailable, use mvn spring-boot:run with Maven installed.

Local backend: http://localhost:9000

Local Swagger UI: http://localhost:9000/swagger-ui/index.html
4. Configure and run the frontend
From the repository root:
cd frontend/job-portal-frontend
npm install
Create .env.local in the frontend directory:
VITE_API_BASE_URL=http://localhost:9000
Start the development server:
npm run dev
Open http://localhost:5173 (or the URL displayed by Vite).

To create a production build:
npm run build
Cloud Deployment
Component	Hosting	Configuration
Database	TiDB Cloud	MySQL-compatible connection with TLS
Backend	Render Web Service	Docker, database and JWT environment variables
Frontend	Vercel or Render Static Site	Vite build, dist output


Database — TiDB Cloud
Create a cluster and schema, configure database access, and import any required schema or sanitized seed data. Use the JDBC connection details provided by TiDB Cloud.
Backend — Render
Create a Web Service connected to the GitHub repository. Select the backend root directory containing the Dockerfile and configure DB_URL, DB_USERNAME, DB_PASSWORD, JWT_SECRET and FRONTEND_URL. Ensure Spring Boot listens on Render's assigned PORT. Deploy and test the API using Swagger.
Frontend — Vercel or Render
Select frontend/job-portal-frontend as the root directory. Configure npm run build as the build command and dist as the output directory. Set:
VITE_API_BASE_URL=https://careerconnect-backend-gt1a.onrender.com
For Vercel, use vercel.json for SPA routing:
{"rewrites":[{"source":"/(.*)","destination":"/index.html"}]}
For Render Static Sites, configure a rewrite from /* to /index.html in the dashboard.

Finally, update the backend's FRONTEND_URL to the active frontend origin and redeploy. If both frontends are active, configure CORS to allow both trusted origins.
Project Screenshots
<!-- Add real screenshots to a screenshots/ folder and uncomment these lines.
### Landing Page
![Landing page](screenshots/landing.png)
### Recruiter Dashboard
![Recruiter dashboard](screenshots/recruiter-dashboard.png)
### Job Seeker Dashboard
![Job seeker dashboard](screenshots/job-seeker-dashboard.png)
### Job Listings
![Job listings](screenshots/jobs.png)
-->Screenshots will be added here to demonstrate the user interface and recruitment workflows.
What I Learned
- Designing REST APIs and implementing layered backend architecture.
- Integrating React with Spring Boot using Axios.
- Implementing JWT authentication, BCrypt and role-based access control.
- Managing relational database entities and persistence using JPA.
- Troubleshooting CORS, authentication, database connectivity and cloud deployment issues.
- Deploying a full-stack application using environment-based configuration.
Future Enhancements
- Interview scheduling and notifications.
- Advanced job filtering and recommendations.
- Improved recruiter analytics and application tracking.
- Automated integration and security testing.
Author
Yochitha Raparthi — AI & Data Science graduate and aspiring Java Full-Stack Developer.

Feedback and suggestions are welcome. If you find this project useful, consider starring the repository.
