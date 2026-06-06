# Database Design

## Overview

The project uses SQLite as the primary database for storing real-time system monitoring data.

SQLite was chosen because it is:

- Lightweight
- Fast
- Serverless
- Easy to integrate with Python
- Suitable for desktop applications

---

# Database Architecture

```text
System Metrics
      ↓
worker.py
      ↓
SQLite Database
      ↓
analytics.py
      ↓
SQL Queries & Reports
```

---

# Database Used

## SQLite

SQLite is an embedded relational database management system.

### Advantages

- No server required
- Portable
- Low resource consumption
- Easy backup and maintenance

---

# Database File

```text
system.db
```

---

# Table Structure

## Table Name

```sql
system_data
```

---

# Schema

```sql
CREATE TABLE IF NOT EXISTS system_data (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp TEXT,
    cpu REAL,
    ram REAL,
    disk REAL,
    gpu REAL
);
```

---

# Column Description

| Column | Type | Description |
|----------|----------|----------|
| id | INTEGER | Unique Record ID |
| timestamp | TEXT | Time of Data Collection |
| cpu | REAL | CPU Usage (%) |
| ram | REAL | RAM Usage (%) |
| disk | REAL | Disk Activity |
| gpu | REAL | GPU Usage (%) |

---

# Data Insertion

Data is inserted automatically every second.

Example:

```sql
INSERT INTO system_data
(timestamp, cpu, ram, disk, gpu)
VALUES
('2025-06-08 10:00:00', 25.5, 60.2, 12.4, 5.1);
```

---

# CRUD Operations

CRUD stands for:

- Create
- Read
- Update
- Delete

---

## CREATE

Insert new monitoring data.

```sql
INSERT INTO system_data
(timestamp, cpu, ram, disk, gpu)
VALUES
(?,?,?,?,?)
```

Used in:

```text
worker.py
```

---

## READ

Retrieve stored records.

Example:

```sql
SELECT * FROM system_data;
```

Average CPU:

```sql
SELECT AVG(cpu)
FROM system_data;
```

High CPU Records:

```sql
SELECT *
FROM system_data
WHERE cpu > 80;
```

---

## UPDATE

Modify existing records.

Example:

```sql
UPDATE system_data
SET cpu = 50
WHERE id =
(
    SELECT MAX(id)
    FROM system_data
);
```

Purpose:

- Demonstrates UPDATE operation
- Used for database management testing

---

## DELETE

Remove records.

Example:

```sql
DELETE FROM system_data
WHERE cpu > 90;
```

Purpose:

- Remove unnecessary data
- Database maintenance

---

# SQL Queries Used

## Average Usage

```sql
SELECT
AVG(cpu) AS avg_cpu,
AVG(ram) AS avg_ram,
AVG(disk) AS avg_disk,
AVG(gpu) AS avg_gpu
FROM system_data;
```

---

## Peak Usage

```sql
SELECT
MAX(cpu) AS max_cpu,
MAX(ram) AS max_ram,
MAX(disk) AS max_disk
FROM system_data;
```

---

## Total Records

```sql
SELECT COUNT(*)
FROM system_data;
```

---

# Database Maintenance

To prevent unlimited growth:

```sql
DELETE FROM system_data
WHERE id NOT IN
(
    SELECT id
    FROM system_data
    ORDER BY id DESC
    LIMIT 500
);
```

Benefits:

- Faster queries
- Smaller database size
- Better performance

---

# Database Statistics

The application provides:

- Total Records
- Average CPU Usage
- Database Size

Accessible through:

```text
Show DB Stats
```

Button in the main application.

---

# Example Record

| id | timestamp | cpu | ram | disk | gpu |
|----|-----------|-----|-----|------|-----|
| 1 | 2025-06-08 10:00:00 | 23.4 | 65.1 | 10.2 | 0.0 |

---

# Why SQLite?

SQLite was selected because:

- Simple deployment
- No server configuration
- High reliability
- Suitable for desktop monitoring applications

---

# Next Step

👉 AI Models