# 🎵 Cirq

> A Discogs-inspired platform for discovering, cataloging, and managing physical music releases.

---

# Overview

Cirq is a community-driven music catalog platform focused on physical music releases such as vinyl records and CDs.

Inspired by Discogs, Cirq allows users to discover music metadata, build personal collections, contribute new releases, and collaborate with the community to maintain accurate music information.

---

# Project Goals

- Build a searchable music database
- Manage physical releases (Vinyl, CD, Cassette...)
- Manage personal collections
- Support community contributions
- Synchronize metadata from Discogs
- Learn enterprise Java backend architecture

---

# Tech Stack

## Backend

- Java 21
- Spring Boot
- Spring Security
- Spring Data JPA
- Hibernate
- PostgreSQL
- Flyway
- JWT Authentication

## Frontend

- React / Next.js
- TailwindCSS
- TanStack Query

## DevOps

- Docker
- Docker Compose
- Azure DevOps
- Git
- Swagger / OpenAPI

---

# Architecture

```text
React / Next.js
        │
 REST API
        │
Spring Boot
        │
 PostgreSQL
```

The application follows a layered architecture:

```
Controller
    ↓
Service
    ↓
Repository
    ↓
Database
```

Feature-based package organization is used throughout the backend.

---

# Core Modules

- Authentication
- Artist Management
- Album Management
- Physical Release Management
- Track Management
- Collection Management
- Wishlist Management
- Reviews & Ratings
- Community Contributions
- Discogs Integration
- Administration

---

# User Roles

| Role | Description |
|------|-------------|
| Guest | Browse artists, albums and releases |
| Registered User | Manage collection, wishlist and contributions |
| Moderator | Review and approve community submissions |
| Administrator | Manage users, roles and system configuration |

---

# Project Structure

```
com.cirq
│
├── auth
├── user
├── artist
├── album
├── release
├── track
├── label
├── genre
├── collection
├── wishlist
├── review
├── contribution
├── moderation
├── common
└── security
```

---

# Project Roadmap

## Sprint 0

- Project setup
- Architecture
- Database Design
- CI/CD
- Docker

## Sprint 1

- Authentication
- User Profile

## Sprint 2

- Artist Management
- Album Management

## Sprint 3

- Release Management
- Track Management

## Sprint 4

- Collection
- Wishlist

## Sprint 5

- Reviews
- Search

## Sprint 6

- Community Contributions
- Moderation

## Sprint 7

- Discogs Integration

---

# Documentation

The project documentation is organized into the following pages.

| Document | Description |
|----------|-------------|
| Project Overview | Vision and project goals |
| Product Backlog | Azure DevOps work items |
| Architecture | System architecture and design decisions |
| Database Design | ERD and DB Diagram |
| REST API | API specification |
| Business Rules | Core business constraints |
| Discogs Integration | Import and synchronization workflow |
| Deployment | Docker and deployment guide |

---

# References

- https://www.discogs.com/
- https://shop.hangdiathoidai.com/
- https://vocrecords.vn/

---

**Version:** MVP 1.0

**Status:** In Development

**Maintainer:** Nguyen Vu Truong Huy