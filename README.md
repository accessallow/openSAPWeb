# openSAPWeb

A lightweight Java EE framework from 2014 for building login-protected, data-entry business web apps from pluggable modules. It ships with a working cheque-register module.

![Java](https://img.shields.io/badge/Java-7-orange?logo=openjdk)
![Servlet/JSP](https://img.shields.io/badge/Servlet%20%2F%20JSP-Java%20EE%206-007396?logo=openjdk)
![Hibernate](https://img.shields.io/badge/Hibernate-4-59666C?logo=hibernate&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-5.6-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-2-7952B3?logo=bootstrap&logoColor=white)
![Tomcat](https://img.shields.io/badge/Apache%20Tomcat-7%2B-F8DC75?logo=apachetomcat&logoColor=black)

## Overview

OpenSAP Web was an early project (May 2014) that aimed to help developers build business-focused applications quickly. Most such apps follow the same shape: a login, a set of business modules, and forms and lists over a database. openSAPWeb provides that shell, so a new module only has to supply its operations, JSPs and Hibernate entities.

## Features

- **Session-based login**: the `login` servlet checks credentials against the `account` table through Hibernate and guards every page of the `home` controller
- **Module registry**: `ModuleRegistry` lists the business modules (Cheque, PaySlip, Invoice Registry, Product Entry, Purchase). `ModuleProvider` maps each module to its operations, and the sidebar is built from them
- **Front-controller routing**: one `home` servlet dispatches `?module=<name>&operation=<op>` requests to the module's JSP views
- **Cheque module** (implemented):
  - add a cheque (payee, amount in figures and words, account, type, date)
  - list all cheques
  - data is saved with Hibernate (`ChequeEntryBook` DAO, `Cheque` / `Fund` entities)
- **Shared layout**: header, navbar and sidebar JSP includes, styled with Bootstrap 2 (bundled locally)
- The PaySlip, Invoice, Product and Purchase modules are registered as placeholders for future work

## Tech Stack

| Area | Technology |
|---|---|
| Language | Java 7 |
| Web | Java Servlets + JSP (Java EE 6 Web) |
| ORM | Hibernate 4 (annotations, `hibernate.cfg.xml`) |
| Database | MySQL 5.6 (`d2` schema) |
| UI | Bootstrap 2, jQuery |
| Build / IDE | Apache Ant, NetBeans, Apache Tomcat |

## Architecture

```mermaid
flowchart LR
    B[Browser] --> L["login servlet"]
    B --> H["home servlet<br/>(front controller)"]
    H -- "module + operation" --> V["JSP views<br/>cheque/add, cheque/list"]
    H --> R["ModuleRegistry / ModuleProvider"]
    H --> D["ChequeEntryBook (DAO)"]
    L --> LS["LoginSystem"]
    D --> HB[(Hibernate -> MySQL d2)]
    LS --> HB
```

```
src/java/
├── home/              front controller + module registry/provider
├── login/             login servlet, LoginSystem, Account, RightLevel
├── openSAPdto/        domain objects (cheque/, core/Fund)
└── hibernate.cfg.xml  DB connection + entity mappings
web/
├── cheque/            add / list / audit pages
├── login/             login page
├── header.jsp, navbar.jsp, sidebar.jsp
└── bootstrap2/        bundled Bootstrap assets
d2.sql                 MySQL schema + sample data
```

## Getting Started

### Prerequisites

- JDK 7+, NetBeans (Java EE edition) with Apache Tomcat
- MySQL server (standalone, or bundled with XAMPP/WAMP)
- MySQL Connector/J and the Hibernate 4 libraries on the project classpath

### Steps

1. **Create the database**: import `d2.sql` into MySQL. It creates the `d2` database with the `account` and `cheque` tables and two sample accounts.
   ```bash
   mysql -u root -p < d2.sql
   ```
2. **Clone and open** the project in NetBeans (*Team -> Git -> Clone*, URL `https://github.com/accessallow/openSAPWeb.git`).
3. **Check the DB settings** in `src/java/hibernate.cfg.xml` (URL `jdbc:mysql://localhost/d2`, username and password).
4. **Fix the library paths**: `nbproject/project.properties` points at a local MySQL Connector JAR. Point it at your copy.
5. **Run** the project (right-click -> *Run*). NetBeans builds it with Ant and deploys it to Tomcat. Then sign in with one of the sample accounts from `d2.sql`.

## Status

This is an early learning project and is no longer maintained. Before reusing the code, note that passwords are stored in plain text and the login query is built by string concatenation. Hashed passwords and parameterized HQL would be the first improvements.

---

Built by [Pankaj Tiwari](https://github.com/accessallow) · [Portfolio](https://accessallow.github.io)
