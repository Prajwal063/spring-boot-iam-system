# Spring Boot IAM System

A minimal Identity and Access Management (IAM) application built with Spring Boot and Spring Security demonstrating authentication, role-based authorization, and secure backend design.

Tech Stack: Java 21, Spring Boot 3, Spring Security 6, Spring Data JPA, PostgreSQL, Maven, Swagger/OpenAPI.

Features: Form-based login, role-based access control (ROLE_USER, ROLE_ADMIN), BCrypt password hashing, protected REST APIs, Swagger UI for API testing, PostgreSQL persistence, layered architecture.

Project Structure: config (security), controller (REST & web), entity (JPA), repository (data access), service (business logic).

Database: PostgreSQL with a users table containing id, username, password (BCrypt hash), and role. Schema managed via Hibernate.

Configuration: All secrets (DB credentials, passwords) are externalized using environment variables and are not committed to source control.

Run Locally:
export DB_URL=jdbc:postgresql://localhost:5432/complete_iam_system
export DB_USERNAME=your_db_user
export DB_PASSWORD=your_db_password
mvn clean install
mvn spring-boot:run

Endpoints:
/public → open access  
/user → ROLE_USER required  
/admin → ROLE_ADMIN required  
/ → authenticated users  
/swagger-ui/index.html → API documentation

Security: Passwords stored using BCrypt, role-based authorization enforced at controller level, sensitive configuration excluded from version control.

Testing:
mvn test

Purpose: Demonstrates industry-grade Spring Security configuration and IAM fundamentals suitable for enterprise backend systems.

Project Structure
complete-iam-system
│
├── src/main/java/com/engripaye/complete_iam_system
│ ├── config
│ │ └── SecurityConfig.java
│ ├── controller
│ │ ├── HomeController.java
│ │ ├── PublicController.java
│ │ ├── UserController.java
│ │ └── AdminController.java
│ ├── entity
│ │ └── User.java
│ ├── repository
│ │ └── UserRepository.java
│ ├── service
│ │ └── UserService.java
│ └── CompleteIamSystemApplication.java
│
├── src/main/resources
│ └── application.properties
│
└── src/test/java
└── CompleteIamSystemApplicationTests.java
