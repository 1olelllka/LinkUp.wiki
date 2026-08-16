# Project Architecture
 
## Architecture Overview
 
LinkUp! uses a **hybrid distributed architecture** that combines independently deployable microservices with a shared discovery and messaging layer. The system is designed to separate major functional domains while allowing each component to use the data storage technology best suited to its responsibilities.
 
The client communicates with the backend through the **API Gateway**, which acts as the single entry point to the application. From there, requests are routed to the appropriate service.
 
### Core Services
 
The backend consists of several specialized services:
 
- **Auth Service** — authentication and user identity management
- **Profile Service** — user profiles and the social graph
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
 
<img width="1200" height="800" alt="LinkUp! Architecture Overview" src="https://github.com/user-attachments/assets/fa8beec9-68f7-49f5-89d4-e53b3c29ca31" />

> **Note:** The architecture shown represents the overall system design and may not reflect every implementation detail of the current `v2.0` release.
 
### Dependencies Diagram
 
<img width="1200" height="600" alt="LinkUp! Dependencies" src="https://github.com/user-attachments/assets/901709ec-f55b-4645-b8f6-adbda632ccf4" />

### Event-Driven Architecture Diagram
 
<img width="1200" height="800" alt="LinkUp! EDA" src="https://github.com/user-attachments/assets/1d28b209-8e46-499d-bdd8-b2c7a15f7492" />

### Data Storage Diagram
 
<img width="1000" height="1000" alt="DB Overview" src="https://github.com/user-attachments/assets/d8006105-664c-4775-b62d-eeff1df720a5" />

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
