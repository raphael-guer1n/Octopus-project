# Octopus - DevOps Project

This project aims to deploy a distributed poll application onto 5 distinct virtual machines using Ansible, without the use of containerization technologies. It serves as an introduction to Ansible for configuration management and infrastructure automation within a DevOps context.

## Project Goal

The primary objective is to automate the deployment and configuration of a multi-tier poll application using Ansible playbooks and roles. The application consists of a Python Flask web client, a Redis queue, a Java worker, a PostgreSQL database, and a Node.js web client. Each component will be deployed on a dedicated virtual machine.

## Application Architecture

The poll application comprises the following components:

-   **Poll (Python Flask web client):** Gathers votes and pushes them to a Redis queue.
-   **Redis (In-memory data store):** Stores votes temporarily in a queue.
-   **Worker (Java application):** Consumes votes from Redis and pushes them into PostgreSQL.
-   **PostgreSQL (Relational database):** Stores the processed votes.
-   **Result (Node.js web client):** Fetches votes from PostgreSQL and displays the results.

## Repository Structure

The project repository is organized to adhere to Ansible best practices, with roles defining the configuration steps for each application component.

```text
.
├── group_vars
│   ├── all.yml           # Global variables applicable to all hosts
│   └── vault.yml         # Encrypted variables (e.g., sensitive passwords)
├── playbook.yml          # Main Ansible playbook for deploying the application
├── poll.tar              # Archive containing the poll application source
├── production            # Inventory file (will be provided for evaluation)
├── README.md             # This README file
├── result.tar            # Archive containing the result application source
├── roles
│   ├── base              # Base role for common machine configurations
│   │   └── tasks
│   │       └── main.yml
│   ├── poll              # Role for deploying the poll web client
│   │   ├── files
│   │   │   └── poll.service  # Systemd service file for poll
│   │   └── tasks
│   │       └── main.yml
│   ├── postgresql        # Role for installing and configuring PostgreSQL
│   │   ├── files
│   │   │   ├── pg_hba.conf   # PostgreSQL host-based authentication config
│   │   │   └── schema.sql    # Database schema for PostgreSQL
│   │   ├── handlers
│   │   │   └── main.yml
│   │   └── tasks
│   │       └── main.yml
│   ├── redis             # Role for installing and configuring Redis
│   │   ├── files
│   │   │   └── redis.conf    # Redis configuration file
│   │   ├── handlers
│   │   │   └── main.yml
│   │   └── tasks
│   │       └── main.yml
│   ├── result            # Role for deploying the result web client
│   │   ├── files
│   │   │   └── result.service  # Systemd service file for result
│   │   └── tasks
│   │       ├── handlers
│   │       │   └── main.yml
│   │       └── main.yml
│   └── worker            # Role for deploying the Java worker
│       ├── files
│       │   └── worker.service  # Systemd service file for worker
│       ├── handlers
│       │   └── main.yml
│       └── tasks
│           └── main.yml
└── worker.tar            # Archive containing the worker application source
```

## Technologies Used

-   **Ansible:** For infrastructure automation and configuration management.
-   **Python Flask:** For the poll web client.
-   **Redis:** As a message queue.
-   **Java:** For the worker application.
-   **PostgreSQL:** For persistent data storage.
-   **Node.js:** For the result web client.
-   **Systemd:** For managing services on the virtual machines.
-   **Debian 10 (Buster):** The base operating system for the virtual machines.

## Getting Started

Follow these steps to set up your local environment and prepare to run the Ansible playbook.

### 1. Clone the Repository

First, clone the project repository to your local machine:

```bash
git clone git@github.com:raphael-guer1n/Octopus-project.git Octopus-project
cd Octopus-project
```

### 2. Set Up a Python Virtual Environment (Recommended)

It's good practice to use a virtual environment to manage project-specific Python dependencies, including Ansible.

**Create the virtual environment:**

```bash
python -m venv venv
```

**Activate the virtual environment:**

```bash
source venv/bin/activate
```
You should see `(venv)` prepended to your shell prompt, indicating the virtual environment is active.

### 3. Install Dependencies

Install the necessary Python packages, primarily Ansible, from the `requirements.txt` file. Make sure you are inside your activated virtual environment.

