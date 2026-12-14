# Testing and CI/CD

## 1. Overview

Testing is an important part of the Student Information System project. It helps verify application behavior and detect problems during development.

The project includes unit tests, integration tests, and automated CI workflows.

## 2. Unit Testing

Unit tests verify individual parts of the application independently.

They help check functionality such as:

- Input validation.
- Email validation.
- Data-related utility functions.
- Other isolated application components.

## 3. Integration Testing

Integration tests verify that different application components work together.

The project includes PostgreSQL integration testing to check database-related functionality.

## 4. Running Tests Locally

Build the project:

```bash
make
```

Run the configured tests using CTest:

```bash
ctest --test-dir build --output-on-failure
```

The command displays test results and provides details if a test fails.

## 5. GitHub Actions

The project uses GitHub Actions for Continuous Integration (CI).

The workflow is stored in:

`.github/workflows/`

The CI pipeline includes checks for:

- Shell script quality using ShellCheck.
- C++ compilation and unit tests.
- PostgreSQL integration tests.
- Docker image building.

## 6. Automated Workflow

When changes are pushed or a pull request is created, the configured GitHub Actions workflow runs automatically.

The results can be viewed in the repository's Actions tab.

## 7. Why CI/CD Matters

Continuous Integration helps identify problems early and provides consistent automated verification of project changes.

It also makes the development process more reliable.

## 8. Conclusion

Unit tests, integration tests, and GitHub Actions help maintain the quality and reliability of the Student Information System.