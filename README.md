# Inventory Management REST API (Spring Boot)

A Java-based RESTful backend application built with **Spring Boot**, following a **clean Layered Architecture** approach.  
This project demonstrates enterprise-grade backend development practices including REST API design, dependency injection, data persistence with JPA, testing, and containerized deployment.

The application is designed to be **simple, extensible, and production-ready**, making it ideal for CRUD-based business use cases such as inventory, employee, or order management systems.

---

## 🚀 Key Features

- Clean **Layered Architecture** (Controller → Service → Repository)
- RESTful APIs built with **Spring Boot**
- **Spring Data JPA** for database interaction
- **DTO-based data flow** using ModelMapper
- **H2 in-memory database** for development (easily switchable to MySQL / SQL Server)
- **OpenAPI / Swagger** for API documentation
- **Global exception handling**
- **Unit & integration testing**
- **Dockerized deployment**
- **Spring Boot Actuator** for monitoring and health checks

---

## 🧱 Architecture Overview

This project follows the classic **Layered Architecture** pattern commonly used in enterprise Java applications.

### Layers

- **API Layer (Controller)**
  - Handles HTTP requests and responses
  - Exposes REST endpoints

- **Service Layer**
  - Contains business logic
  - Orchestrates data flow between controllers and repositories

- **Repository Layer**
  - Handles data persistence
  - Uses Spring Data JPA for CRUD operations

- **Database Layer**
  - Stores application data
  - Uses H2 for development and testing

Each layer communicates only with the layer directly below it, ensuring **separation of concerns**, **maintainability**, and **testability**.

---

## 🛠 Technology Stack

### Language & Framework
- Java 21
- Spring Boot

### API & Persistence
- Spring Web (REST)
- Spring Data JPA
- H2 Database (in-memory)
- ModelMapper

### Documentation & Monitoring
- Swagger UI
- OpenAPI
- Spring Boot Actuator

### Testing
- JUnit
- Mockito
- REST Assured
- Allure Report

### Build & Deployment
- Maven
- Docker

---

# ================================
# Project Structure
# ================================

# src/main/java/com/example/project
# ├── controller
# ├── service
# ├── repository
# ├── model
# ├── dto
# ├── exception
# └── config

# This structure enforces clean separation between layers
# and makes the codebase easy to understand and extend.

# ================================
# ⚙️ Getting Started
# ================================

# Prerequisites
# - Java 17+
# - Maven

# ================================
# Run Locally (Development Profile)
# ================================

.\mvnw spring-boot:run -Pdev

# The development profile preloads sample data into the database.

# ================================
# Verify Application
# ================================

# Open your browser or API client and visit:
# http://localhost:8080/items/1

# Expected response:
# {
#   "id": 1,
#   "name": "Item A"
# }

# ================================
# 📡 REST API Endpoints
# ================================

# All APIs are documented via Swagger UI:
# http://localhost:8080/swagger-ui/index.html

# Available Endpoints
# Method   Endpoint            Description
# POST     /items              Create a new item
# GET      /items              Get all items
# GET      /items/{id}         Get item by ID
# PUT      /items/{id}         Create or update item
# DELETE   /items/{id}         Delete item

# ================================
# 🧪 Testing Strategy
# ================================

# This project includes both unit tests and integration tests.

# ---- Unit Tests ----
# - Test individual components in isolation
# - Use Mockito to mock dependencies

.\mvnw test

# ---- Integration Tests ----
# - Validate end-to-end request flow
# - Use REST Assured with embedded H2 database

.\mvnw integration-test

# ---- Full Test Suite ----
# All tests run automatically during:

.\mvnw clean install

# ================================
# 📦 Build & Deployment
# ================================

# Build JAR
.\mvnw clean package

# Run JAR
java -jar target\layered-architecture-template-1.0.0-SNAPSHOT.jar

# ================================
# 🐳 Docker Deployment
# ================================

# Build Docker Image
docker build -t inventory-management-api .

# Run Container
docker run -p 8080:8080 inventory-management-api

# ================================
# 📊 Monitoring & Health Checks
# ================================

# Spring Boot Actuator endpoints:

# Health check:
# http://localhost:8080/actuator/health

# Actuator overview:
# http://localhost:8080/actuator

# These endpoints help monitor application health
# and readiness in production environments.

# ================================
# 🔐 Production Notes
# ================================

# - Actuator endpoints should be secured in production
# - Database can be switched from H2 to MySQL / SQL Server using Spring configuration
# - Authentication and authorization can be added using Spring Security

# ================================
# 📈 Future Enhancements
# ================================

# - Switch to MySQL / SQL Server
# - Add authentication & authorization
# - Implement pagination and sorting
# - Add CI/CD pipeline (Jenkins)
# - Deploy to cloud infrastructure

# ================================
# 📜 Disclaimer
# ================================

# This project is intended for educational and demonstration purposes.
# It showcases best practices in Spring Boot backend development
# and layered architecture design.

# ================================
# 👨‍💻 Author
# ================================

# Developed by Anurag
# (Java Backend & Full-Stack Developer)


