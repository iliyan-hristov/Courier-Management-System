# Courier Management System

A full-stack courier management application built with Java 21 and Spring Boot for managing shipments, couriers, orders, shipment tracking, and shipping price calculation.

The application follows a layered architecture and exposes RESTful endpoints for core courier-management operations. It uses Spring Data JPA and Hibernate for persistence and MySQL as the relational database, with a server-side web interface built using Thymeleaf.

The project was developed as a hands-on Java/Spring application to practice designing and implementing a complete business-oriented application from the persistence layer to the web interface.

## Features

* Shipment creation and management
* Courier management
* Order management
* Shipment tracking using tracking numbers
* Shipping price calculation
* Administrative dashboard
* REST API for application operations
* Persistent data storage with MySQL
* Server-side web interface with Thymeleaf
* Layered application architecture separating controllers, business logic, and data access

## Technologies

### Backend

* Java 21
* Spring Boot
* Spring MVC
* Spring Data JPA
* Hibernate
* Maven

### Database

* MySQL

### Frontend

* Thymeleaf
* HTML5
* CSS3
* JavaScript

## Architecture

The application follows a layered architecture designed to separate HTTP handling, business logic, and data access.

Client -> Controller -> Service -> Repository -> MySQL Database

Responsibilities
* Controller — handles HTTP requests and responses.
* Service — contains application and business logic.
* Repository — provides data-access operations through Spring Data JPA.
* Database — stores application data in MySQL.

This separation keeps the main application responsibilities isolated and makes the codebase easier to maintain and extend.

## Main Modules

* Shipment Management
Create and manage shipment records and their related information.

* Courier Management
Manage courier records used for shipment processing and delivery operations.

* Order Management
Handle customer orders and their relationship with shipments.

* Shipment Tracking
Track shipments using unique tracking numbers.

* Price Calculator
Calculate shipping prices based on the application's pricing logic.

* Administration Panel
Provide an administrative interface for managing the main application data and operations.

## REST API

Example endpoints:

| Method | Endpoint                  | Description                         |
| ------ | ------------------------- | ----------------------------------- |
| GET    | `/shipments`              | Retrieve all shipments              |
| POST   | `/shipments`              | Create a new shipment               |
| GET    | `/track/{trackingNumber}` | Track a shipment by tracking number |
| GET    | `/couriers`               | Retrieve available couriers         |
| POST   | `/price/calculate`        | Calculate the shipping price        |

The REST API provides a separation between the application's client-facing operations and its underlying business and persistence layers.

## Database

The application uses MySQL as its relational database and Spring Data JPA / Hibernate for persistence.

The persistence layer is implemented through Spring Data repositories, while Hibernate handles the object-relational mapping between Java entities and database tables.

The database stores the core application data related to shipments, couriers, orders, and other entities required by the courier-management workflow.

## Roadmap

Planned improvements include:

* Authentication and authorization
* Role-based access control
* Unit and integration testing
* Docker containerization
* Email notifications
* PDF shipping label generation
* API documentation with OpenAPI/Swagger

## Project Status

The project is actively being developed and improved as a Java/Spring portfolio application.

The current implementation focuses on the core courier-management functionality, layered application architecture, persistence with Spring Data JPA/Hibernate, MySQL integration, and RESTful API design.
