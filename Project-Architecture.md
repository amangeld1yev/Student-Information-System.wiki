# Project Architecture

## 1. Overview

The Student Information System (SIS) is a command-line application developed in C++17. It allows users to manage student records through a simple text-based interface.

The application uses PostgreSQL as its database and Docker to provide a consistent runtime environment.

## 2. Technologies Used

- **C++17** — main programming language.
- **PostgreSQL** — relational database.
- **Docker** — containerization.
- **Bash** — automation and management scripts.
- **CMake** — build system.
- **GitHub Actions** — automated testing and CI.

## 3. Project Structure

The project is organized into several directories:

- `src/` — application source code.
- `include/` — header files.
- `tests/` — unit and integration tests.
- `sql/` — database initialization scripts.
- `scripts/` — Bash automation scripts.
- `docs/` — additional project documentation.
- `.github/workflows/` — GitHub Actions workflows.

## 4. Main Application Components

The application follows a modular architecture:

- **CLI:** Handles user interaction and menu navigation.
- **Model:** Represents student data.
- **Repository:** Handles database operations.
- **Database:** Manages database connectivity.
- **Validation:** Checks user input.
- **Utilities:** Provides shared helper functionality.

## 5. Database Layer

PostgreSQL stores student information. The repository layer separates database operations from the command-line interface.

This separation makes the application easier to maintain and test.

## 6. Application Workflow

1. The user starts the application.
2. The CLI displays available operations.
3. The user selects an operation.
4. Input is validated.
5. The repository performs the requested database operation.
6. The application displays the result.

## 7. Error Handling and Testing

The application includes input validation and error handling to reduce invalid operations and improve reliability.

Unit and integration tests are used to verify application functionality and database interactions.

## 8. Conclusion

The modular architecture separates user interaction, business logic, validation, and database operations. This makes the Student Information System easier to understand, maintain, and extend.