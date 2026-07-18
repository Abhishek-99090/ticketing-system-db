# ticketing-system-db
# 🎫 Ticketing-System Database System

A robust Relational Database Management System (RDBMS) architecture engineered to streamline customer support workflows, track client queries, and manage technical support agent assignments efficiently.

---

## 📌 Project Overview
In modern organizational environments, manual tracking of customer support issues leads to unorganized logs, lost queries, and delayed response times. This project addresses these challenges by implementing a structured MySQL database with strong referential integrity constraints (`ON DELETE CASCADE` and `ON DELETE SET NULL`) to ensure seamless data management from ticket creation to final resolution.

## 🛠️ Technology Stack
- **Database Management System:** MySQL Server (v8.0+)
- **Query Language:** Structured Query Language (SQL)
- **Tools Used:** MySQL Command-Line Interface (CLI) / MySQL Workbench

---

## 🗂️ Database Schema Architecture

The system consists of three core interrelated tables:
1. **`client`**: Stores registration and authentication details of the users raising issues.
2. **`agents`**: Contains technical support personnel records along with their specific technical domains.
3. **`tickets`**: The core transactional table mapping clients to agents while tracking issue status.

### 📐 Entity-Relationship Mapping & Schemas

#### 1. Client Table Schema
```sql
CREATE TABLE client (
    c_id INT AUTO_INCREMENT PRIMARY KEY,
    c_name VARCHAR(100) NOT NULL,
    issue_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    email VARCHAR(150) UNIQUE NOT NULL
);

2. Agents Table Schema
CREATE TABLE agents (
    a_id INT AUTO_INCREMENT PRIMARY KEY,
    a_name VARCHAR(100) NOT NULL,
    a_email VARCHAR(150) UNIQUE NOT NULL,
    a_specialization VARCHAR(100)
);

3. Tickets Table Schema

CREATE TABLE tickets (
    t_id INT AUTO_INCREMENT PRIMARY KEY,
    c_id INT,
    a_id INT,
    issue_status VARCHAR(50) DEFAULT 'Open' NOT NULL,
    FOREIGN KEY (c_id) REFERENCES client(c_id) ON DELETE CASCADE,
    FOREIGN KEY (a_id) REFERENCES agents(a_id) ON DELETE SET NULL
);
