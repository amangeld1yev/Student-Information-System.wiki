# User Guide

## 1. Introduction

The Student Information System (SIS) is a command-line application designed to manage student records.

It provides a menu-based interface for performing basic student management operations.

## 2. Starting the Application

Start the application environment using:

```bash
./scripts/start.sh
```

Follow the instructions displayed in the terminal.

## 3. Available Operations

The application supports the main CRUD operations:

- **Add Student:** Create a new student record.
- **List Students:** Display stored student records.
- **Update Student:** Modify an existing student record.
- **Delete Student:** Remove a student record.

## 4. Input Validation

The application validates user input before processing operations.

Examples include:

- Checking required fields.
- Validating email addresses.
- Checking field length restrictions.
- Validating student identifiers.

Invalid input should be corrected before continuing.

## 5. Database Persistence

Student records are stored in PostgreSQL. Data is maintained in the database rather than only in the application's memory.

## 6. Stopping the Application

To stop the environment, execute:

```bash
./scripts/stop.sh
```

## 7. Important Notes

- Make sure the database environment is running before using the application.
- Enter valid information when creating or updating records.
- Do not share database passwords.
- Avoid resetting the environment unless you understand the effect on stored data.

## 8. Conclusion

The command-line interface provides a straightforward way to manage student information using