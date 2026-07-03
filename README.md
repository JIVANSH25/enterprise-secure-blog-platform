# Secure Blog Platform

## Overview

Secure Blog Platform is a production-ready full-stack blogging application built using modern web technologies. The platform provides secure authentication, content management, asynchronous background processing, and scalable backend architecture.

Built with **Next.js**, **NestJS**, **PostgreSQL (Neon)**, **Redis**, and **BullMQ**, the application demonstrates enterprise backend design principles while delivering a responsive and secure user experience.

---

## Live Demo

### Frontend

https://secure-blog-platform-rho.vercel.app/

### Backend

https://secure-blog-platform-0rpi.onrender.com/

---

# Technology Stack

## Frontend

- Next.js (App Router)
- Tailwind CSS
- Axios
- JWT Authentication
- Vercel Deployment

## Backend

- NestJS
- Prisma ORM
- PostgreSQL (Neon)
- Passport.js
- JWT Authentication
- BullMQ
- Redis
- Rate Limiting (Throttler)

---

# Solution Architecture

```
Client (Next.js)

        │

        ▼

NestJS REST API

        │

 ┌──────┼─────────┐

 ▼      ▼         ▼

JWT  PostgreSQL  BullMQ

Auth   (Neon)    Redis

        │

        ▼

Business Logic
```

---

# Key Features

- Secure User Registration & Login
- JWT Authentication
- Protected Routes
- Create, Edit & Delete Blogs
- Like / Unlike Blogs
- Comment System
- Background Blog Summary Generation
- Redis Queue Processing
- Rate Limiting
- Dark Mode Support
- Cloud Database (Neon PostgreSQL)
- Production Deployment using Vercel & Render

---

# Project Structure

```
secure-blog-platform/

├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── app/
│   │   ├── components/
│   │   ├── lib/
│   │   └── types/
│
├── backend/
│   ├── prisma/
│   │   ├── migrations/
│   │   └── schema.prisma
│   │
│   ├── src/
│   │   ├── auth/
│   │   ├── blog/
│   │   ├── jobs/
│   │   ├── prisma/
│   │   ├── app.module.ts
│   │   └── main.ts
│   │
│   └── test/
│
├── README.md
└── .gitignore
```

---

# Architecture Decisions

## Modular Backend

NestJS modules separate authentication, blogs, jobs, and database logic, improving maintainability and scalability.

---

## Stateless Authentication

JWT authentication enables scalable and secure user authentication without maintaining server-side sessions.

---

## Prisma ORM

Prisma provides type-safe database access, schema migrations, and improved developer productivity.

---

## Queue Processing

BullMQ with Redis executes asynchronous tasks independently from the request-response lifecycle, improving responsiveness and scalability.

---

## Cloud Database

PostgreSQL hosted on Neon provides a fully managed cloud database with reliable scalability.

---

# Tradeoffs

| Decision | Benefit | Tradeoff |
|----------|----------|----------|
| Monorepo | Easier project management | Slightly complex deployment |
| JWT Authentication | Stateless authentication | Token revocation complexity |
| Redis Queue | Asynchronous processing | Additional infrastructure |
| Neon PostgreSQL | Managed cloud database | External dependency |

---

# Scalability Considerations

## Horizontal Scaling

- Multiple backend instances
- Load balancing
- Shared Redis queue
- Database connection pooling

### Database Scaling

- Read replicas
- Query optimization
- Proper indexing

### Caching

- Redis caching
- Popular blog caching
- TTL-based cache invalidation

### Queue Scaling

- Dedicated BullMQ workers
- Worker concurrency
- Separate queue processing services

---

# Security Enhancements

Current implementation includes:

- JWT Authentication
- Password Hashing
- Protected Routes
- Rate Limiting
- Input Validation

Potential future improvements:

- Refresh Tokens
- HTTP-only Cookies
- Role-Based Access Control
- CSRF Protection

---

# Local Development

## Clone Repository

```bash
git clone <https://github.com/JIVANSH25/enterprise-secure-blog-platform.git>
```

---

## Backend

```bash
cd backend

npm install

npx prisma migrate dev

npm run start:dev
```

Create `.env`

```
DATABASE_URL=

JWT_SECRET=

REDIS_URL=
```

---

## Frontend

```bash
cd frontend

npm install

npm run dev
```

Create `.env.local`

```
NEXT_PUBLIC_API_URL=http://localhost:5000
```

---

# API Overview

## Authentication

```
POST /auth/register

POST /auth/login

GET /auth/me
```

## Public APIs

```
GET /public/feed

GET /public/blogs/:slug
```

## Protected APIs

```
POST /blogs

PATCH /blogs/:id

DELETE /blogs/:id

POST /blogs/:id/like
```

---

# Future Enhancements

- Image Uploads (Cloudinary / Amazon S3)
- Markdown Editor
- Search & Filtering
- Notifications
- Admin Dashboard
- Docker Support
- CI/CD Pipeline
- Microservices Architecture

---

# Skills Demonstrated

- Full Stack Development
- Backend Engineering
- REST API Development
- JWT Authentication
- Secure Application Design
- PostgreSQL
- Prisma ORM
- Redis
- BullMQ
- Next.js
- NestJS
- Cloud Deployment

---

# Project Highlights

This project demonstrates:

- Production-ready full-stack architecture
- Modular backend development
- Secure authentication and authorization
- Cloud-native database integration
- Asynchronous background processing
- Scalable application design
- Modern deployment practices
