# FitSphere — AI-Powered Fitness Recommendation System Using Microservices

## Overview
FitSphere is a Java/Spring Boot microservices system for fitness tracking and AI-powered recommendations. It follows a cloud‑native architecture with service discovery (Eureka), centralized configuration (Spring Cloud Config Server), an API Gateway, and domain microservices for users, activity tracking, and AI recommendations.

Services communicate via REST and RabbitMQ, store data in MySQL and MongoDB, and are fronted by a Spring Cloud Gateway that also integrates with an OAuth2/JWT provider (e.g., Keycloak) for resource server validation.

## Tech Stack
- Language: Java 17
- Build: Maven (per-module Maven Wrapper provided: `mvnw`/`mvnw.cmd`)
- Frameworks:
  - Spring Boot 3.5.14
  - Spring Cloud 2025.0.2
  - Spring Cloud Netflix Eureka (Server + Clients)
  - Spring Cloud Config (Server + Clients)
  - Spring Cloud Gateway
  - Spring Web / WebFlux
  - Spring Data JPA (user-service)
  - Spring Data MongoDB (activity-service, ai-service)
  - Spring AMQP / RabbitMQ
  - Spring Security OAuth2 Resource Server (API Gateway)
- Datastores & Infra: MySQL, MongoDB, RabbitMQ, Keycloak (or compatible OIDC provider)

## Services 
- eureka (Eureka Server)
- configserver (Spring Cloud Config Server)
- gateway (API Gateway)
  - Routes (from Config Server `api-gateway.yml`):
    - `/api/users/**` → `USER-SERVICE`
    - `/api/activities/**` → `ACTIVITY-SERVICE`
    - `/api/recommendations/**` → `AI-SERVICE`
  - JWT JWK Set 
- userService (`user-service`)
  - MySQL
- activityService (`activity-service`)
  - MongoDB
  - RabbitMQ exchange/queue/routing: `fitness.exchange` / `activity.queue` / `activity.tracking`
- aiService (`ai-service`)
  - MongoDB
  - RabbitMQ exchange/queue/routing: `fitness.exchange` / `activity.queue` / `activity.tracking`
  - External AI (Gemini): `GEMINI_API_URL`, `GEMINI_API_KEY`

All client services register with Eureka and fetch configuration from Config Server (native profile, loading from classpath under `configserver/src/main/resources/config`).

## Requirements
- JDK 17+
- Maven 3.9+ (optional; each module ships `mvnw`/`mvnw.cmd`)
- Databases & Infra locally available:
  - MySQL 8+ (user-service database `fitness_user_db`)
  - MongoDB 6+
  - RabbitMQ 3.12+
  - Keycloak 22+ (or any OIDC provider exposing a JWK Set URL)

## Environment Variables
Define these before running services that need them:
- `MYSQL_DB_PASSWORD` — MySQL password for `user` used by `user-service`.
- `GEMINI_API_URL` — Base URL of the Gemini API used by `ai-service`.
- `GEMINI_API_KEY` — API key/token for the Gemini API used by `ai-service`.

Optional (depending on your OAuth2 provider setup):
- `JWK_SET_URI` — If you externalize the API Gateway JWK set instead of using the default in config, you can bind it to `spring.security.oauth2.resourceserver.jwt.jwk-set-uri`.

## Setup
1. Start infra components locally:
   - MySQL: create database `fitness_user_db` and user/password matching configuration (default user is `root`, set `MYSQL_DB_PASSWORD`).
   - MongoDB: ensure default instance at `localhost:27017` is running.
   - RabbitMQ: ensure broker at `localhost:5672` is running.
   - Keycloak (recommended): run at `http://localhost:8181` and configure the realm `fitsphere-oauth2` (or adjust the JWK Set URL in Config Server config).

2. Build services (optional, for packaging JARs):
   - Run per module (example for Windows PowerShell / CMD):
     - `eureka\mvnw.cmd clean package`
     - `configserver\mvnw.cmd clean package`
     - `userService\mvnw.cmd clean package`
     - `activityService\mvnw.cmd clean package`
     - `aiService\mvnw.cmd clean package`
     - `gateway\mvnw.cmd clean package`

## Running (recommended order)
Services are independent Maven projects. Run each from its own directory. On Windows, prefer `mvnw.cmd`; on macOS/Linux, use `./mvnw`.

1) Eureka Server
- Path: `eureka/`
- Command (dev):
  - Windows: `eureka\mvnw.cmd spring-boot:run`
  - macOS/Linux: `./mvnw spring-boot:run`
