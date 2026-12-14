# Database Design

## 1. Overview

The Student Information System uses PostgreSQL as its relational database management system. It stores student records and supports database operations through the repository layer.

## 2. Database Purpose

The database is responsible for storing student information persistently. It allows the application to create, retrieve, update, and delete student records.

## 3. Student Records

The student records contain information managed by the application, including:

- Student ID
- First name
- Last name
- Email address
- Department

The exact field names and constraints are defined in the project's SQL initialization files and application models.

## 4. Database Operations

The application supports the following CRUD operations:

- **Create:** Add a new student record.
- **Read:** Display existing student records.
- **Update:** Modify an existing student record.
- **Delete:** Remove a student record.

## 5. Transactions

Database transactions help maintain data consistency.

A transaction groups database operations into a single logical unit. If an operation succeeds, changes can be committed. If an error occurs, changes can be rolled back.

## 6. Database Connectivity

The application connects to PostgreSQL using its database access layer. Connection settings are provided through environment variables rather than being hardcoded in the source code.

The `.env` file stores local configuration and should not be committed to the Git repository. The `.env.example` file provides a template.

## 7. Docker Integration

Docker provides the environment required to run the application and PostgreSQL database.

The project uses its own Bash scripts to manage containers and does not use Docker Compose.

## 8. Conclusion

PostgreSQL provides persistent storage, while the repository and database layers separate data management from the command-line interface. Transactions and environment-based configuration improve reliability and maintainability.