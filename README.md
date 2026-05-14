# Financial Advisor Data Model

This project implements the data model for a financial advisor management system built with Spring Boot and JPA.

## Project Overview

The system is designed to help financial advisors manage their clients and client portfolios. Each advisor can manage multiple clients, each client has a portfolio, and each portfolio can contain multiple securities.

This task focuses on creating the entity layer of the application using JPA annotations.

## Entities Implemented

The following entities are included in the project:

- **Advisor** – represents a financial advisor.
- **Client** – represents a client managed by an advisor.
- **Portfolio** – represents a client portfolio.
- **Security** – represents an investment/security inside a portfolio.

## Relationships

The data model supports the following relationships:

- One **Advisor** can have many **Clients**.
- One **Client** belongs to one **Advisor**.
- One **Client** has one **Portfolio**.
- One **Portfolio** belongs to one **Client**.
- One **Portfolio** can contain many **Securities**.
- One **Security** belongs to one **Portfolio**.

## Technologies Used

- Java
- Spring Boot
- Jakarta Persistence API (JPA)
- Relational Database

## Requirements Implemented

Each entity class follows these requirements:

- Annotated with `@Entity`
- Uses an auto-generated primary key with `@Id` and `@GeneratedValue`
- Each field includes either a `@Column` annotation or a relationship annotation
- Includes a constructor to initialize instance variables
- Includes getters and setters for each field
- Includes a protected no-argument constructor for JPA
