
# Automated LAMP Stack Deployment Using Ansible

## Project Overview

This project demonstrates the automated deployment and configuration of a LAMP (Linux, Apache, MariaDB, PHP) stack using Ansible.

The infrastructure consists of two separate Linux servers managed by an Ansible controller. Apache and PHP are deployed on the web server, while MariaDB runs on a dedicated database server.

Ansible roles and playbooks automate package installation, service management, configuration deployment, database creation, user management, and remote database connectivity.

The deployed PHP application allows users to register visitors through a web interface. Visitor information is stored in the remote MariaDB database and retrieved dynamically.

## Project Objectives

- Automate Apache, PHP, and MariaDB installation using Ansible.
- Implement role-based Ansible project organization.
- Configure a separate web server and database server.
- Establish secure remote database connectivity.
- Manage sensitive database credentials using Ansible Vault.
- Configure MariaDB firewall access for the web server.
- Configure SELinux to permit PHP database connectivity.
- Deploy a dynamic PHP application using Jinja2 templates.
- Perform database INSERT and SELECT operations through the application.
- Maintain repeatable configuration using Ansible automation.

## Infrastructure Architecture

The project uses three Linux systems:

| Component | IP Address | Purpose |
|---|---|---|
| Ansible Controller | 192.168.1.50 | Automation and configuration management |
| Web Server | 192.168.1.100 | Apache and PHP application |
| Database Server | 192.168.1.60 | MariaDB database |

### Architecture Overview

```text
              Ansible Controller
                 192.168.1.50
                       |
                 SSH / Ansible
                       |
             +---------+---------+
             |                   |
             v                   v
      Web Server           Database Server
      192.168.1.100        192.168.1.60
             |                   |
        Apache HTTPD          MariaDB
             |                   |
            PHP  ------------> lampdb
             |                TCP 3306
             |
        PDO Database
        Connection
             |
       Visitor Application
             |
       INSERT / SELECT
             |
        Visitors Table
```

### Application Workflow

1. A user accesses the PHP application through a web browser.
2. Apache serves the PHP application.
3. PHP establishes a database connection using PDO.
4. The application authenticates with MariaDB using a dedicated database account.
5. Visitor information is inserted into the remote database.
6. Existing visitor records are retrieved and displayed on the webpage.

## Technologies Used

- **Operating System:** Astra Linux / Rocky Linux 9-compatible lab systems
- **Automation:** Ansible Core
- **Web Server:** Apache HTTP Server
- **Backend:** PHP
- **Database:** MariaDB
- **Database Connectivity:** PHP PDO
- **Configuration Management:** Ansible Roles and Playbooks
- **Templating:** Jinja2
- **Secrets Management:** Ansible Vault
- **Security:** Firewalld and SELinux
- **Version Control:** Git and GitHub
