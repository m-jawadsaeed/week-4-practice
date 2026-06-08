# DAYS 4–5 · DOCKER + DEPLOYMENT

# Introduction

After building a backend application, the next challenge is:

"How do I run this application consistently everywhere?"

Common problems:

- Works on my laptop but not on the server
- Different Node.js versions
- Missing dependencies
- Database configuration differences
- Environment variable issues

Docker solves these problems.

This guide covers:

1. Docker Fundamentals
2. Images and Containers
3. Dockerfiles
4. Multi-Stage Builds
5. Docker Compose
6. Full PERN Stack Setup
7. Environment Management
8. Docker Secrets
9. Railway Deployment
10. Render Deployment
11. Health Checks
12. Persistent Volumes

---

# PART 1: WHAT IS DOCKER?

## Traditional Deployment Problem

Imagine:

Developer A

Node.js v20

Developer B

Node.js v18

Production

Node.js v22

Application behaves differently.

This causes bugs.

---

## What is Docker?

Docker is a platform that packages an application and everything it needs into a container.

Container includes:

- Application code
- Runtime
- Dependencies
- Configuration

Result:

Runs the same everywhere.

---

## Real-Life Analogy

Think of a shipping container.

No matter:

- Ship
- Truck
- Train

The container works everywhere.

Docker containers work similarly.

---

# Docker Terminology

You must understand:

1. Image
2. Container
3. Layer
4. Registry

---

# What is a Docker Image?

Image = Blueprint

Contains:

- Application code
- Dependencies
- Runtime instructions

Image is NOT running.

Example:

```text
node:22
```

is a Docker image.

---

# What is a Container?

Container = Running instance of an image.

Analogy:

Blueprint = Image

Actual House = Container

---

Example:

```bash
docker run nginx
```

Creates container from nginx image.

---

# What are Layers?

Docker images are built in layers.

Example:

```dockerfile
FROM node:22

COPY package.json .

RUN npm install

COPY . .
```

Each instruction creates a layer.

Benefits:

- Faster builds
- Layer caching
- Smaller updates

---

# Docker Registry

Registry stores images.

Examples:

- Docker Hub
- GitHub Container Registry
- AWS ECR

---

# Pulling Images

```bash
docker pull postgres
```

Downloads image.

---

# Running Containers

```bash
docker run postgres
```

Starts container.

---

# Listing Containers

```bash
docker ps
```

Running containers.

---

# Stopping Containers

```bash
docker stop container-id
```

---

# Removing Containers

```bash
docker rm container-id
```

---

# PART 2: DOCKERFILE

## What is a Dockerfile?

A Dockerfile contains instructions for building an image.

Example:

```dockerfile
FROM node:22

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 5000

CMD ["npm", "start"]
```

---

# Essential Dockerfile Instructions

## FROM

Defines base image.

```dockerfile
FROM node:22
```

---

## WORKDIR

Sets working directory.

```dockerfile
WORKDIR /app
```

---

## COPY

Copies files.

```dockerfile
COPY . .
```

---

## RUN

Executes commands during build.

```dockerfile
RUN npm install
```

---

## EXPOSE

Documents application port.

```dockerfile
EXPOSE 5000
```

---

## CMD

Default startup command.

```dockerfile
CMD ["npm", "start"]
```

---

# Building an Image

```bash
docker build -t my-app .
```

---

# Running the Image

```bash
docker run -p 5000:5000 my-app
```

---

# PART 3: MULTI-STAGE BUILDS

## Why Multi-Stage Builds?

Problem:

Development tools increase image size.

Example:

- TypeScript compiler
- ESLint
- Testing libraries

These are not needed in production.

---

# Single-Stage Build Problem

Final image contains:

- Source code
- Build tools
- Test libraries
- Dev dependencies

Large image.

---

# Multi-Stage Build Solution

Use:

Build Stage

and

Runtime Stage

---

# Example

```dockerfile
FROM node:22 AS builder

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build
```

---

Runtime Stage

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY --from=builder /app/dist ./dist

COPY package*.json ./

RUN npm install --omit=dev

CMD ["node", "dist/index.js"]
```

---

# Benefits

Smaller image

Faster deployment

Improved security

No devDependencies shipped

Less memory usage

---

# Why Not Ship devDependencies?

Examples:

- Jest
- ESLint
- TypeScript

Production does not need them.

Removing them:

- Saves space
- Reduces attack surface

---

# PART 4: DOCKER COMPOSE

## Problem

Application contains:

Frontend

Backend

Database

Redis

Need multiple containers.

---

# Docker Compose

Docker Compose manages multiple containers together.

One command:

```bash
docker compose up
```

Everything starts.

---

# PERN Stack

P = PostgreSQL

E = Express

R = React

N = Node.js

---

# Full Architecture

Frontend

↓

Backend

↓

Postgres

↓

Redis

---

# Example docker-compose.yml

```yaml
services:

  postgres:
    image: postgres:17

  redis:
    image: redis:7

  backend:
    build: ./backend

  frontend:
    build: ./frontend
```

---

# PostgreSQL Service

```yaml
postgres:
  image: postgres
  environment:
    POSTGRES_DB: appdb