- URL: http://localhost:8761

2) Config Server
- Path: `configserver/`
- Command:
  - Windows: `configserver\mvnw.cmd spring-boot:run`
- URL: http://localhost:8888

3) Domain services (in any order after 1 & 2)
- user-service
  - Path: `userService/`
  - Command: `userService\mvnw.cmd spring-boot:run`
  - Expects: MySQL running, `MYSQL_DB_PASSWORD` set.
- activity-service
  - Path: `activityService/`
  - Command: `activityService\mvnw.cmd spring-boot:run`
  - Expects: MongoDB & RabbitMQ running.
- ai-service
  - Path: `aiService/`
  - Command: `aiService\mvnw.cmd spring-boot:run`
  - Expects: MongoDB & RabbitMQ running; `GEMINI_API_URL` and `GEMINI_API_KEY` set.

4) API Gateway
- Path: `gateway/`
- Command: `gateway\mvnw.cmd spring-boot:run`
- URL: http://localhost:8080
- Routes:
  - `http://localhost:8080/api/users/**`
  - `http://localhost:8080/api/activities/**`
  - `http://localhost:8080/api/recommendations/**`

### Running from JARs
After packaging (`clean package`):
- Example: `java -jar target/<artifact>-0.0.1-SNAPSHOT.jar`
Run jars in the same order as above (Eureka → Config Server → Services → Gateway).

## Configuration Sources
- Local bootstrap configuration per service:
  - `*/src/main/resources/application.yml` primarily sets `spring.application.name` and imports `configserver`.
- Centralized configuration (active profile: `native`) loaded by Config Server from:
  - `configserver/src/main/resources/config/`
    - `api-gateway.yml` (gateway routes, security, port 8080, Eureka client)
    - `user-service.yml` (MySQL, JPA settings, port 8081, Eureka client)
    - `activity-service.yml` (MongoDB, RabbitMQ, port 8082, Eureka client)
    - `ai-service.yml` (MongoDB, RabbitMQ, port 8083, Eureka client, Gemini env)

## Testing
Run tests per module:
- Windows: `moduleName\mvnw.cmd test`
- macOS/Linux: `cd moduleName && ./mvnw test`

During development, `spring-boot-starter-test` is available in each service. Some services also include `reactor-test` and `spring-rabbit-test` for WebFlux and AMQP testing support.

## Project Structure
```
.
├─ eureka/                 # Eureka Server (service discovery)
│  ├─ src/main/java
│  └─ src/main/resources
├─ configserver/           # Spring Cloud Config Server (native, classpath config)
│  ├─ src/main/java
│  ├─ src/main/resources
│  │  └─ config/           # Centralized service configs (yml)
├─ gateway/                # API Gateway (Spring Cloud Gateway, OAuth2 resource server)
│  ├─ src/main/java
│  └─ src/main/resources
├─ userService/            # User domain service (JPA + MySQL)
│  ├─ src/main/java
│  └─ src/main/resources
├─ activityService/        # Activity tracking service (MongoDB + RabbitMQ)
│  ├─ src/main/java
│  └─ src/main/resources
├─ aiService/              # AI recommendations service (MongoDB + RabbitMQ + external AI)
│  ├─ src/main/java
│  └─ src/main/resources
└─ (each module)
   ├─ pom.xml
   ├─ mvnw / mvnw.cmd      # Maven Wrapper
   └─ .mvn/wrapper/*
```

## Useful Maven Commands (per module)
- Run app: `mvn spring-boot:run`
- Run tests: `mvn test`
- Build JAR: `mvn clean package`
- Clean: `mvn clean`

## Troubleshooting
- Config not loading: Ensure Config Server is running at `http://localhost:8888` and each service has `spring.config.import=optional:configserver:http://localhost:8888` (already present in `application.yml`).
- Service not in Eureka: Check `http://localhost:8761` and verify the service can reach Eureka (`defaultZone: http://localhost:8761/eureka/`).
- Database errors:
  - MySQL: verify DB `fitness_user_db` exists and `MYSQL_DB_PASSWORD` matches the MySQL server credentials for user `root`.
  - MongoDB: ensure `localhost:27017` is reachable and DB names match (activity: `fitnessactivity`, ai: `fitnessrecommendation`).
- RabbitMQ: verify broker at `localhost:5672` with `guest/guest` or update credentials.
- Auth/JWT: confirm the JWK Set URI is reachable (Keycloak default at `http://localhost:8181/.../certs`) or adjust the value in Config Server config.
