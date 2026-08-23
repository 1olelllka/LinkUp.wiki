# Project Architecture
 
## Table of Contents
 
- [Release Notes](#release-notes)
- [Technology Stack](#technology-stack)
- [Setup](#setup)
  - [Prerequisites](#prerequisites)
  - [Running locally (via clone)](#running-locally-via-clone)
  - [Running locally (via Releases Tab)](#running-locally-via-releases-tab)
- [Media](#media)
- [Architecture Overview](#architecture-overview)
  - [Core Services](#core-services)
  - [Communication](#communication)
  - [Data Storage](#data-storage)
  - [Overview Diagram](#overview-diagram)
  - [Dependencies Diagram](#dependencies-diagram)
  - [Event-Driven Architecture Diagram](#event-driven-architecture-diagram)
  - [Data Storage Diagram](#data-storage-diagram)
## Release Notes
 
- **Deleted Elasticsearch**: Takes too much memory and was not critical
- **Architecture migration**: From microservices to hybrid of microservices & service-based architecture (SBA)
  - Auth, Chat, Stories, Notification services use the same MongoDB instance and Chat, Stories, Auth and Profile services the same Redis global cache
  - Gateway and Feed use separate Redis databases, however, on the same instance as global cache
- **More independence on MongoDB services**:
  - MongoDB services have read-only access to Profile collection, which can be modified only by Profile Service (write-only)
- **Auth Service optimization**
  - Instead of making RabbitMQ overhead with profile updates from/to Auth Service, I left only email and password for Auth Service, making them immutable — which eliminates the need of updating the data inside of Auth Service via Profile Service
- **More liberal properties on Eureka discovery**
- **Completely changed UI**
  - All of the pages have simple design with beautiful color palette
  - Completely new landing page
- **UX improvements**
  - More modals instead of separate page
  - "Close" buttons on each modal
  - "Are you sure?" on deletes
- **Deployment optimization**
  - Just one `docker compose up` command and the application is up and running
  - All of the services inside of one docker compose up file
  - Added memory limit for each service to hit maximum of `2.5GB` RAM
  - Auth Service has complete `application.yml` file
## Technology Stack
 
| Layer | Technology |
|---|---|
| Frontend | React, TypeScript, Tailwind CSS, shadcn/ui, Zustand |
| Auth Service | Java, Spring Boot (JWT, OAuth) |
| Posts Service, Posts Consumer | Python, Django |
| Feed / Profile / Notification / Chat / Stories / Discovery Service | Java, Spring Boot |
| Communication | REST, Websockets, RabbitMQ |
| Databases | PostgreSQL, MongoDB, Neo4j, Redis |
| Containerization | Docker, Docker Compose |
| CI | GitHub Actions |
 
## Setup
 
### Prerequisites
 
- Docker & Docker Compose
- *(optional)* Python 3 for population script (see below)
- *(optional)* `.env` file with public and secret keys for Google OAuth

### Running locally (via clone)
 
```bash
git clone <repo-url>
cd linkup
docker compose up --build -d
```

### Running locally (via Releases Tab)

1. Download contents of `LinkUp! - 2.0-STABLE Release`
2. Then in terminal

```bash
unzip linkup_2.0-stable_frontend-and-files.zip
chmod +x ./unzip.sh # optional if you encounter permission issues
./unzip.sh # or unzip.cmd if using Windows
docker compose up --build -d
```

<hr>

*Optional*: Set up the `.env` file for Auth Service:
 
```bash
cd backend/auth-service
# Only relevant for clone:
mv .env.example .env # Rename .env.example to .env
```
 
The `.env` file should look like this:
 
```env
OAUTH_GOOGLE_CLIENT_ID=<YOUR_GOOGLE_CLIENT_ID>
OAUTH_GOOGLE_CLIENT_SECRET=<YOUR_CLIENT_SECRET>
OAUTH_GOOGLE_REDIRECT_URI=<YOUR_REDIRECT_URI>
```
 
If you don't set up the `.env` file, Google OAuth will not work, but it won't otherwise change the flow of the application.
 
*Optional*: After a while, you can run the simple Python population script:
 
```bash
cd backend
pip install -r requirements.txt
python3 population_script.py
```

*Optional, but very recommended*: In order to be able to upload photos, you will need localtunnel:

#### Install Node.js

If Node.js is not already installed:

*macOS:*

```bash
brew install node
```

*Ubuntu/Debian:*

```bash
sudo apt install -y nodejs npm
```

*Windows:*

Download Node.js from the official website:

https://nodejs.org/en/download

#### Start LocalTunnel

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

### Stopping LinkUp!

In a LinkUp! folder run:
```bash
docker compose down
```

---
 
> **Note:** The backend's Gateway runs on `http://localhost:8080` and the frontend on `http://localhost:5173`.
 
> **Note:** On startup, the frontend may briefly show a `500` error page — this is expected, as some services need a moment to warm up.
 
## Media

### 1. Landing Page ➡️ Sign Up ➡️ Update Photo ➡️ Search Profile ➡️ Follow Profile ➡️ Update Personal Data ➡️ Delete Profile

https://github.com/user-attachments/assets/205a89b3-d69c-4045-9936-5dde5087a88a

### 2. Search Profile ➡️ Start Chat / Get first notification ➡️ Read notification ➡️ Simple Chatting ➡️ Delete Notifications

https://github.com/user-attachments/assets/2c8473c6-f50a-4b2c-a648-7ebb34b44a52

### 3. Create New Post ➡️ Check Feed ➡️ Create a Comment ➡️ Reply ➡️ Update Post ➡️ Create Story ➡️ View Story Feed ➡️ Update Story

https://github.com/user-attachments/assets/918268ea-9857-4454-bb8e-5bdae3f7b914

## Architecture Overview
 
LinkUp! uses a **hybrid distributed architecture** that combines independently deployable microservices with a shared discovery and messaging layer. The system is designed to separate major functional domains while allowing each component to use the data storage technology best suited to its responsibilities.
 
The client communicates with the backend through the **API Gateway**, which acts as the single entry point to the application. From there, requests are routed to the appropriate service. **API Gateway** is considered to be a critical service.
 
### Core Services
 
The backend consists of several specialized services:
 
- **Auth Service** — authentication and user identity management (considered as critical service)
- **Profile Service** — user profiles and the social graph (considered as critical service)
- **Posts Service** — creation and management of posts
- **Feed Service** — generation and management of user feeds
- **Stories Service** — temporary story content
- **Notification Service** — user notifications
- **Chat Service** — real-time messaging
- **Posts Consumer** — asynchronous processing of post-related events
- **Discovery Service** — service registry that tracks healthy instances of each service
### Communication
 
LinkUp! uses two primary communication patterns:
 
- **Synchronous communication** is used for request/response interactions between the client, API Gateway, and backend services (see the Overview and Dependencies diagrams below for the full synchronous call graph).
- **Asynchronous communication** is handled through **RabbitMQ**, allowing services to publish and consume events without requiring the producer and consumer to be directly coupled (see the Event-Driven Architecture diagram below for the full set of events and their consumers).
For example, the **Posts Service** can publish an event that is later processed by the **Posts Consumer**, allowing additional operations to be performed asynchronously.
 
Alongside these, services register with **Discovery Service** on startup and periodically report their health via heartbeat checks, so the Gateway and other services always route to a healthy instance.
 
### Data Storage
 
Different services use different persistence technologies depending on their requirements:
 
- **PostgreSQL** — relational data, primarily for posts and feed-related data
- **MongoDB** — document-oriented data such as authentication, profiles, notifications, chat, and stories
- **Neo4j** — social graph relationships between users
- **Redis** — caching and specialized data stores, including the global cache, feed data, and API Gateway state
- **Image Storage** — dedicated storage for uploaded media
This approach follows a **polyglot persistence** model rather than forcing every service to use the same database technology.
 
### Overview Diagram
 
The following diagram provides an overview of the main services, communication patterns, and data stores used by LinkUp!:
 
![LinkUpArchitectureOverview](https://github.com/user-attachments/assets/fa8beec9-68f7-49f5-89d4-e53b3c29ca31)
 
> **Note:** The architecture shown represents the overall system design and may not reflect every implementation detail of the current `v2.0` release.
 
### Dependencies Diagram
 
![LinkUpDependencies](https://github.com/user-attachments/assets/901709ec-f55b-4645-b8f6-adbda632ccf4)
 
### Event-Driven Architecture Diagram
 
![LinkUpEDA](https://github.com/user-attachments/assets/1d28b209-8e46-499d-bdd8-b2c7a15f7492)
 
### Data Storage Diagram
 
![LinkUpDBOverview](https://github.com/user-attachments/assets/d8006105-664c-4775-b62d-eeff1df720a5)
 
#### Brief explanation
 
| Service | Data store(s) | Notes |
|---|---|---|
| Auth Service | MongoDB, Global Redis Cache | |
| Posts Service | PostgreSQL, MongoDB, Global Redis Cache | MongoDB profile collection read-only |
| Posts Consumer | PostgreSQL | Writes from consumed events |
| Feed Service | Feed Redis DB | Dedicated, not shared |
| Profile Service | Neo4j, MongoDB, Global Redis Cache | Neo4j for the social graph, MongoDB profile collection write-only |
| Notification Service | MongoDB | Main DB, profile collection is read-only |
| Chat Service | MongoDB | Main DB, profile collection is read-only |
| Stories Service | MongoDB, Global Redis Cache | MongoDB is main DB, profile collection is read-only |
| API Gateway | Gateway Redis DB | Dedicated, rate limiting/session |
| Image Storage | Local Directory | Serves as CDN |
| Discovery Service | None | |
