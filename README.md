# Group-One-Database-Final-Project-Presentation

# E-MATT MIS: PostgreSQL Database

Backend database for the **E-MATT Computer Training School Management Information System (E-MATT MIS)**. It stores student, course, staff, attendance, result, invoice, service and user data, and enforces the school's business rules. The PyQt6 desktop application built for **PROG211 Object-Oriented Programming 1** reads and writes this database.

**Module:** DCOMP 114 Database Systems (joint project with PROG211)
**Institution:** Limkokwing University of Creative Technology, Sierra Leone, Faculty of ICT
**DBMS:** PostgreSQL
**Currency:** Sierra Leone Leone (NLe / SLE)

## Contents

1. [Database overview](#database-overview)
2. [Main features](#main-features)
3. [Tables](#tables)
4. [Views, indexes, procedures, triggers and transactions](#views-indexes-procedures-triggers-and-transactions)
5. [Setup instructions](#setup-instructions)
6. [How the database supports the OOP application](#how-the-database-supports-the-oop-application)
7. [Sample queries](#sample-queries)
8. [Security notes](#security-notes)
9. [Repository structure](#repository-structure)
10. [Team](#team)

## Database overview

The schema separates **master (reference) tables** such as `roles`, `courses`, `services` and `staff` from **transactional tables** such as `users`, `students`, `enrollments`, `attendance`, `results`, `invoices`, `service_orders` and `audit_logs`.

Every table has a primary key. Foreign keys enforce referential integrity. `NOT NULL`, `UNIQUE` and `CHECK` constraints protect required fields, statuses, dates and monetary amounts.

The design is normalised to **Third Normal Form (3NF)**:

- Course tuition fees and service prices are stored once in `courses` and `services`, not repeated on each enrollment or order.
- Role names and permissions are stored once in `roles` and linked to users through `role_id`.
- Invoice totals, amounts paid and balances are tracked against invoices and payment records.

## Main features

| Feature | How the database provides it |
|---------|------------------------------|
| Role-based access | `roles` (with JSONB permissions) linked to `users` by `role_id`. Roles: Administrator, Registrar, Instructor, Accountant, Student. |
| Secure login data | `users` stores a salted password hash in the format `ematt_salt$<hash>`, plus `is_active` and login timestamps. |
| Student registration | `students` and `enrollments` link learners to courses. |
| Course catalogue | `courses` holds the 17 seeded Basic and Advanced Computer Skills programmes, each with an optional instructor from `staff`. |
| Attendance and results | `attendance` and `results` (via `assessments`) record sessions and scores per enrollment. |
| Fee billing | `invoices` track `total_amount`, `amount_paid` and `balance_due`. |
| Atomic payments | The stored procedure `sp_record_payment` updates the invoice and writes an audit record in one step. |
| Computer services | `services` (12 seeded services) and `service_orders`. |
| Audit trail | `audit_logs` records events such as `LOGIN`, `CREATE_USER` and `RECORD_PAYMENT` with JSONB details. |
| Reporting | The view `vw_student_academic_summary` combines attendance and average scores per student and course. |

## Tables

| Table | Primary key | Key relationships and constraints | Purpose |
|-------|-------------|-----------------------------------|---------|
| `roles` | `role_id` | Unique `role_name`; JSONB `permissions` | User roles and permissions |
| `users` | `user_id` | `role_id` references `roles`; unique `username` and `email` | Login accounts |
| `staff` | `staff_id` | Unique `staff_code`; `base_salary`; `status` | Faculty and staff profiles |
| `courses` | `course_id` | Unique `course_code`; `instructor_id` references `staff`; `tuition_fee` | Training programmes |
| `students` | `student_id` | Unique `student_code`; contact fields; `registration_date`; `status` | Learner records |
| `enrollments` | `enrollment_id` | `student_id` references `students`; `course_id` references `courses` | Student-to-course link |
| `attendance` | `attendance_id` | `enrollment_id` references `enrollments` | Session attendance |
| `assessments` | `assessment_id` | Linked to courses | Assessment definitions |
| `results` | `result_id` | `enrollment_id` and `assessment_id` references | Scores and grades |
| `invoices` | `invoice_id` | `student_id` references `students`; `total_amount`, `amount_paid`, `balance_due` | Tuition billing |
| `services` | `service_id` | Unique `service_code` | Commercial service catalogue |
| `service_orders` | `order_id` | `service_id` references `services`; `total_price` | Customer service orders |
| `audit_logs` | `audit_id` | `user_id` references `users`; JSONB `details` | Security and admin events |

> Confirm the exact columns and the `assessments` relationship against your final schema script before you submit.

## Views, indexes, procedures, triggers and transactions

### View

`vw_student_academic_summary` feeds the Attendance and Results screen. It returns, for each student and course, the attendance rate (Present or Late counts as attended) and the average score.

```sql
CREATE OR REPLACE VIEW vw_student_academic_summary AS
SELECT s.student_code, s.full_name,
       c.course_code, c.course_name, c.category,
       e.completion_status,
       ROUND(COALESCE(AVG(CASE WHEN a.status IN ('Present','Late')
                               THEN 100.0 ELSE 0.0 END), 0), 1) AS attendance_rate_pct,
       ROUND(COALESCE(AVG(r.score_obtained), 0), 1)             AS average_score_pct
FROM enrollments e
JOIN students s ON s.student_id = e.student_id
JOIN courses  c ON c.course_id  = e.course_id
LEFT JOIN attendance a ON a.enrollment_id = e.enrollment_id
LEFT JOIN results    r ON r.enrollment_id = e.enrollment_id
GROUP BY s.student_code, s.full_name, c.course_code, c.course_name,
         c.category, e.completion_status;
```

### Indexes

```sql
CREATE INDEX IF NOT EXISTS idx_students_code_name        ON students (student_code, full_name);
CREATE INDEX IF NOT EXISTS idx_invoices_student_balance  ON invoices (student_id, balance_due);
CREATE INDEX IF NOT EXISTS idx_audit_logs_user_created   ON audit_logs (user_id, audit_id DESC);
```

They speed up student searches, outstanding-balance lookups and audit history for a user.

### Stored procedure

`sp_record_payment` adds the payment to the invoice, recalculates the balance (never below zero), sets the status to `Paid` or `Partial`, and inserts a `RECORD_PAYMENT` row into `audit_logs`.

```sql
CALL sp_record_payment(
    1,               -- p_invoice_id
    150000,          -- p_amount
    'Cash',          -- p_method
    1,               -- p_user_id
    'First instalment'
);
```

### Triggers

> Add your trigger function and `CREATE TRIGGER` statement here, and state which table and event fires it and what rule it enforces.

### Transactions

The application's `DatabaseManager` runs each operation in a transaction. A successful operation is committed. If any exception occurs, `conn.rollback()` runs before the error is re-raised, so partial changes never remain. Student registration inserts the student first (committed), reads `student_id`, then inserts the enrollment.

## Setup instructions

### Prerequisites

- PostgreSQL 14 or newer (with pgAdmin 4 if you want a graphical tool)
- Python 3.10 or newer (for the OOP application)

### 1. Create the database

```bash
psql -U postgres -c "CREATE DATABASE ematt_mis;"
```

### 2. Run the SQL scripts in order

Replace the file names with the ones in your repository.

```bash
psql -U postgres -d ematt_mis -f sql/01_schema.sql          # tables and constraints
psql -U postgres -d ematt_mis -f sql/02_seed_data.sql       # roles, 17 courses, 12 services, sample records
psql -U postgres -d ematt_mis -f sql/03_views_indexes.sql   # view and indexes
psql -U postgres -d ematt_mis -f sql/04_procedures_triggers.sql
```

In pgAdmin 4 you can instead open each file in the Query Tool and run it in the same order.

### 3. Check the installation

```sql
SELECT COUNT(*) FROM courses;    -- expect 17
SELECT COUNT(*) FROM services;   -- expect 12
SELECT * FROM vw_student_academic_summary LIMIT 5;
```

### 4. Connect the application

Set the host, port, database name, user and password in the connection settings used by `DatabaseManager` (`db_layer/db_manager.py`). Do not commit real passwords to GitHub.

### 5. Back up and restore

```bash
pg_dump -U postgres -d ematt_mis -f ematt_backup.sql
psql -U postgres -d ematt_new -f ematt_backup.sql
```

## How the database supports the OOP application

The PyQt6 application is written with an object-oriented design. The database is the persistent storage behind it.

| OOP application part | Database support |
|----------------------|------------------|
| `DatabaseManager` (`db_layer/db_manager.py`) | Opens pooled connections with `psycopg2.pool.SimpleConnectionPool` and returns rows as dictionaries with `RealDictCursor`. It commits on success and rolls back on any exception. |
| `AuthenticationManager` (`db_layer/auth_manager.py`) | Verifies credentials against `users`, loads the role from `roles`, supports role-based menus, creates accounts (with `commit=True` so they persist), and writes `audit_logs`. |
| `StaffPage` | `staff` |
| `StudentsPage` and `RegistrationPage` | `students` and `enrollments` |
| `CoursesPage` | `courses`, with a `LEFT JOIN` to `staff` so courses without an instructor show as Unassigned |
| `AttendanceResultsPage` | `attendance`, `results`, and `vw_student_academic_summary` |
| `PaymentsPage` | `invoices`, and `sp_record_payment` for payments |
| `ComputerServicesPage` | `services` and `service_orders` |
| `UserProvisioningPage` | `users` and `roles`, through `AuthenticationManager` |

This split keeps data rules inside the database and screen behaviour inside the Python classes. For example, polymorphic `refresh_data()` methods in each page run their own SQL and redraw their tables, while constraints, the view and the stored procedure make sure the data stays correct whichever page changes it.

## Sample queries

Students and their courses:

```sql
SELECT s.student_code, s.full_name, c.course_name
FROM students s
JOIN enrollments e ON e.student_id = s.student_id
JOIN courses c     ON c.course_id  = e.course_id;
```

Students who still owe fees:

```sql
SELECT s.student_code, s.full_name, i.balance_due
FROM invoices i
JOIN students s ON s.student_id = i.student_id
WHERE i.balance_due > 0
ORDER BY i.balance_due DESC;
```

Recent audit events:

```sql
SELECT audit_id, user_id, action, table_name, record_id
FROM audit_logs
ORDER BY audit_id DESC
LIMIT 10;
```

Transaction demonstration:

```sql
BEGIN;
UPDATE invoices SET amount_paid = amount_paid + 5000 WHERE invoice_id = 1;
ROLLBACK;   -- use COMMIT; to keep the change
```

## Security notes

- Passwords are stored as salted hashes (`ematt_salt$<hash>`), never as plain text. Moving to bcrypt or Argon2 is a planned improvement.
- Role-based access is enforced in the application and the `roles` table.
- Pass query values as parameters (`%s` with psycopg2), never by joining strings, to prevent SQL injection.
- Use a database user with only the privileges the application needs.
- Keep connection passwords out of the repository.
- Every login, account creation and payment is recorded in `audit_logs`.

## Repository structure

Adjust to match your repository.

```
.
├── sql/
│   ├── 01_schema.sql
│   ├── 02_seed_data.sql
│   ├── 03_views_indexes.sql
│   └── 04_procedures_triggers.sql
├── docs/
│   ├── physical_model.png
│   └── screenshots/
├── db_layer/
│   ├── db_manager.py
│   └── auth_manager.py
└── README.md
```

## Team

| Name | Student ID | Contribution |
|------|-----------|--------------|
| [Member 1] | [ID] | [e.g. Schema design] |
| [Member 2] | [ID] | [e.g. SQL routines] |
| [Member 3] | [ID] | [e.g. Application integration] |
