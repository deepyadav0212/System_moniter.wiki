# AI-Powered System Monitoring and Analytics Application

Welcome to the official wiki for the AI-Powered System Monitoring and Analytics Application.

## Overview

This project is a real-time desktop monitoring solution built using Python. It monitors CPU, RAM, Disk, and GPU usage, stores data in a SQLite database, performs AI-based analysis, and provides graphical insights through an analytics dashboard.

## Features

- Real-time CPU Monitoring
- Real-time RAM Monitoring
- Disk Activity Monitoring
- GPU Monitoring
- SQLite Database Integration
- SQL CRUD Operations
- AI-Based CPU Prediction
- Anomaly Detection
- Process Monitoring
- End Task Functionality
- Live Graphs and Charts
- Multi-threaded Architecture

## Technology Stack

| Technology | Purpose |
|------------|----------|
| Python | Core Language |
| PyQt6 | Main User Interface |
| Tkinter | Analytics Dashboard |
| SQLite | Database Storage |
| Pandas | Data Processing |
| NumPy | Numerical Operations |
| Scikit-Learn | Machine Learning |
| Matplotlib | Data Visualization |
| Psutil | System Monitoring |

## Project Structure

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

## Modules

### worker.py
Collects and stores system monitoring data.

### main.py
Provides the main monitoring dashboard.

### analytics.py
Performs visualization, SQL queries, and AI analysis.

### ai_engine.py
Handles prediction and intelligent suggestions.

### threads.py
Runs monitoring and AI processing in parallel.

## Documentation

- Architecture
- Installation
- Database Design
- SQL Queries
- AI Models
- Analytics Dashboard
- Threading
- Future Scope

## Author

Deep Yadav

## License

Educational Project
