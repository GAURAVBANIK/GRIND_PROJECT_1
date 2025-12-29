# Dockerized Node.js + Express Application

This repository contains a simple Node.js application built with Express and containerized using Docker.  
The purpose of this project is to understand the complete flow of running an application locally and then packaging and running it inside a Docker container.

---

## Project Objective

- Build a basic Node.js + Express server
- Understand application dependencies (`package.json`)
- Create an industry-standard Dockerfile
- Build a Docker image
- Run the application inside a container
- Access the application from the host machine

This project focuses on **Docker fundamentals**, not application complexity.

---

## Application Description

The application is a minimal Express server that listens on port `3000` and responds with a simple message when accessed at the root route (`/`).

---

## Application Flow

Client (Browser)
↓
Host Machine (localhost:3000)
↓
Docker Container (port 3000)
↓
Node.js Runtime
↓
Express Application

yaml
Copy code

---

## Tech Stack

- **Node.js** (LTS)
- **Express.js**
- **Docker**
- **Docker Desktop (macOS)**

---

## Project Structure

.
├── Dockerfile
├── .dockerignore
├── index.js
├── package.json
├── package-lock.json

yaml
Copy code

---

## Dockerfile Overview

The Dockerfile is written following common industry practices:

- Uses a Node.js LTS base image
- Installs dependencies inside the image
- Copies application code separately for better caching
- Runs the application using a single foreground process

---

## How to Build and Run

### Build the Docker image
```bash
docker build -t node-image .
Run the container
bash
Copy code
docker run -d -p 3000:3000 node-image
Verify the container
bash
Copy code
docker ps
View application logs
bash
Copy code
docker logs <container_id>
Accessing the Application
Open a browser and visit:

arduino
Copy code
http://localhost:3000
Expected Output
Copy code
Hello, Geeks!
If this output appears, it confirms:

The container is running

The Node.js application started successfully

Port mapping between host and container is working

Key Learnings
Difference between application code and infrastructure code

How Docker builds images layer by layer

Importance of dependency management in containerized apps

How port mapping works in Docker

How to verify container health using logs and status commands

Limitations
Single-container setup

No environment variables

No production optimizations beyond basics

No orchestration (Docker Compose / Kubernetes)

-author : GAURAV BANIK 
