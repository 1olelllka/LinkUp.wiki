# LinkUp! 0.98-BETA

> **LinkUp! 0.98-BETA** is the first feature-complete MVP release of LinkUp!, a distributed social-media platform built around a microservices architecture.
>
> This release introduced the core LinkUp! functionality, including profiles, posts, feeds, stories, chat, notifications, and custom image storage.

> **Status:** Beta / Archived

---

## Table of Contents

- [Release Highlights](#release-highlights)
- [Key Features](#key-features)
- [Running LinkUp!](#running-linkup)
  - [Prerequisites](#prerequisites)
  - [Running the Released Version](#running-the-released-version)
  - [LocalTunnel Configuration](#localtunnel-configuration)
  - [Stopping LinkUp!](#stopping-linkup)
- [Known Issues](#known-issues)
- [Architecture](#architecture)
  - [High-Level Architecture](#high-level-architecture)
  - [Service Overview](#service-overview)
  - [Profile Service](#profile-service)
  - [Posts Service](#posts-service)
  - [Feed Service](#feed-service)
  - [Auth Service](#auth-service)
  - [Chat Service](#chat-service)
  - [Stories Service](#stories-service)
  - [Notification Service](#notification-service)
  - [Image Storage Service](#image-storage-service)
- [Technology Stack](#technology-stack)
- [Related Documentation](#related-documentation)

---

## Release Highlights

LinkUp! `0.98-BETA` represents the **Most Viable Product (MVP)** release and the first feature-complete version of the platform.

Major characteristics of this release include:

- Feature-complete MVP
- Dockerized deployment
- Automated backend startup using Bash scripts
- Full and demo deployment variants
- Microservices-based backend architecture
- Real-time chat and notifications
- Posts, feeds, stories, and user profiles
- Custom image storage using LocalTunnel as a CDN emulator

### Deployment Variants

| Variant | Required Docker RAM | Intended Use |
|---|---:|---|
| **Full Version** | ~5.5 GB | Complete platform |
| **Demo Version** | ~3.4 GB | Demonstration and testing |

### Highlights

- 🏗️ Feature-complete MVP
- 🐳 Fully Dockerized deployment
- ⚡ Automated backend startup
- 📱 React-based frontend
- 💬 Posts, feeds, chat, stories, and notifications
- 🖼️ Custom image storage with LocalTunnel
- 🔧 Microservices architecture designed for scalability and resilience

> **Release scope:** This page documents the architecture and functionality of the `0.98-BETA` release. Later releases, particularly `1.0-STABLE`, contain bug fixes and improvements.

---

## Key Features

- 👤 **User profiles** — User profiles and social interactions
- 📝 **Posts and comments** — Social content and user interactions
- 📰 **Feeds** — Aggregated social content
- 📖 **Stories** — Temporary social-media content
- 💬 **Real-time chat** — Messaging functionality
- 🔔 **Notifications** — User notifications
- 🎨 **Modern frontend** — React, TailwindCSS, and ShadCN
- 🏗️ **Microservices architecture** — Independent backend services
- 🐳 **Dockerized deployment** — Containerized services using Docker Compose
- 🔍 **Search** — Elasticsearch with Neo4j fallback
- 🖼️ **Custom image storage** — LocalTunnel-based CDN emulator

---

# Running LinkUp!

The `0.98-BETA` release is distributed as a pre-built archive and can be run using Docker and Docker Compose.

## Prerequisites

Before running LinkUp!, make sure you have:

- Docker installed
- Docker Compose available through Docker
- Approximately:
  - **5.5 GB RAM** for the full deployment
  - **3.4 GB RAM** for the demo deployment

The first startup may take longer because Docker needs to download the required images and initialize services such as MongoDB, Redis, RabbitMQ, and PostgreSQL.

---

## Running the Released Version

### 1. Download the release

Download the `0.98-BETA` release from the GitHub **Releases** tab.

The frontend archive follows the naming convention:

```text
linkup_0.98-beta_frontend_and_readme.zip
```

Extract the frontend archive:

```bash
unzip linkup_0.98-beta_frontend_and_readme.zip
```

### 2. Extract the backend

From the extracted release directory, run:

```bash
./unzip_backend.sh
```

### 3. Start the backend

Navigate to the backend directory:

```bash
cd backend
```

For the complete deployment:

```bash
./run_full_backend
```

For the demo deployment:

```bash
./run_demo_backend
```

> The first startup may take several minutes while Docker initializes the required infrastructure and services.

### 4. Verify the services

Open Docker Desktop and verify that all required containers are running.

### 5. Start the frontend

From the frontend directory:

```bash
cd ../frontend
docker compose up --build -d
```

The application should then be available at:

```text
http://localhost:5173
```

The frontend is accessible from the local machine.

---

## LocalTunnel Configuration

LinkUp! `0.98-BETA` uses LocalTunnel as a custom CDN emulator for image storage.

### Install Node.js

If Node.js is not already installed:

**macOS:**

```bash
brew install node
```

**Ubuntu/Debian:**

```bash
sudo apt install -y nodejs npm
```

**Windows:**

Install Node.js from the official website:

https://nodejs.org/en/download

### Start LocalTunnel

Run:

```bash
npx localtunnel --port 8888 --subdomain linkup
```

The LocalTunnel process should remain running while using the image-storage functionality.

---

## Stopping LinkUp!

Stop the frontend with:

```bash
cd frontend
docker compose down
```

Backend containers can be stopped and removed using the appropriate Docker Compose commands.

### Script permissions

If a Bash script cannot be executed because of permissions:

```bash
chmod +x <name-of-bash-script>.sh
```

---

# Known Issues

`0.98-BETA` is a feature-complete MVP and therefore still contains known issues that were addressed or improved in later releases.

### Limited responsiveness

The frontend has limited responsiveness on smaller screens.

Some components may not display correctly on mobile or narrow layouts.

### Temporary `500 Error` after startup

A `500 Error` may occur immediately after starting the backend.

#### Cause 1 — Services have not registered yet

Some critical services, such as Profile or Auth, may not have registered with the Gateway yet.

**Solution:** Wait approximately 1–2 minutes and try again.

#### Cause 2 — Critical service health issues

Gateway, Profile, or Auth may not have completed their startup successfully.

**Solution:**

1. Open Docker Desktop.
2. Verify that all required containers are running.
3. Check the logs of the affected service.
4. Restart the affected service if necessary.

### Frontend bugs

Some frontend components may contain visual or functional bugs.

These issues were part of the beta release and were addressed progressively in later development.

### Image loading performance

Images may load slowly because the release uses LocalTunnel as a custom CDN emulator rather than a production CDN.

---

# Architecture

LinkUp! `0.98-BETA` follows a **microservices architecture** in which individual business domains are isolated into independent services.

The architecture was designed with scalability and resilience in mind.

The services communicate primarily through:

- REST
- WebSocket
- RabbitMQ

Service discovery is handled through Eureka.

## High-Level Architecture

The following diagram provides a simplified overview of the LinkUp! backend architecture.

![HighLevelArchitecture](https://github.com/user-attachments/assets/11a380cf-a812-461b-aef4-762f102596f2)

## Service Overview

| Service | Main Responsibility | Main Technology | Notes |
|---|---|---|---|
| **Profile Service** | User profiles and social relationships | Spring Boot, Neo4j | 🛑 Critical |
| **Posts Service** | Posts, comments and social content | Django, MongoDB | — |
| **Feed Service** | Aggregates content into feeds | Spring Boot | ⚠️ Depends on Profile and Posts |
| **Auth Service** | Authentication | Spring Boot, MongoDB, Redis | 🛑 Critical |
| **Chat Service** | Real-time conversations | Spring Boot, WebSocket | — |
| **Stories Service** | Temporary stories | Spring Boot, MongoDB | — |
| **Notification Service** | Notifications | Spring Boot, RabbitMQ | — |
| **Image Storage Service** | Image upload and retrieval | Custom service | Uses LocalTunnel |

---

## Profile Service

> 🛑 **Critical Service**

The Profile Service manages user profiles and social relationships.

![ProfileService](https://github.com/user-attachments/assets/d3b39012-b332-4413-a9f6-4503ffbd5eca)

---

## Posts Service

The Posts Service manages social-media posts and comments.

Unlike most backend services, it is implemented using **Django** rather than Spring Boot.

![PostsService](https://github.com/user-attachments/assets/16075c8b-f6ba-41d1-8b44-f4f96c98d1da)

---

## Feed Service

> ⚠️ **Dependent on Profile and Posts Services**

The Feed Service aggregates content from other services to construct user feeds.

![FeedService](https://github.com/user-attachments/assets/b2d26a72-0a0d-4cc2-80ee-b9a7a99c4664)

---

## Auth Service

> 🛑 **Critical Service**

The Auth Service handles authentication and provides the security layer for the platform.

![AuthService](https://github.com/user-attachments/assets/a2526584-3579-444f-a870-fd7f8425bdc9)

---

## Chat Service

The Chat Service provides real-time messaging functionality.

![ChatService](https://github.com/user-attachments/assets/94935272-0df9-4ac5-9ad1-6d6e8b4a41ac)

---

## Stories Service

The Stories Service manages social-media content.

![StoriesService](https://github.com/user-attachments/assets/7540651d-9f1c-433e-b057-ee08874a579e)

---

## Notification Service

The Notification Service manages user notifications and asynchronous communication through RabbitMQ.

[!NotificationService](https://github.com/user-attachments/assets/a6910e3b-a72f-4205-8a0c-8df51d538585)

---

## Image Storage Service

The Image Storage Service handles image uploads and retrieval.

The `0.98-BETA` deployment uses LocalTunnel as a custom CDN emulator for accessing the image storage service.

![ImageStorageService](https://github.com/user-attachments/assets/08e6f7bb-c8f-4cb8-86aa-bc4d902a8a09)

---

# Technology Stack

| Category | Technologies |
|---|---|
| **Frontend** | React.js, ShadCN, TailwindCSS |
| **Backend** | Spring Boot, Django |
| **Communication** | REST, WebSocket, RabbitMQ |
| **Service Discovery** | Eureka |
| **Databases** | MongoDB, PostgreSQL, Neo4j |
| **Caching** | Redis |
| **Search** | Elasticsearch, Neo4j fallback |
| **Containerization** | Docker, Docker Compose |
| **Image Storage** | Custom storage + LocalTunnel |

---

# Related Documentation

- [LinkUp! Wiki Home](../)
- **LinkUp! v0.98-BETA Documentation** — this page
- [[LinkUp! v1.0 Release Documentation]]
- [[LinkUp! v2.0 Release Documentation]]

> 📌 Update the links above to the corresponding GitHub Wiki pages once their final URLs are established.

---

## Illustrations

Architecture diagrams were created using [Excalidraw](https://excalidraw.com/).
