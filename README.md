# Fitness Tracking Application

### Full-Stack Microservices Application | 2026

A full-stack fitness tracking application built using Java, Spring Boot Microservices, React, MongoDB, PostgreSQL, RabbitMQ and AI-powered recommendations.

The application allows users to register, authenticate, record fitness activities, monitor their exercise history and receive personalized fitness recommendations.

---

## 1. Project Overview

The Fitness Tracking Application is designed using a microservices architecture, with independent services responsible for user management, activity tracking and fitness recommendations.

The application demonstrates practical implementation of:

- Microservices Architecture
- RESTful API Development
- Distributed Service Communication
- Database Integration
- Authentication and Authorization
- Asynchronous Messaging
- AI-Powered Recommendations
- React Frontend Development

The primary objective is to build a scalable and maintainable fitness management platform using modern software engineering technologies.

## 2. Technologies Used

### Backend
- Java
- Spring Boot
- Spring Security
- Spring Data JPA
- Spring Data MongoDB
- Spring WebFlux / WebClient
- Spring Cloud Gateway
- Netflix Eureka

### Frontend
- React
- JavaScript
- Material UI
- Redux Toolkit
- React Router
- Axios
- Vite

### Databases
- PostgreSQL
- MongoDB

### Messaging
- RabbitMQ

### Authentication
- Keycloak
- OAuth 2.0 / OpenID Connect

### AI Integration
- Google Gemini API

### Development Tools
- IntelliJ IDEA
- Visual Studio Code
- Maven
- Git
- GitHub
- Postman
- Docker

## 3. System Architecture

The application follows a distributed microservices architecture.

### Core Components

**1. API Gateway**
- Provides a single entry point for frontend API requests.
- Routes requests to the appropriate backend services.
- Supports service discovery and load balancing.

**2. Eureka Discovery Server**
- Registers application microservices.
- Enables service discovery.
- Allows services to locate one another dynamically.

**3. User Service**
- Handles user registration and management.
- Validates user information.
- Communicates with PostgreSQL.
- Provides user validation endpoints.

**4. Activity Service**
- Manages fitness activity records.
- Stores activity information in MongoDB.
- Communicates with the User Service for user validation.
- Publishes activity events through RabbitMQ.

**5. AI / Recommendation Service**
- Processes fitness activity information.
- Generates personalized fitness recommendations.
- Uses AI integration to provide activity analysis and suggestions.

**6. React Frontend**
- Provides the user interface.
- Supports user authentication.
- Allows users to record and view fitness activities.
- Displays activity details and recommendations.

**7. Keycloak**
- Manages user authentication.
- Supports OAuth 2.0 and OpenID Connect.
- Provides access tokens for secured API requests.

**8. RabbitMQ**
- Supports asynchronous communication between microservices.
- Uses exchanges, queues and routing keys to distribute activity events.

## 4. Database Architecture

The application uses different databases based on service requirements.

| Service | Database | Purpose |
|---|---|---|
| User Service | PostgreSQL | User information and relational data |
| Activity Service | MongoDB | Fitness activity records |
| AI Service | MongoDB | Recommendation and activity analysis data, where configured |

## 5. Microservices Communication

The application uses different communication mechanisms:

- REST APIs for client-server communication.
- Spring WebClient for communication between services.
- Eureka for service discovery.
- RabbitMQ for asynchronous messaging.

RabbitMQ configuration:

| Configuration | Value |
|---|---|
| Exchange | fitness.exchange |
| Queue | activity.queue |
| Routing Key | activity.tracking |

## 6. Application Features

- User registration and authentication.
- Secure API access.
- Fitness activity tracking.
- Activity history.
- Individual activity details.
- AI-powered fitness recommendations.
- Microservices-based backend architecture.
- Asynchronous event communication.

## 7. API Endpoints

The API Gateway runs on port 8080.

### User Service

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/users/register | Register a user |
| GET | /api/users/{userId}/validate | Validate a user |

### Activity Service

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/activities | Create a fitness activity |
| GET | /api/activities | Retrieve activities |
| GET | /api/activities/{activityId} | Retrieve activity details |

### Recommendation Service

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/recommendations/user/{userId} | Retrieve user recommendations |
| GET | /api/recommendations/activity/{activityId} | Retrieve activity recommendations |

Note: Endpoints are accessed through the API Gateway. Authentication may be required.

## 8. Application Ports

| Component | Port |
|---|---|
| React Frontend | 5173 |
| API Gateway | 8080 |
| User Service | 8081 |
| Activity Service | 8082 |
| Eureka Server | 8761 |
| Keycloak | 8181 |
| RabbitMQ | 5672 |

Other service ports should be configured according to the actual application configuration.

## 9. Prerequisites

Before running the application, ensure you have installed:

- Java Development Kit (JDK)
- Maven
- Node.js and npm
- PostgreSQL
- MongoDB
- RabbitMQ
- Docker (where required)
- Keycloak

## 10. Running the Application

### Step 1: Start Infrastructure Dependencies

Start PostgreSQL, MongoDB, RabbitMQ and Keycloak.

Ensure the required databases, credentials and environment variables are configured.

### Step 2: Start Eureka Server

Start the Eureka discovery service.

Eureka Dashboard:

http://localhost:8761

### Step 3: Start Backend Microservices

Start the services in the appropriate order:

1. User Service
2. Activity Service
3. AI / Recommendation Service
4. API Gateway

Ensure all services successfully register with Eureka.

### Step 4: Start the React Frontend

Navigate to the frontend directory:

```bash
cd fitness-app-frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open:

http://localhost:5173

## 11. Future Improvements

- Deploy microservices to AWS.
- Containerize all services using Docker.
- Introduce Kubernetes orchestration.
- Implement CI/CD pipelines using GitHub Actions.
- Improve monitoring and centralized logging.
- Implement automated unit and integration testing.
- Introduce cloud-based database infrastructure.
- Improve application scalability and fault tolerance.

## 12. Project Status

This project is under active development.

Additional features, testing and cloud deployment improvements are ongoing.

## 13. Author

**Godspower Ogunseri**

Cloud Computing | Java | Spring Boot | Microservices | AWS

GitHub: https://github.com/Ogunseripower

---

## 14. License

This project is available under the MIT License, subject to the terms of the included LICENSE file.

## Reference
EmbarkX