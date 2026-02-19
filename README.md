# 🛒 Foodcity Enterprise: Grocery Stock & Billing System (v1.0.0)

![Java](https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=java&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![NetBeans](https://img.shields.io/badge/IDE-NetBeans-1B6AC6?style=for-the-badge&logo=apache-netbeans-ide&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

A production-ready **Point of Sale (POS) & Inventory Management System** built with Java Swing and Dockerized MySQL backend. Designed for reliability, ease of deployment, and high-volume transaction handling.

---

## ✨ Key Features

- **Store-Grade Architecture**: Built using MVC principles for scalable Java development.
- **Containerized Database**: Uses Docker to spin up a pre-configured MySQL instance with zero manual setup.
- **Automated Schema Import**: The system automatically initializes the database structure on first launch.
- **Comprehensive Reporting**: Include sales reports, inventory tracking, and billing history.
- **Robust GUI**: Intuitive Swing interface for cashiers and managers.

---

## 🚀 Quick Start Guide (5 Minutes)

### Prerequisites

| Tool               | Requirement | Purpose                                      |
| :----------------- | :---------- | :------------------------------------------- |
| **JDK**            | v17+        | To run the compiled Java bytecode.           |
| **Docker Desktop** | Latest      | To host the "Magic Database Engine" (MySQL). |
| **NetBeans IDE**   | Latest      | To build and run the project source.         |

---

### Step 1: Start the Infrastructure

Instead of manually installing MySQL and running scripts, we use **Docker Compose**.

1. open a terminal in this folder.
2. Run the deployment command:

   ```bash
   docker compose up -d
   ```

   > **What happens?** Docker pulls the official MySQL image, sets the root password to `VBNM2006`, creates the `foodcity_db`, and automatically imports the `database_schema.sql` files.

### Step 2: Verify Database Connection

- **Host**: `localhost`
- **Port**: `3306`
- **User**: `root`
- **Password**: `VBNM2006`

> **⚠️ Port Conflict?** If you already have a local MySQL server running on port 3306, you must stop it (via Services.msc -> MySQL80 -> Stop) before running Docker.

### Step 3: Run the Application

1. Open the project in **NetBeans**.
2. **Library Check**: Right-click Project -> Properties -> Libraries. Ensure all JARs in `/Lib` are linked.
3. **Run**: Click the Green Play Button. The app will auto-connect to the Docker container.

---

## 🛠 Project Structure

```bash
Foodcity_Grocery_Stock_Billing_System/
├── src/                  # Java Source Code (MVC Pattern)
├── Lib/                  # External Dependencies (MySQL Connector, etc.)
├── database_schema.sql   # Auto-imported Database Structure
├── docker-compose.yml    # Infrastructure as Code (MySQL Config)
├── build.xml             # Ant Build Configuration
└── README.md             # Documentation
```

---

## 🔒 Security

This project follows standard security practices for database credentials management in containerized environments. See [SECURITY.md](SECURITY.md) for our vulnerability reporting policy.

---

## 📜 License

This project is open-source software licensed under the [MIT License](LICENSE).

---

**Developed by Disath Damsutha, Chethana Rahul & Contributors**