```

---

# Redis Service

```yaml
redis:
  image: redis
```

---

# Backend Service

```yaml
backend:
  build: ./backend
  depends_on:
    - postgres
    - redis
```

---

# Frontend Service

```yaml
frontend:
  build: ./frontend
```

---

# Start Everything

```bash
docker compose up
```

---

# Run in Background

```bash
docker compose up -d
```

---

# Stop Everything

```bash
docker compose down
```

---

# PART 5: ENVIRONMENT MANAGEMENT

## What Are Environment Variables?

Configuration values stored outside code.

Examples:

```env
PORT=5000
DATABASE_URL=...
JWT_SECRET=...
```

---

# Why Use Environment Variables?

Avoid hardcoding:

```javascript
const password =
"123456";
```

Bad practice.

---

Use:

```javascript
process.env.JWT_SECRET
```

---

# .env Files

Example:

```env
PORT=5000

DATABASE_URL=postgres://...

JWT_SECRET=secret
```

---

# Loading Variables

```javascript
require("dotenv").config();
```

---

# Never Commit Credentials

Do NOT commit:

```env
DATABASE_PASSWORD=...
AWS_SECRET_KEY=...
JWT_SECRET=...
```

---

# Use .gitignore

```text
.env
```

---

# Docker Environment Variables

```yaml
environment:
  PORT: 5000
```

---

# Environment Files

```yaml
env_file:
  - .env
```

---

# Docker Secrets

## Why Secrets?

Sensitive information should be protected.

Examples:

- API keys
- Database passwords
- AWS credentials

---

## Docker Secret Concept

Application reads secret from protected location instead of code.

Example:

```text
/run/secrets/db_password
```

---

# PART 6: PERSISTENT VOLUMES

## Problem

Container deleted.

Database data lost.

Bad.

---

# Solution

Volumes.

Volumes survive container removal.

---

# Example

```yaml
volumes:
  postgres-data:
```

---

Attach Volume

```yaml
postgres:
  volumes:
    - postgres-data:/var/lib/postgresql/data
```

---

# Benefit

Container removed

↓

Volume remains

↓

Data preserved

---

# PART 7: DEPLOY TO RAILWAY

## What is Railway?

Cloud platform for deploying applications quickly.

Good for:

- Startups
- Side projects
- MVPs

---

# Deployment Steps

1. Push code to GitHub

2. Connect repository

3. Configure variables

4. Deploy

---

# Environment Variables

Railway dashboard:

```text
DATABASE_URL
JWT_SECRET
REDIS_URL
```

Configured there.

Not inside code.

---

# Railway Databases

Supports:

- PostgreSQL
- Redis

Managed automatically.

---

# Persistent Storage

Use Railway volumes when application requires stored files.

---

# Health Checks

Health check determines:

"Is application healthy?"

Example endpoint:

```javascript
GET /health
```

Returns:

```json
{
  "status": "ok"
}
```

---

Railway periodically checks endpoint.

If unhealthy:

Restart application.

---

# PART 8: DEPLOY TO RENDER

## What is Render?

Cloud deployment platform.

Similar to Railway.

Supports:

- Web services
- Databases
- Cron jobs
- Redis

---

# Deployment Flow

Push GitHub repository

↓

Connect Render

↓

Configure variables

↓

Deploy

---

# Environment Variables

Configured inside Render dashboard.

Examples:

```text
DATABASE_URL
JWT_SECRET
PORT
```

---

# Persistent Disks

Attach disk for:

- Uploads
- Backups
- Local storage

---

# Render Health Checks

Example:

```text
/health
```

Render checks service health automatically.

---

# Production Deployment Checklist

Before deployment:

✓ Environment variables configured

✓ Secrets protected

✓ Database connected

✓ Health endpoint exists

✓ Volumes configured

✓ Logging enabled

✓ Docker image optimized

✓ devDependencies removed

✓ Backups configured

---

# Example Production Flow

Developer pushes code

↓

GitHub

↓

Railway / Render

↓

Docker Build

↓

Container Starts

↓

Health Check Passes

↓

Traffic Sent To Application

---

# Best Practices Summary

Docker

- Use containers everywhere
- Keep images small

Dockerfile

- Use minimal base images
- Cache dependencies

Multi-Stage Builds

- Separate build/runtime stages
- Remove devDependencies

Docker Compose

- Manage complete stack
- One-command startup

Environment Variables

- Never hardcode secrets
- Use .env files locally

Docker Secrets

- Store sensitive values securely

Volumes

- Persist important data

Railway/Render

- Use environment variables
- Configure health checks
- Enable persistent storage

---

# Quick Revision

Docker Image
- Blueprint for containers

Container
- Running image

Layer
- Cached image component

Dockerfile
- Instructions to build image

Multi-Stage Build
- Separate build and runtime environments

Docker Compose
- Manage multiple services together

.env
- Stores configuration values

Docker Secrets
- Secure secret storage

Volume
- Persistent data storage

Railway
- Cloud deployment platform

Render
- Cloud deployment platform

Health Check
- Verifies application status

These concepts form the foundation of modern backend deployment workflows used by startups, SaaS products, enterprise applications, microservices, and cloud-native systems.
