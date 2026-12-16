# Automated LAMP Stack Deployment Using Ansible

![Ansible](https://img.shields.io/badge/Ansible-Automation-EE0000?logo=ansible&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-HTTPD-D22128?logo=apache&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-Database-003545?logo=mariadb&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-PDO-777BB4?logo=php&logoColor=white)

Automated deployment and configuration of a LAMP (Linux, Apache, MariaDB, PHP) stack across two Linux servers, managed by an Ansible controller.

## Table of Contents

- [Overview](#overview)
- [Objectives](#objectives)
- [Architecture](#architecture)
- [Application Workflow](#application-workflow)
- [Technologies Used](#technologies-used)

## Overview

Apache and PHP are deployed on a web server, while MariaDB runs on a dedicated database server. Ansible roles and playbooks automate package installation, service management, configuration deployment, database creation, user management and remote database connectivity.

The PHP application lets users register visitors through a web interface. Visitor information is stored in the remote MariaDB database and retrieved dynamically.

## Objectives

- Automate Apache, PHP and MariaDB installation using Ansible
- Implement role-based Ansible project organization
- Configure separate web and database servers
- Establish secure remote database connectivity
- Manage sensitive database credentials using Ansible Vault
- Configure MariaDB firewall access for the web server
- Configure SELinux to permit PHP database connectivity
- Deploy a dynamic PHP application using Jinja2 templates
- Perform database `INSERT` and `SELECT` operations through the application
- Maintain repeatable configuration using Ansible automation

## Architecture

The project uses three Linux systems:

| Component          | IP Address      | Purpose                                 |
|--------------------|-----------------|-----------------------------------------|
| Ansible Controller | `192.168.1.50`  | Automation and configuration management |
| Web Server         | `192.168.1.100` | Apache and PHP application              |
| Database Server    | `192.168.1.60`  | MariaDB database                        |

```mermaid
flowchart TD
    U[User Browser] -->|HTTP| W
    C[Ansible Controller<br/>192.168.1.50] -->|SSH / Ansible| W[Web Server<br/>192.168.1.100<br/>Apache + PHP]
    C -->|SSH / Ansible| D[Database Server<br/>192.168.1.60<br/>MariaDB]
    W -->|PDO over TCP 3306| D
    D --- T[(lampdb<br/>Visitors table)]
```

## Application Workflow

1. A user accesses the PHP application through a web browser.
2. Apache serves the PHP application.
3. PHP establishes a database connection using PDO.
4. The application authenticates with MariaDB using a dedicated database account.
5. Visitor information is inserted into the remote database.
6. Existing visitor records are retrieved and displayed on the webpage.

## Technologies Used

| Category                 | Technology                                       |
|--------------------------|--------------------------------------------------|
| Operating System         | Astra Linux / Rocky Linux 9-compatible lab systems |
| Automation               | Ansible Core                                     |
| Web Server               | Apache HTTP Server                               |
| Backend                  | PHP                                              |
| Database                 | MariaDB                                          |
| Database Connectivity    | PHP PDO                                          |
| Configuration Management | Ansible Roles and Playbooks                      |
| Templating               | Jinja2                                           |
| Secrets Management       | Ansible Vault                                    |
| Security                 | Firewalld and SELinux                            |
| Version Control          | Git and GitHub                                   |
