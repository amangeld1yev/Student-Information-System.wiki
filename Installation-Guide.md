# Installation Guide

## 1. Overview

This guide explains how to install and run the Student Information System (SIS).

The project uses C++17, PostgreSQL, Docker, and Bash scripts.

## 2. Requirements

Before starting, make sure the following tools are installed:

- Ubuntu Linux or another compatible Linux environment.
- Git.
- Docker.
- C++ compiler with C++17 support.
- CMake.
- PostgreSQL client libraries.
- Bash.
- Make.

## 3. Clone the Repository

Clone the project repository:

```bash
git clone https://github.com/amangeld1yev/Student-Information-System.git
cd Student-Information-System
```

## 4. Configure Environment Variables

Create a local environment configuration file:

```bash
cp .env.example .env
```

Open `.env` and configure the required database settings.

Do not commit the `.env` file because it may contain passwords or other private configuration.

## 5. Build the Project

Build the application using the project's build system:

```bash
make
```

If the build completes successfully, the application executable should be available in the configured build location.

## 6. Start the Application

Start the application environment:

```bash
./scripts/start.sh
```

The script handles the required startup operations.

## 7. Check the Status

To check the application and container status, run:

```bash
./scripts/status.sh
```

## 8. Stop the Application

To stop the running environment, execute:

```bash
./scripts/stop.sh
```

## 9. Reset the Environment

The reset script can recreate the application environment:

```bash
./scripts