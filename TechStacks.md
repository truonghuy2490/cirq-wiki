# Technology Stack

This page describes the technology stack used in the Cirq project.

---

# Overview

Cirq is built as a modern full-stack web application using **Java** for the backend and **TypeScript** for the frontend.

The project follows a RESTful architecture with JWT authentication and PostgreSQL as the primary database.

---

# Backend

## Language

- Java 21

## Framework

- Spring Boot 3
- Spring Web MVC
- Spring Security
- Spring Data JPA
- Hibernate ORM

## Authentication & Authorization

- JWT Access Token
- Refresh Token
- Role-Based Authorization (RBAC)
- BCrypt Password Encoder

## Database

- PostgreSQL
- Flyway Migration

## Validation & Mapping

- Jakarta Bean Validation
- MapStruct

## API Documentation

- OpenAPI 3
- Swagger UI

## Testing

- JUnit 5
- Mockito
- AssertJ
- Testcontainers

## Build Tool

- Maven

## Development Tools

- Docker
- Docker Compose
- Postman

---

# Frontend

## Language

- TypeScript

## Framework

- React 19
- Next.js 15

## UI

- Tailwind CSS
- shadcn/ui

## State Management

- TanStack Query
- React Hook Form

## Validation

- Zod

## HTTP Client

- Axios

## Routing

- Next.js App Router

## Development Tools

- ESLint
- Prettier

---

# DevOps

## Version Control

- Git
- Azure Repos

## Project Management

- Azure DevOps Boards
- Azure DevOps Wiki

## Continuous Integration

- Azure Pipelines (Planned)

## Containerization

- Docker
- Docker Compose

---

# Development Environment

| Component | Version |
|------------|---------|
| Java | 21 |
| Spring Boot | 3.x |
| Node.js | 22 LTS |
| npm | Latest LTS |
| PostgreSQL | 16 |
| Docker | Latest |
| Maven | 3.9+ |

---

# Project Structure

## Backend

```
cirq-api
├── src
├── pom.xml
└── Dockerfile
```

## Frontend

```
cirq-web
├── src
├── package.json
├── tsconfig.json
└── Dockerfile
```

---

# Future Improvements

The following technologies are planned for future releases:

## Backend

- Redis
- Elasticsearch / OpenSearch
- RabbitMQ
- Cloudinary
- MinIO
- Spring Cache

## Frontend

- TanStack Table
- React Virtual
- Storybook

## DevOps

- Azure App Service
- Azure Database for PostgreSQL
- GitHub Actions / Azure Pipelines
- SonarQube
- OWASP Dependency Check