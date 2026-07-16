# Docker Projects Repository

This repository contains two small example projects that demonstrate how to containerize web applications with Docker and Docker Compose.

## What this repository is about

The goal of this repo is to show:

- how to package frontend and backend applications in containers
- how to run multiple services together with Docker Compose
- how to expose ports, manage environment variables, and check service health
- how Docker can simplify local development and deployment

## Projects included

### 1. Expense Tracker Assignment
A full-stack expense tracking application with:

- React + TypeScript frontend
- Node.js + Express backend
- MongoDB-based data storage
- Authentication and expense management features

This project is containerized with:

- a backend Dockerfile
- a frontend Dockerfile
- a Docker Compose file that runs both services together

### 2. Gallery Project
A simple React + Vite gallery app that is also containerized for easy local run and testing.

---

## Prerequisites

Before running the projects, make sure you have the following installed:

- Docker Desktop
- Docker Compose
- Git

---

## Running the Expense Tracker Assignment

Navigate to the project folder:

```bash
cd Expense_Tracker_Assignment
```

Build and start the containers:

```bash
docker compose up --build
```

Open the application in your browser:

- Frontend: http://localhost:1000
- Backend: http://localhost:5000

To stop the services:

```bash
docker compose down
```

---

## Running the Gallery Project

Navigate to the project folder:

```bash
cd Gallery-Project
```

Build and start the container:

```bash
docker compose up --build
```

Open the app at:

```bash
http://localhost:1000
```

To stop the container:

```bash
docker compose down
```

---

## Common Docker Commands

Build images:

```bash
docker compose build
```

Start containers:

```bash
docker compose up
```

Start containers in detached mode:

```bash
docker compose up -d
```

View running containers:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs -f
```

Stop and remove containers:

```bash
docker compose down
```

---

## Steps for Dockerizing a Project

Here is the general process used in this repository:

1. Create a Dockerfile for the application.
2. Define the base image, working directory, dependencies, and startup command.
3. Expose the required port(s).
4. Use environment variables for configuration.
5. Create a docker-compose.yml file if multiple services are involved.
6. Build and run the containers using Docker Compose.
7. Test the application and adjust ports, health checks, or environment settings as needed.

Example structure:

```dockerfile
FROM node:18
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "run", "dev"]
```

---

## Repository Structure

```text
.
├── Expense_Tracker_Assignment/
│   ├── backend/
│   ├── frontend/
│   ├── docker-compose.yml
│   └── README.md
├── Gallery-Project/
│   ├── src/
│   ├── docker-compose.yaml
│   └── Dockerfile
└── README.md
```

---

## Notes

These projects are good examples for learning:

- containerization basics
- multi-container orchestration
- Docker Compose usage
- local development with Docker

If you want, you can extend this repo further by adding:

- Docker volumes for persistent storage
- production-ready Dockerfiles
- Nginx for frontend hosting
- database containers such as MongoDB or PostgreSQL
