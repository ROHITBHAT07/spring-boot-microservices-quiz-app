🧠 Project Overview :

This project is a Quiz Application built using Spring Boot.

Initially developed as a monolithic application, it was later refactored into a Microservices Architecture using:

Service Registry (Netflix Eureka)

API Gateway

OpenFeign Client

Load Balancing

PostgreSQL

Spring Data JPA

🏗 Architecture:

The system consists of 4 microservices:

Question Service

Quiz Service

Service Registry (Eureka Server)

API Gateway

📌 Features:

Admin can perform CRUD operations on Questions

Create Quiz by:

Category (Java, Python, etc.)

Number of Questions

Title

Random questions are fetched from PostgreSQL

Many-to-Many relationship between Quiz and Questions

Answers are hidden using Question Wrapper (DTO pattern)

Distributed architecture with service discovery

Load balancing between multiple instances

Centralized routing using API Gateway

🔄 Microservices Flow:

Question Service registers with Eureka.

Quiz Service discovers Question Service using Eureka.

Quiz Service uses OpenFeign Client to call Question Service APIs.

API Gateway routes all external requests.

Load balancing handled via Eureka + Feign.

🚀 Example API

Create Quiz:

http://localhost:8080/quiz/create?category=Java&numQ=3&title=JQuiz

This:

Fetches random questions from Question Service

Stores quiz with question IDs

Returns generated quiz

🧩 Tech Stack:

Spring Boot

Spring Cloud

Netflix Eureka

OpenFeign

Spring Data JPA

PostgreSQL

API Gateway

Maven

🧠 Key Concepts Implemented:

Microservices Architecture

Service Discovery

Client-Side Load Balancing

Inter-service Communication

DTO Pattern

Many-to-Many Mapping

RESTful APIs
