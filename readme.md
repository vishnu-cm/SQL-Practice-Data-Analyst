## Tools Used

- **SQLite** (lightweight, beginner-friendly)
- **DB Browser for SQLite** (GUI tool)

Why SQLite?
- Free
- No server setup
- Perfect for learning & interviews

---

## Database & Tables

We work with a small but **realistic business dataset**.

### Tables Used

#### 1️⃣ employees
Stores employee information

| Column | Description |
|------|------------|
| id | Employee ID (Primary Key) |
| name | Employee name |
| department | Department name |
| salary | Salary amount |
| city | City |

---

#### 2️⃣ employee_details
Connects employees to departments

| Column | Description |
|------|------------|
| emp_id | Employee ID |
| dept_id | Department ID |
| joining_date | Hiring date |

---

#### 3️⃣ departments
Stores department & manager data

| Column | Description |
|------|------------|
| dept_id | Department ID |
| department_name | Department name |
| manager | Manager name |

---

## 📘 Learning Roadmap

### Phase 1: SQL Basics
- Database creation
- Tables & rows
- SELECT
- WHERE
- AND / OR

---

### Phase 2: Core Data Analyst SQL
- ORDER BY
- LIMIT
- COUNT, SUM, AVG
- GROUP BY
- HAVING

---

### Phase 3: Joins & Business Logic
- INNER JOIN
- LEFT JOIN
- Multi-table joins
- CASE WHEN

---