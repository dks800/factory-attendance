# 📅 Attendance Calendar Analyzer

A lightweight, browser-based employee attendance analysis tool that converts raw biometric attendance logs into an easy-to-understand monthly calendar view with attendance summaries, overtime calculations, half-day detection, and PDF export capabilities.

---

## ✨ Features

### 👨‍💼 Employee Attendance Analysis

* Analyze attendance from raw biometric machine logs
* Employee-wise attendance filtering
* Automatic monthly calendar generation
* Present / Absent visualization
* Half-Day detection
* Incomplete punch detection

### ⏱ Overtime (OT) Calculation

* Early arrival OT credit
* Late arrival OT deduction
* Early departure OT deduction
* Late departure OT credit
* Monthly OT summary
* OT Hours calculation
* OT Present equivalent calculation

### 📊 Attendance Dashboard

* Total Present Days
* Total Absent Days
* Total OT Minutes
* Total OT Hours
* OT Present Equivalent

### 📆 Calendar View

* Beautiful monthly attendance calendar
* Color-coded attendance status

| Status             | Color     |
| ------------------ | --------- |
| Present            | 🟢 Green  |
| Half Day / Warning | 🟡 Yellow |
| Absent             | 🔴 Red    |

### 📄 PDF Export

* Export multiple employee reports
* Employee-wise attendance sheet
* Attendance summary
* OT summary
* Print-friendly layout

### ⚡ Browser-Based

* No backend required
* No database required
* Runs completely in browser
* Fast processing of large attendance files

---

## 📸 Screenshots

Add screenshots here after deployment.

### Dashboard

```text
Employee Summary
Present Days
Absent Days
OT Minutes
OT Hours
```

### Calendar View

```text
┌───────────────┐
│ Date 15       │
│ IN 08:01      │
│ OUT 18:03     │
│ OT +2         │
└───────────────┘
```

---

## 📂 Supported Attendance Format

The analyzer accepts biometric attendance exports in the following format:

```text
No      Mchn    EnNo        Name        Mode    IOMd    DateTime

029977  1       000000001   Rohit       42      0       2026/05/01 08:01:00
029978  1       000000049   Ajay P      33      0       2026/05/01 08:23:00
029979  1       000000056   Arun        42      0       2026/05/01 18:07:00
```

---

## 🧠 Attendance Logic

### Full Day

```text
First Punch  = IN
Last Punch   = OUT
```

### Single Punch

```text
Before 2 PM  → IN Only
After 2 PM   → OUT Only
```

### Half Day

Detected based on attendance duration and configured business rules.

### Overtime Formula

```text
OT =
+ Early Arrival
- Late Arrival
- Early Exit
+ Late Exit
```

Example:

```text
Office Timing: 08:00 - 18:00

IN  : 07:40
OUT : 18:10

OT = +20 +10
OT = 30 Minutes
```

---

## 🚀 Getting Started

### Clone Repository

```bash
git clone https://github.com/your-username/attendance-calendar-analyzer.git
```

### Open Project

Simply open:

```text
attendance_analyzer_app.html
```

in any modern browser.

No installation required.

---

## 🛠 Technology Stack

* HTML5
* CSS3
* Vanilla JavaScript
* html2pdf.js

---

## 📁 Project Structure

```text
attendance-calendar-analyzer/
│
├── attendance_analyzer_app.html
├── README.md
└── screenshots/
```

---

## 🎯 Use Cases

* Manufacturing Units
* Small Businesses
* Factories
* Workshops
* Offices
* Contract Employee Tracking
* Attendance Verification
* OT Analysis

---

## 🔮 Future Enhancements

* Excel Export
* CSV Export
* Holiday Calendar Support
* Weekly Off Configuration
* Shift Management
* Multiple Shift Support
* Attendance Corrections
* Employee Search
* Dark Mode
* Firebase Integration
* Cloud Hosting

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a Pull Request

---

## 📜 License

This project is available under the MIT License.

---

## ⭐ Support

If you find this project useful, please consider giving it a star ⭐ on GitHub.
