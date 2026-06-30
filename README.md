# WebApp

## Description

**GameApp Full-Stack Web Application.**

This web application displays a list of games and their reviews. Anyone can view the game list and reviews, but users are required to log in to add games and submit reviews. The **Users** role has permission to add games and write reviews, while the **Managers** role has additional permissions to edit and delete reviews along with all user privileges.

## Technologies

- Java
- Spring Boot
- Amazon Web Services (AWS) EC2
- Thymeleaf
- Thymeleaf Fragments
- HTML5
- CSS
- JavaScript
- Spring MVC
- JDBC
- H2 Database Engine (In-Memory)
- JUnit Test Framework
- Spring Security
- Twitter Bootstrap
- Maven

## Features

- Full-Stack Web Application
- UI components created with Thymeleaf and styled using Twitter Bootstrap
- Authentication and authorization using Spring Security
  - Authentication using username and password
  - Authorization based on user roles (Non-members, Users, and Managers)
- Different roles with varying permissions
  - **Non-members** can only view the game list and reviews.
  - **Users** can add new games and write reviews.
  - **Managers** can edit and delete reviews.
- Deployed on AWS EC2
- JUnit Test Framework for unit testing
- Spring MVC best practices to separate Controllers, Views, and Database layers
- JDBC for database connectivity and interaction
- CRUD (Create, Read, Update, Delete) operations for managing games and reviews
- `schema.sql` file to customize the database schema and insert initial data
- Thymeleaf Fragments to eliminate duplicate HTML components such as the header, navigation bar, and footer

## How to Run

1. Clone the repository.
2. Open the project in your preferred IDE.
3. Build the project using Maven.
4. Run the Spring Boot application.
5. Open your browser and access the application.

### Default Login Credentials

**User Role**
- **Username:** `bugs`
- **Password:** `bunny`

**Manager Role**
- **Username:** `daffy`
- **Password:** `duck`

You can also register as a new user and explore the application's features using your own account.
