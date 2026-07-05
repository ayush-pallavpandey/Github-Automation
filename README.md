# GitHub Automation Platform

> A full-stack automation platform built with **Spring Boot**, **React**, and the **GitHub REST API** to streamline repository management, issue tracking, pull requests, releases, and developer workflows.

---

## Overview

GitHub Automation Platform is designed to simplify repetitive GitHub operations through a modern web application. Instead of interacting directly with GitHub for every task, users can securely manage repositories, issues, pull requests, releases, and notifications from a unified dashboard.

The project demonstrates real-world backend development, third-party API integration, secure authentication, and production-ready application architecture.

---

## Features

### Repository Management

* Create repositories
* List repositories
* Search repositories
* Rename repositories
* Archive repositories
* Delete repositories

### Branch Management

* Create branches
* List branches
* Delete branches
* Merge branches
* Branch protection support

### Issue Management

* Create issues
* Assign issues
* Add labels
* Close and reopen issues
* Search issues

### Pull Requests

* Create pull requests
* Review pull requests
* Approve pull requests
* Merge pull requests
* View pull request history

### Release Management

* Create releases
* Publish releases
* Delete releases
* View release history

### User Dashboard

* GitHub profile summary
* Repository statistics
* Commit activity
* Language usage
* Contribution overview
* Notifications

---

## Technology Stack

### Frontend

* React
* Vite
* Tailwind CSS
* React Router
* Axios
* React Hook Form
* Zod
* TanStack Query
* Recharts
* Lucide React

### Backend

* Java 21
* Spring Boot 3
* Spring Web
* Spring Security
* Spring Validation
* Spring Data JPA
* WebClient / OpenFeign
* Global Exception Handling

### Database

* MySQL

### API Integration

* GitHub REST API
* OAuth 2.0
* Personal Access Token Authentication

### Documentation

* Swagger / OpenAPI

### DevOps

* Maven
* Docker
* GitHub Actions
* AWS Deployment

---

## Project Architecture

```text
React Frontend
        │
        ▼
Spring Boot REST API
        │
        ▼
GitHub REST API
        │
        ▼
GitHub Resources
Repositories
Issues
Pull Requests
Releases
Notifications
```

---

## Folder Structure

```text
github-automation-platform/

├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── controller/
│   ├── service/
│   ├── client/
│   ├── dto/
│   ├── security/
│   ├── config/
│   ├── exception/
│   └── repository/
│
├── docs/
├── screenshots/
├── docker/
└── README.md
```

---

## Authentication

This project supports secure communication with GitHub using:

* OAuth 2.0 Login
* GitHub Personal Access Tokens
* Bearer Token Authentication
* Secure API Requests
* Role-based endpoint protection

---

## API Modules

* Authentication API
* Repository API
* Branch API
* Issue API
* Pull Request API
* Release API
* Notification API
* Profile API

---

## Error Handling

The backend provides centralized exception handling for common scenarios, including:

* Invalid authentication
* Unauthorized requests
* Repository not found
* API rate limit exceeded
* Validation failures
* Network and server errors

---

## Learning Outcomes

This project demonstrates practical experience with:

* REST API design
* Third-party API integration
* OAuth 2.0 authentication
* API key management
* HTTP methods and status codes
* Request and response handling
* JSON serialization
* Exception handling
* Secure backend development
* Frontend-backend communication
* Clean architecture
* Production-ready application structure

---

## Future Enhancements

* GitHub Actions workflow management
* Repository analytics dashboard
* Team collaboration features
* Webhook integration
* Organization management
* AI-powered repository insights
* Automated pull request reviews
* CI/CD monitoring dashboard

---

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/your-username/github-automation-platform.git
```

### Backend

```bash
cd backend
mvn spring-boot:run
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

---

## Environment Variables

Create a `.env` file for the frontend and configure your backend `application.properties` with the required credentials.

Example values:

```text
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
GITHUB_ACCESS_TOKEN=
BACKEND_URL=http://localhost:8080
```

---

## Screenshots

Add screenshots after completing the UI:

* Login
* Dashboard
* Repository Management
* Issues
* Pull Requests
* Releases
* Profile
* Notifications

---

## Deployment

The application can be deployed using:

* Docker
* AWS EC2
* Render
* Railway
* Vercel (Frontend)
* GitHub Actions CI/CD

---

## Resume Highlights

* Developed a full-stack GitHub automation platform using Spring Boot and React.
* Integrated GitHub REST APIs with OAuth 2.0 and secure authentication.
* Implemented repository, issue, pull request, and release automation.
* Built a scalable RESTful backend with centralized exception handling.
* Designed a responsive frontend dashboard with modern UI components.
* Prepared the application for containerized deployment and CI/CD pipelines.

---

## License

This project is released under the MIT License.

---

## Author

**Ayush Pallav Pandey**

If you found this project helpful, consider giving it a ⭐ to support the repository.