```bash
pip install -r requirements.txt
```
*(If you don't have a `requirements.txt` file, you might need to create one listing `ansible` or other specific dependencies. For a typical Ansible project, `ansible` itself is often the main Python dependency.)*

### 4. Deactivate the Virtual Environment (When finished)

When you are done working on the project, you can deactivate the virtual environment:

```bash
deactivate
```

## Setup and Execution

### Prerequisites

-   Ansible installed on your control machine (handled by step 3 above if using `requirements.txt`).
-   Five virtual machines running Debian 10 (Buster), accessible via SSH.
-   Each VM should have a user configured with `sudo` privileges (not `root`).
-   The `poll.tar`, `result.tar`, and `worker.tar` archives should be present in the root of the project directory.

### Inventory File

The project will be evaluated with a specific `production` inventory file. This file will define 5 groups, each containing 1 instance: `redis`, `postgres`, `poll`, `result`, and `worker`.

An example `production` file might look like this (you'll replace these with your actual VM IPs/hostnames):

```ini
[redis]
redis_vm ansible_host=<REDIS_VM_IP>

[postgres]
postgres_vm ansible_host=<POSTGRES_VM_IP>

[poll]
poll_vm ansible_host=<POLL_VM_IP>

[result]
result_vm ansible_host=<RESULT_VM_IP>

[worker]
worker_vm ansible_host=<WORKER_VM_IP>

[all:vars]
ansible_user=your_ssh_user
```

### 5. Encrypt Your Vault (if not already)

If your `group_vars/vault.yml` contains sensitive data and is not yet encrypted, do so now. You will be prompted to enter a new password.

```bash
ansible-vault encrypt group_vars/vault.yml
```

### Running the Playbook

1.  **Prepare Vault Password File:**
    Ansible Vault is used to manage sensitive information (like database passwords). Create a temporary file containing your vault password. **For evaluation purposes, the prompt indicates using `/tmp/.vault_pass`:**

    ```bash
    echo verySecretPassword > /tmp/.vault_pass
    ```
    _Note: `verySecretPassword` is an example. In a real-world scenario, you would use a strong, securely managed password and potentially manage this file with more caution._

2.  **Export Vault Password Environment Variable:**

    ```bash
    export ANSIBLE_VAULT_PASSWORD_FILE=/tmp/.vault_pass
    ```

3.  **Execute the Playbook:**

    ```bash
    ansible-playbook -i production playbook.yml
    ```

    This command will run the `playbook.yml` against the hosts defined in the `production` inventory file, using the specified vault password file for any encrypted variables.

### Idempotence

A key aspect of this project is ensuring the Ansible playbook is idempotent. This means that running the playbook multiple times should result in the same system state, with subsequent runs showing minimal "changed" tasks in the `PLAY RECAP`.

## Roles Breakdown

The project utilizes several Ansible roles to modularize the configuration:

### `base` Role

-   Installs essential packages (e.g., `git`).
-   Configures common system settings for all machines.
-   **Constraint:** Avoid installing unnecessary or excessively large packages.

### `redis` Role

-   Installs Redis.
-   Configures Redis settings (e.g., using `redis.conf`).
-   Manages Redis as a `systemd` service.

### `postgresql` Role

-   Installs PostgreSQL 12 and `psql` tool.
-   Creates a PostgreSQL user `paul` with a secure password (`democracyIsFragile`) and limited permissions.
-   Creates the `paul` database schema using `schema.sql`.
-   Configures PostgreSQL host-based authentication using `pg_hba.conf`.
-   **Important:** The `paul` user and `paul` database are distinct entities within PostgreSQL, not related to the operating system user.
-   Manages PostgreSQL as a `systemd` service.

### `poll` Role

-   Uploads the `poll.service` systemd unit file.
-   Deploys the poll web client application.
-   Installs necessary dependencies.
-   Runs the poll web client as a `systemd` service, configured with environment variables.

### `worker` Role

-   Uploads the `worker.service` systemd unit file.
-   Deploys the Java worker application.
-   Installs necessary dependencies.
-   Builds the worker application.
-   Runs the worker as a `systemd` service, configured with environment variables.

### `result` Role

-   Uploads the `result.service` systemd unit file.
-   Deploys the result web client application.
-   Installs necessary dependencies.
-   Runs the result web client as a `systemd` service, configured with environment variables.

## Development Guidelines

-   **Avoid `command` / `shell` / `raw` modules:** Favor dedicated Ansible modules (e.g., `apt`, `pip`, `systemd`, `postgresql_user`, `postgresql_db`) for cleaner, more robust, and idempotent playbooks. Use `command` only when no suitable dedicated module exists.
-   **Systemd Management:** All application services must be managed by `systemd` and configured to start automatically on boot.
-   **12-Factor App Principles:** Configure services using environment variables for settings like hostnames, ports, usernames, passwords, and database names.
-   **Security:** Clear-text passwords in the repository are strictly forbidden. Use Ansible Vault for all sensitive data.

## Author

Raphaël Guérin