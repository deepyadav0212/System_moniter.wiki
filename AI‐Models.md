# Artificial Intelligence Models

## Overview

The AI-Powered System Monitoring and Analytics Application uses Machine Learning techniques to analyze system behavior, predict future CPU usage, and detect abnormal system activity.

The AI module is implemented in:

```text
ai_engine.py
```

---

# AI Architecture

```text
System Data
      ↓
SQLite Database
      ↓
Data Preprocessing
      ↓
Machine Learning Model
      ↓
Predictions & Insights
```

---

# AI Components

The project currently uses:

1. Linear Regression
2. Isolation Forest

---

# Linear Regression

## Purpose

Linear Regression is used to predict future CPU usage based on historical CPU values.

Example:

```text
Past CPU Usage
↓
10%
15%
20%
18%
22%

↓

Predicted Next CPU Usage
24%
```

---

## Why Linear Regression?

Advantages:

- Easy to implement
- Fast training
- Good for numerical prediction
- Low computational cost

---

## Implementation

The model is trained using the last 5 CPU readings.

Example:

```python
X.append(cpu[i:i+5])
y.append(cpu[i+5])

model = LinearRegression().fit(X, y)
```

---

## Training Process

### Input

```text
CPU Usage History
```

### Output

```text
Future CPU Usage Prediction
```

---

# Prediction Example

Input:

```text
10
12
15
18
20
```

Output:

```text
Predicted CPU: 22%
```

---

# Isolation Forest

## Purpose

Isolation Forest is used to identify anomalies in system performance.

An anomaly is a value that significantly differs from normal behavior.

---

## Example

Normal CPU Usage:

```text
20%
22%
18%
24%
21%
```

Abnormal CPU Usage:

```text
95%
```

The abnormal value is considered an anomaly.

---

## Why Isolation Forest?

Advantages:

- Efficient
- Works well with monitoring data
- Detects unusual patterns automatically
- Handles large datasets

---

## Implementation

```python
model = IsolationForest(
    contamination=0.05,
    random_state=42
)
```

---

## Input Features

The anomaly model uses:

```text
CPU Usage
RAM Usage
Disk Activity
```

---

## Output

The model classifies records as:

### Normal

```text
1
```

### Anomaly

```text
-1
```

---

# AI Suggestions Engine

The application also provides intelligent suggestions.

Examples:

### High CPU

```text
CPU Critical (92%)
Close resource-intensive applications.
```

---

### High RAM

```text
RAM Usage High
Consider closing unused applications.
```

---

### High Disk Activity

```text
Disk Activity Elevated
Background processes may be active.
```

---

### GPU Usage High

```text
GPU Heavy Usage Detected
Graphics-intensive application running.
```

---

# AI Workflow

```text
System Monitoring
      ↓
Data Collection
      ↓
Database Storage
      ↓
AI Processing
      ↓
Predictions
      ↓
Suggestions
```

---

# Data Preprocessing

Before training:

1. Convert values to numeric format
2. Remove invalid records
3. Remove missing values

Example:

```python
df[col] = pd.to_numeric(
    df[col],
    errors="coerce"
)

df = df.dropna()
```

---

# NumPy Usage

NumPy is used for:

- Numerical computation
- Array operations
- Machine learning input preparation

Example:

```python
cpu = self.df["cpu"].values
```

---

# Future AI Enhancements

Planned upgrades:

- LSTM Neural Networks
- Deep Learning Models
- AutoML
- Advanced Forecasting
- AI-based Process Optimization

---

# Advantages of AI Integration

- Predictive Monitoring
- Intelligent Insights
- Early Warning System
- Automated Analysis
- Better Resource Management

---

# Summary

The AI module transforms raw monitoring data into actionable insights by using prediction models and anomaly detection techniques.

This enables proactive system monitoring rather than reactive monitoring.

---

# Next Step

👉 Analytics Dashboard