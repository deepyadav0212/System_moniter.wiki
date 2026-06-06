# Installation Guide

This guide explains how to install and run the AI-Powered System Monitoring and Analytics Application.

---

# Prerequisites

Before running the project, ensure the following are installed:

- Python 3.10+
- pip
- Git

Verify installation:

```bash
python --version
pip --version
git --version
```

---

# Clone Repository

Clone the project from GitHub:

```bash
git clone https://github.com/deepyadav0212/System_monitor.git

cd System_monitor
```

---

# Create Virtual Environment

## Windows

```bash
python -m venv venv

venv\Scripts\activate
```

## macOS/Linux

```bash
python3 -m venv venv

source venv/bin/activate
```

---

# Install Dependencies

Install all required packages:

```bash
pip install pyqt6
pip install pandas
pip install numpy
pip install matplotlib
pip install psutil
pip install scikit-learn
pip install gputil
```

Or install all at once:

```bash
pip install pyqt6 pandas numpy matplotlib psutil scikit-learn gputil
```

---

# Required Libraries

| Library | Purpose |
|----------|----------|
| PyQt6 | Main GUI |
| Tkinter | Analytics GUI |
| Pandas | Data Processing |
| NumPy | Numerical Operations |
| Matplotlib | Graphs |
| Scikit-Learn | Machine Learning |
| Psutil | System Monitoring |
| GPUtil | GPU Monitoring |
| SQLite3 | Database |

---

# Project Structure

```text
System_monitor/
│
├── main.py
├── worker.py
├── analytics.py
├── ai_engine.py
├── threads.py
├── system.db
└── README.md
```

---

# Running the Application

## Start Main Dashboard

```bash
python main.py
```

This launches:

- System Monitoring Dashboard
- Live Graphs
- Process Manager
- AI Suggestions

---

## Start Analytics Dashboard

```bash
python analytics.py
```

This launches:

- SQL Queries
- AI Training
- Prediction
- Anomaly Detection
- Charts and Graphs

---

# Database Setup

The database is automatically created on first run.

Database File:

```text
system.db
```

Table:

```sql
system_data
```

No manual setup is required.

---

# Verify Installation

Successful startup should show:

### Main Dashboard

- CPU Usage
- RAM Usage
- Disk Activity
- GPU Usage
- Process Table

### Analytics Dashboard

- Data Loaded Successfully
- Graph Generation
- AI Prediction

---

# Common Issues

## GPUtil Error

If GPU monitoring fails:

```bash
pip install gputil
```

---

## PyQt6 Not Found

```bash
pip install pyqt6
```

---

## Scikit-Learn Not Found

```bash
pip install scikit-learn
```

---

## Database Not Created

Delete:

```text
system.db
```

Then restart:

```bash
python main.py
```

---

# Platform Support

| Platform | Supported |
|-----------|-----------|
| Windows | Yes |
| macOS | Yes |
| Linux | Yes |

---

# Next Step

Proceed to:

👉 Database Design