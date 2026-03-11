

# Smart Plot Investment Portal

## Database Design and Implementation Document

**Team:** Backend Database Team (Team Alpha)


---

# 1. Introduction

The Smart Plot Investment Portal is a web-based platform that allows users to explore and invest in available land plots. The system manages user accounts, plot information, investments made by users, and payment transactions.

The objective of this sprint is to design and implement the database structure that will support the backend functionality of the application.

---

# 2. Work Breakdown Structure (WBS)

The Work Breakdown Structure divides the database development work into smaller tasks.

| Task ID | Task Name            | Description                                    |
| ------- | -------------------- | ---------------------------------------------- |
| 1       | Requirement Analysis | Understand project requirements                |
| 2       | Identify Entities    | Identify tables like Users, Plots, Investments |
| 3       | Database Design      | Design database schema                         |
| 4       | Create Database      | Create project database                        |
| 5       | Create Tables        | Implement all required tables                  |
| 6       | Define Relationships | Establish primary and foreign keys             |
| 7       | Testing              | Insert sample data and test queries            |
| 8       | Documentation        | Document database structure                    |
| 9       | Team Demonstration   | Present database design to team                |

---

# 3. Activity Network Diagram (AND)

The activity network diagram represents the logical sequence of database development tasks.

Start
↓
Requirement Analysis
↓
Identify Entities
↓
Database Schema Design
↓
Create Database
↓
Create Tables
↓
Define Relationships
↓
Testing
↓
Documentation
↓
Sprint Presentation

---

# 4. Database Schema Design

The database for the Smart Plot Investment Portal consists of four main tables:

1. Users
2. Plots
3. Investments
4. Payments

Each table stores different information required for the system.

---

# 5. Table Structures

## 5.1 Users Table

The Users table stores user account information used for authentication.

| Field      | Data Type    | Description                |
| ---------- | ------------ | -------------------------- |
| user_id    | INT          | Unique user ID             |
| name       | VARCHAR(100) | User name                  |
| email      | VARCHAR(100) | User email                 |
| password   | VARCHAR(255) | User password              |
| role       | VARCHAR(20)  | User role (Investor/Admin) |
| created_at | TIMESTAMP    | Account creation time      |

Primary Key:
user_id

---

## 5.2 Plots Table

This table stores information about available land plots.

| Field    | Data Type     | Description       |
| -------- | ------------- | ----------------- |
| plot_id  | INT           | Unique plot ID    |
| location | VARCHAR(100)  | Plot location     |
| size     | VARCHAR(50)   | Plot size         |
| price    | DECIMAL(10,2) | Plot price        |
| status   | VARCHAR(20)   | Plot availability |

Primary Key:
plot_id

---

## 5.3 Investments Table

This table records investments made by users.

| Field           | Data Type     | Description            |
| --------------- | ------------- | ---------------------- |
| investment_id   | INT           | Investment ID          |
| user_id         | INT           | User making investment |
| plot_id         | INT           | Plot invested in       |
| amount          | DECIMAL(10,2) | Investment amount      |
| investment_date | DATE          | Date of investment     |

Primary Key:
investment_id

Foreign Keys:
user_id → users(user_id)
plot_id → plots(plot_id)

---

## 5.4 Payments Table

This table stores payment details related to investments.

| Field          | Data Type   | Description        |
| -------------- | ----------- | ------------------ |
| payment_id     | INT         | Payment ID         |
| investment_id  | INT         | Related investment |
| payment_method | VARCHAR(50) | Method of payment  |
| payment_status | VARCHAR(50) | Payment status     |

Primary Key:
payment_id

Foreign Key:
investment_id → investments(investment_id)

---

# 6. Table Relationships

The relationships between tables are as follows:

Users → Investments
Plots → Investments
Investments → Payments

Explanation:

* One user can make multiple investments.
* One plot can have multiple investments.
* Each investment can have a related payment record.

---

# 7. DDL Scripts

### Create Database

```sql
CREATE DATABASE smart_plot_portal;
USE smart_plot_portal;
```

### Users Table

```sql
CREATE TABLE users (
user_id INT AUTO_INCREMENT PRIMARY KEY,
name VARCHAR(100),
email VARCHAR(100) UNIQUE,
password VARCHAR(255),
role VARCHAR(20),
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Plots Table

```sql
CREATE TABLE plots (
plot_id INT AUTO_INCREMENT PRIMARY KEY,
location VARCHAR(100),
size VARCHAR(50),
price DECIMAL(10,2),
status VARCHAR(20)
);
```

### Investments Table

```sql
CREATE TABLE investments (
investment_id INT AUTO_INCREMENT PRIMARY KEY,
user_id INT,
plot_id INT,
amount DECIMAL(10,2),
investment_date DATE,
FOREIGN KEY (user_id) REFERENCES users(user_id),
FOREIGN KEY (plot_id) REFERENCES plots(plot_id)
);
```

### Payments Table

```sql
CREATE TABLE payments (
payment_id INT AUTO_INCREMENT PRIMARY KEY,
investment_id INT,
payment_method VARCHAR(50),
payment_status VARCHAR(50),
FOREIGN KEY (investment_id) REFERENCES investments(investment_id)
);
```

---

# 8. Testing the Database

To verify that the tables work correctly, sample data was inserted into the Users table.

```sql
INSERT INTO users (name,email,password,role)
VALUES ('Swaroop','swaroop@gmail.com','12345','investor');
```

Data verification query:

```sql
SELECT * FROM users;
```

---

# 9. Conclusion

The database for the Smart Plot Investment Portal has been successfully designed and implemented. The system includes four main tables with defined primary and foreign key relationships. The database structure provides a strong foundation for backend authentication and investment management features that will be implemented in the next phase of the project.

---

