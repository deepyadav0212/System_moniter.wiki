# Analytics Dashboard

## Overview

The Analytics Dashboard is responsible for transforming raw monitoring data into meaningful insights using SQL queries, visualizations, and machine learning.

The dashboard is implemented using:

```text
analytics.py
```

Framework:

```text
Tkinter
```

---

# Dashboard Features

The Analytics Dashboard provides:

- Data Loading
- Graph Generation
- AI Training
- CPU Prediction
- Anomaly Detection
- SQL Analysis
- CRUD Operations

---

# Dashboard Architecture

```text
SQLite Database
       ↓
analytics.py
       ↓
Data Processing
       ↓
Visualization
       ↓
AI Analysis
       ↓
User Insights
```

---

# User Interface Components

## Buttons

### Load Data

Loads monitoring data from SQLite.

```python
self.load_data()
```

---

### Line Graph

Displays system performance trends over time.

Metrics:

- CPU
- RAM
- Disk
- GPU

---

### Bar Graph

Displays average resource usage.

Example:

```text
CPU
RAM
Disk
GPU
```

Compared using bars.

---

### Pie Chart

Displays resource usage distribution.

Example:

```text
CPU = 35%
RAM = 40%
Disk = 20%
GPU = 5%
```

---

### Train AI

Trains the Linear Regression model.

Purpose:

Predict future CPU usage.

---

### Predict

Generates CPU prediction.

Example:

```text
Predicted CPU: 42.5%
```

---

### Anomaly Detection

Detects unusual system behavior.

Algorithm:

```text
Isolation Forest
```

---

# Data Loading Process

Data is loaded from SQLite:

```python
conn = sqlite3.connect("system.db")

self.df = pd.read_sql_query(
    "SELECT * FROM system_data",
    conn
)
```

---

# Data Cleaning

Before analysis:

1. Convert values to numeric
2. Remove invalid data
3. Remove missing values

Example:

```python
pd.to_numeric()
dropna()
```

---

# Visualization Module

The dashboard supports multiple graph types.

---

## Line Graph

Purpose:

Track resource usage trends.

Example:

```text
Time
 ↑
 |
CPU Usage
 |
 +----------------→
```

Benefits:

- Trend analysis
- Pattern recognition

---

## Bar Graph

Purpose:

Compare average usage.

Benefits:

- Quick comparison
- Easy interpretation

---

## Pie Chart

Purpose:

Show percentage distribution.

Benefits:

- Resource allocation analysis

---

# SQL Analytics

The dashboard executes SQL queries directly.

---

## Average Usage

```sql
SELECT
AVG(cpu),
AVG(ram),
AVG(disk),
AVG(gpu)
FROM system_data;
```

Purpose:

Measure average system load.

---

## High CPU Records

```sql
SELECT *
FROM system_data
WHERE cpu > 80;
```

Purpose:

Identify performance bottlenecks.

---

## Peak Usage

```sql
SELECT
MAX(cpu),
MAX(ram),
MAX(disk)
FROM system_data;
```

Purpose:

Find highest recorded usage.

---

## Total Records

```sql
SELECT COUNT(*)
FROM system_data;
```

Purpose:

Determine database size.

---

# CRUD Operations

The dashboard implements complete CRUD functionality.

---

## Create

New monitoring data inserted automatically.

```sql
INSERT INTO system_data (...)
```

---

## Read

Retrieve monitoring data.

```sql
SELECT * FROM system_data
```

---

## Update

Modify existing records.

```sql
UPDATE system_data
SET cpu = 50
WHERE id =
(
SELECT MAX(id)
FROM system_data
)
```

Purpose:

Demonstrate UPDATE operation.

---

## Delete

Remove records.

```sql
DELETE FROM system_data
WHERE cpu > 90
```

Purpose:

Database maintenance.

---

# AI Integration

The dashboard supports machine learning.

---

## Linear Regression

Purpose:

CPU prediction.

Input:

```text
Previous CPU Values
```

Output:

```text
Predicted CPU Usage
```

---

## Isolation Forest

Purpose:

Anomaly Detection.

Input:

```text
CPU
RAM
Disk
```

Output:

```text
Normal / Anomaly
```

---

# Auto Refresh

The dashboard refreshes automatically every:

```text
3 Seconds
```

Implementation:

```python
self.root.after(
    3000,
    self.auto_refresh
)
```

Benefits:

- Real-time updates
- Continuous analysis

---

# Sample Workflow

```text
Load Data
     ↓
Clean Data
     ↓
Visualize Data
     ↓
Train AI
     ↓
Generate Prediction
     ↓
Detect Anomalies
```

---

# Advantages

- Real-Time Analytics
- SQL Integration
- AI Integration
- Interactive Visualization
- Automatic Refresh
- CRUD Operations

---

# Future Enhancements

- Embedded Graph Widgets
- Heatmaps
- Trend Forecasting
- Advanced ML Models
- Dashboard Themes
- PDF Report Export

---

# Summary

The Analytics Dashboard acts as the intelligence layer of the project by combining database analytics, visualization, and machine learning into a unified interface.

---

# Next Step

👉 Threading