# Bash Scripts Documentation

## 1. Overview

The Student Information System uses Bash scripts to automate environment management.

These scripts simplify common operations and reduce the need to execute multiple commands manually.

## 2. Available Scripts

The scripts are located in the `scripts/` directory.

### start.sh

Starts the application environment and performs the required startup operations.

```bash
./scripts/start.sh
```

### stop.sh

Stops the running application environment.

```bash
./scripts/stop.sh
```

### reset.sh

Resets the application environment.

```bash
./scripts/reset.sh
```

**Warning:** This operation may remove database data. Back up important information before using it.

### status.sh

Displays the current environment status.

```bash
./scripts/status.sh
```

### push.sh

Automates the project's configured push-related operations.

```bash
./scripts/push.sh
```

Check the script before execution to understand its exact behavior and any required arguments.

## 3. Shared Script Library

The project includes:

`scripts/lib/common.sh`

This file contains shared functionality used by the automation scripts.

Using shared functions helps reduce duplicated code.

## 4. Error Handling

The scripts include common handling functionality to make failures easier to identify.

If a script fails, read the terminal output and check the relevant environment configuration.

## 5. Script Quality

ShellCheck is used in the GitHub Actions workflow to identify potential problems in shell scripts.

## 6. Conclusion

Bash automation makes the project easier to start, stop, monitor, reset, and manage.