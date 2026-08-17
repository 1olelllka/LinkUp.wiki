> **LinkUp! 1.0-STABLE** is the first stable release of LinkUp!, a distributed social-media platform built around a microservices architecture.  
> This release focuses on providing a complete, containerized social-media experience with authentication, profiles, posts, feeds, stories, real-time chat, notifications, and image storage.

> **Status:** Stable release

---

## Table of Contents

- [Release Highlights](#release-highlights)
- [Key Features](#key-features)
- [Running LinkUp!](#running-linkup)
  - [Prerequisites](#prerequisites)
  - [Running a Released Version](#running-a-released-version)
  - [Running from Source](#running-from-source)
  - [LocalTunnel Configuration](#localtunnel-configuration)
  - [Stopping LinkUp!](#stopping-linkup)
- [Demo Videos](#demo-videos)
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
- [Known Limitations](#known-limitations)
- [Related Documentation](#related-documentation)

---

## Release Highlights

LinkUp! 1.0-STABLE is the first stable release following `0.98-BETA`.

Major changes in this release include:

- First stable release with critical bugs from `0.98-BETA` addressed
- Improved Docker Compose configuration with environment-based configuration
- Secrets and environment-specific values are handled through `.env` files
- Added automated backend startup scripts
- Added Windows `.cmd` equivalents for the main management scripts
- Fixed chat service last-message handling
- Improved circuit-breaker behavior when dependent services are unavailable
- Improved user experience when services temporarily become unavailable
- Various frontend cosmetic and usability fixes
- Various bug fixes across backend services

### Release Highlights

- 🔐 Configurable and safer local deployment using `.env`
- 🐳 Fully containerized backend and frontend
- ⚡ One-step backend startup scripts
- 🪟 Windows startup and shutdown scripts
- 🛡️ Improved resilience when services become unavailable

> **Documentation scope:** The architecture and technology stack documented on this page describe **LinkUp! 1.0-STABLE**. Later development may differ from this release.

---

## Key Features

- 📱 **Real-time communication** — Chat and notifications using WebSocket
- 👤 **User profiles** — Profiles, social interactions, and profile search
- 📝 **Posts and comments** — Create and interact with social content
- 📰 **Personalized feed** — Aggregated content from the platform
- 📖 **Stories** — Temporary social-media content
- 🔔 **Notifications** — Real-time user notifications
- 🎨 **Responsive UI** — React-based interface using TailwindCSS and ShadCN
- 🏗️ **Microservices architecture** — Independent services for individual domains
- 🔍 **Advanced search** — Elasticsearch with Neo4j fallback
- 🔐 **OAuth2 authentication** — Google OAuth2 integration
- 🐳 **Dockerized deployment** — Services can be started using Docker Compose
- 💾 **Multiple databases** — MongoDB, PostgreSQL, Neo4j, and Redis

---

# Running LinkUp!

LinkUp! can be run either from a **released archive** or directly from the **GitHub repository**.

## Prerequisites

Before running LinkUp!, make sure you have:

- [Docker](https://www.docker.com/) installed
- Docker Compose available through Docker
- Approximately:
  - **5.5 GB RAM** for the full deployment
  - **3.4 GB RAM** for the demo deployment

The first startup may take longer because Docker needs to download the required images and initialize services such as MongoDB, Redis, RabbitMQ, and PostgreSQL.

---

## Running a Released Version

Released versions are distributed as archives available through the GitHub **Releases** tab.

### 1. Download the release

Download the required release archives. Frontend archives follow the naming convention:

```text
linkup_<version>_frontend_and_readme.zip
```

Create a directory for the release and extract the frontend archive:

```bash
unzip linkup_<version>_frontend_and_readme.zip
```

### 2. Extract the backend

From the extracted release directory, run:

```bash
./unzip_backend.sh
```

On Windows, use:

```text
unzip_backend.cmd
```

Windows `.cmd` scripts are available starting with `1.0-STABLE`.

### 3. Start the backend

Navigate to the backend directory:

```bash
cd backend
```

For the complete deployment:

```bash
./run_full_backend.sh
```

For the demo deployment:

```bash
./run_demo_backend.sh
```

On Windows, use the corresponding `.cmd` files.

### 4. Verify the services

Open Docker Desktop and verify that the required containers are running.

The first startup may take several minutes while services initialize and register with the service discovery server.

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

## Running from Source

This option is intended primarily for development, experimentation, or modifying LinkUp!.

### 1. Clone the repository

```bash
git clone https://github.com/1olelllka/LinkUp.git
cd LinkUp
```

Stable updates are maintained on the `main` branch.

### 2. Configure the Auth Service

The Auth Service requires an `application.properties` file containing the Google OAuth2 credentials.

Create the file in the Auth Service and configure it as follows:

```properties
server.port=8010
spring.application.name=auth-service

eureka.client.serviceUrl.defaultZone=${EUREKA_URI:http://localhost:8761/eureka}
eureka.client.fetchRegistry=true
eureka.client.registerWithEureka=true
eureka.instance.preferIpAddress=true
eureka.instance.metadata-map.version=v0.8
eureka.instance.metadata-map.region=eu-central

management.endpoint.health.show-details=always
management.endpoints.web.exposure.include=health, info
management.endpoints.web.base-path=/auth/actuator
management.endpoints.path-mapping.health=/health

spring.data.redis.host=${REDIS_HOST:localhost}
spring.data.redis.port=${REDIS_PORT:6375}

spring.data.mongodb.uri=${MONGO_URI:mongodb://admin:admin@localhost:27014/auth?authSource=admin}
spring.data.mongodb.uuid-representation=standard

spring.rabbitmq.host=${RABBIT_HOST:localhost}
spring.rabbitmq.port=${RABBIT_PORT:5672}
spring.rabbitmq.username=${RABBIT_USERNAME:myuser}
spring.rabbitmq.password=${RABBIT_PASSWORD:secret}

spring.cloud.compatibility-verifier.enabled=false

spring.security.oauth2.client.registration.google.client-id=<your-google-client-id>
spring.security.oauth2.client.registration.google.client-secret=<your-google-client-secret>
spring.security.oauth2.client.registration.google.redirect-uri=http://localhost:8010/login/oauth2/code/google

springdoc.api-docs.path=/auth/v3/api-docs
springdoc.swagger-ui.path=/auth/swagger-ui.html
```

Replace:

```text
<your-google-client-id>
<your-google-client-secret>
```

with your own Google OAuth2 credentials.

> ⚠️ **Security:** Never commit OAuth2 client secrets or other credentials to the repository.

### 3. Start the backend

Follow the backend startup procedure described in [Running a Released Version](#running-a-released-version), starting from step 3.

---

## Environment Configuration

Each service contains an `.env.example` file where applicable.

To customize environment variables:

1. Copy the appropriate `.env.example` file.
2. Rename the copy to `.env`.
3. Modify the required values.
4. Start the services normally.

For example:

```bash
cp .env.example .env
```

> ⚠️ Changing environment variables may affect multiple services because some configuration values are shared between containers. The default values are intended for the provided demo configuration.

---

## LocalTunnel Configuration

LinkUp! 1.0-STABLE uses LocalTunnel as a custom CDN-like emulator for image storage.

LocalTunnel is required if you want to reproduce the image-storage setup used in the provided demonstration.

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

Download Node.js from the official website:

https://nodejs.org/en/download

### Start LocalTunnel

Run:

```bash
npx localtunnel --port 8888 --subdomain linkup
```

In another terminal, retrieve the LocalTunnel password:

```bash
curl https://loca.lt/mytunnelpassword
```

The returned value should resemble an IPv4 address.

Open:

```text
https://linkup.loca.lt
```

and enter the retrieved password.

---

## Stopping LinkUp!

### Stop the backend

From the `backend` directory:

```bash
./close_backend.sh
```

On Windows:

```text
close_backend.cmd
```

### Stop the frontend

From the `frontend` directory:

```bash
docker compose down
```

### Script permissions

If a Bash script cannot be executed because of permissions:

```bash
chmod +x <name-of-bash-script>.sh
```

---

# Demo Videos

The following videos demonstrate the main functionality of LinkUp! 1.0-STABLE.

### 1️⃣ Authentication, Profile & Social Interaction

**Duration:** 1:55

https://github.com/user-attachments/assets/2c9d0faa-18e9-47ba-99a6-770cb0283379

### 2️⃣ Chatting and Notifications

**Duration:** 1:22

https://github.com/user-attachments/assets/f0d78e68-894c-4f9d-b71f-957dd89678d7

### 3️⃣ Managing Posts, Comments and Stories

**Duration:** 2:46

https://github.com/user-attachments/assets/58948843-c291-4961-b9ac-573885fa932e

### Image Loading

> ⚠️ Images in the demonstration may load slowly because the demo uses LocalTunnel together with custom S3-like storage without a production CDN.
>
> In a production deployment, a dedicated object-storage and CDN solution such as AWS S3 + CloudFront would significantly improve image delivery performance.

---

# Architecture

LinkUp! 1.0-STABLE follows a **microservices architecture** in which individual business domains are isolated into independent services.

The services communicate using a combination of:

- REST
- WebSocket
- RabbitMQ
- Eureka service discovery

Each service is independently containerized and can have its own database or supporting infrastructure.

## High-Level Architecture

The following diagram provides a simplified overview of the complete LinkUp! backend architecture.

![HighLevelArchitecture](https://github.com/user-attachments/assets/11a380cf-a812-461b-aef4-762f102596f2)

## Service Overview

| Service | Main Responsibility | Main Technology | Notes |
|---|---|---|---|
| **Profile Service** | User profiles, relationships and profile search | Spring Boot, Neo4j | 🛑 Critical |
| **Posts Service** | Posts, comments and social content | Django, MongoDB | - |
| **Feed Service** | Aggregates content into user feeds | Spring Boot, Redis | ⚠️ Dependent |
| **Auth Service** | Authentication and OAuth2 | Spring Boot, MongoDB, Redis | 🛑 Critical |
| **Chat Service** | Real-time conversations and messages | Spring Boot, MongoDB, WebSocket | - |
| **Stories Service** | Temporary stories | Spring Boot, MongoDB | - |
| **Notification Service** | User notifications | Spring Boot, MongoDB, RabbitMQ | - |
| **Image Storage Service** | Image upload and retrieval | Custom service, object storage | - |

---

## Profile Service

> 🛑 **Critical Service**

The Profile Service manages user profiles and social relationships.

![ProfileService](https://github.com/user-attachments/assets/d3b39012-b332-4413-a9f6-4503ffbd5eca)

---

## Posts Service

The Posts Service is responsible for social-media content such as posts and comments.

Unlike most backend services, it is implemented using **Django** rather than Spring Boot.

![PostsService](https://github.com/user-attachments/assets/16075c8b-f6ba-41d1-8b44-f4f96c98d1da)

---

## Feed Service

> ⚠️ **Dependent on Profile and Posts Services**

The Feed Service aggregates content from other services to construct personalized user feeds.

![FeedService](https://github.com/user-attachments/assets/b2d26a72-0a0d-4cc2-80ee-b9a7a99c4664)

---

## Auth Service

> 🛑 **Critical Service**

The Auth Service handles user authentication and OAuth2 integration.

![AuthService](https://github.com/user-attachments/assets/a2526584-3579-444f-a870-fd7f8425bdc9)

---

## Chat Service

The Chat Service provides real-time messaging functionality using WebSocket-based communication.

![ChatService](https://github.com/user-attachments/assets/94935272-0df9-4ac5-9ad1-6d6e8b4a41ac)

---

## Stories Service

The Stories Service manages social-media content.

![StoriesService](https://github.com/user-attachments/assets/ebc0c87f-5579-4436-a01b-413a6f023eb5)

---

## Notification Service

The Notification Service manages notifications and their asynchronous delivery through the platform's messaging infrastructure.

![NotificationService](https://github.com/user-attachments/assets/a6910e3b-a72f-4205-8a0c-8df51d538585)

---

## Image Storage Service

The Image Storage Service handles image uploads and retrieval for user-generated content.

![ImageStorageService](https://github.com/user-attachments/assets/08e6f7bb-bc8f-4cb8-86aa-bc4d902a8a09)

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
| **Authentication** | Google OAuth2 |
| **Containerization** | Docker, Docker Compose |
| **Image Storage** | Custom S3-like storage |
| **Resilience** | Resilience4j |

---

# Known Limitations

LinkUp! 1.0-STABLE is a university project and is not intended to be considered a production-ready social-media platform.

Known limitations include:

- 📱 Limited responsiveness on smaller screens
- 🐳 Full deployment requires approximately **5.5 GB RAM**
- ⏳ Initial startup may take several minutes
- 🔌 Services may require additional time to register with Eureka
- ⚠️ A `500 Error` may temporarily occur immediately after startup
- 🖼️ Image loading can be slow when using LocalTunnel
- 🌐 The provided LocalTunnel setup is intended for demonstration purposes
- 🔧 The project is currently under **limited maintenance**

### Temporary `500 Error` After Startup

A `500 Error` may occur immediately after starting the backend.

Possible causes include:

**Cause 1 — Services have not registered yet**

Critical services such as Profile or Auth may not yet be registered with the Gateway.

**Solution:** Wait approximately 1–2 minutes and try again.

**Cause 2 — A critical service has a health issue**

Gateway, Profile, or Auth may not have completed their startup successfully.

**Solution:**

1. Check Docker Desktop.
2. Verify that all required containers are running.
3. Inspect the affected service logs.
4. Restart the affected service if necessary.

---

# Related Documentation

- [LinkUp! Wiki Home](../)
- [[LinkUp! v0.98 Release Documentation]]
- **LinkUp! v1.0-STABLE Documentation** — this page
- [[LinkUp! v2.0 Release Documentation]]

> 📌 Links above should be updated to the corresponding GitHub Wiki pages once their final URLs are established.

---

## Illustrations

Architecture diagrams were created using [Excalidraw](https://excalidraw.com/).
