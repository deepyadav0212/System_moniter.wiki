# System Architecture

## Overview

The AI-Powered System Monitoring and Analytics Application follows a modular architecture that separates data collection, storage, analysis, artificial intelligence, and visualization.

## Architecture Diagram

```text
+------------------+
| Operating System |
+------------------+
          |
          v
+------------------+
|    worker.py     |
| Data Collection  |
+------------------+
          |
          v
+------------------+
|   SQLite DB      |
|   system.db      |
+------------------+
          |
    +-----+-----+
    |           |
    v           v
+---------+  +-------------+
| main.py |  | analytics.py|
| PyQt UI |  | Tkinter UI  |
+---------+  +-------------+
     |              |
     v              v
+-----------------------+
|      ai_engine.py     |
| AI Prediction Module  |
+-----------------------+
          |
          v
+-----------------------+
| Intelligent Insights  |
| & Anomaly Detection   |
+-----------------------+
```

---

# Component Architecture

## 1. Data Collection Layer

### Module
`worker.py`

### Responsibilities

- Collect CPU usage
- Collect RAM usage
- Collect Disk activity
- Collect GPU usage
- Store monitoring data

### Libraries Used

- psutil
- GPUtil
- sqlite3

---

## 2. Database Layer

### Database

SQLite

### Table

`system_data`

| Column | Type |
|----------|----------|
| id | INTEGER |
| timestamp | TEXT |
| cpu | REAL |
| ram | REAL |
| disk | REAL |
| gpu | REAL |

### Responsibilities

- Store monitoring data
- Support SQL queries
- Support CRUD operations

---

## 3. Monitoring Layer

### Module

`main.py`

### Responsibilities

- Real-time monitoring
- Display progress bars
- Display live graphs
- Display process table
- Process termination
- Database statistics

### Framework

PyQt6

---

## 4. Analytics Layer

### Module

`analytics.py`

### Responsibilities

- Data visualization
- SQL analysis
- CRUD operations
- AI model training
- Prediction
- Anomaly detection

### Framework

Tkinter

---

## 5. Artificial Intelligence Layer

### Module

`ai_engine.py`

### AI Models

#### Linear Regression

Used for:

- CPU usage prediction
- Trend forecasting

#### Isolation Forest

Used for:

- Anomaly detection
- Abnormal system behavior detection

---

## 6. Thread Management Layer

### Module

`threads.py`

### Threads

#### MonitorThread

Responsibilities:

- Collect data continuously
- Update UI every second

#### AIThread

Responsibilities:

- Run AI analysis
- Generate intelligent suggestions

### Benefits

- Smooth UI
- Parallel execution
- No application freezing

---

# Data Flow

```text
System Metrics
      ↓
worker.py
      ↓
SQLite Database
      ↓
main.py
      ↓
AI Engine
      ↓
Suggestions & Predictions

Database
      ↓
analytics.py
      ↓
Graphs & SQL Queries
```

---

# Advantages of the Architecture

- Modular Design
- Scalable
- Easy Maintenance
- Database Driven
- AI Integrated
- Real-Time Processing
- Multi-threaded Execution

---

# Future Improvements

- Cloud Database Integration
- Remote Monitoring
- Mobile Notifications
- Deep Learning Models
- Web Dashboard
- Distributed Monitoring
