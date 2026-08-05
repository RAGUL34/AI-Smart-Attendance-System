🤖 AI Smart Attendance System

An AI-powered web-based attendance management system that uses **real-time face detection and recognition** to automatically record student attendance. The system is built with Python and Flask, with SQLite used for storing student and attendance records.

🚀 Features

* 👤 Student registration and management
* 📷 Real-time face detection
* 🧠 Face recognition for student identification
* 🕒 Automatic attendance with date and time
* 📊 Attendance record visualization
* 📄 Automated attendance report generation
* 🗄️ SQLite database for data management
* 🌐 User-friendly web interface
* 🔐 Secure request handling with CSRF protection

 🛠️ Technologies Used

* **Python**
* **Flask**
* **OpenCV**
* **Face Recognition**
* **HTML5**
* **CSS3**
* **Bootstrap**
* **JavaScript**
* **SQL**
* **SQLite**

🏗️ System Workflow

```text
Camera
   ↓
Face Detection
   ↓
Face Recognition
   ↓
Match with Student Database
   ↓
Student Identified?
   ↓
Mark Attendance
   ↓
Store Date & Time
   ↓
Generate Attendance Records / Reports
```
 📂 Project Structure

```text
AI-Smart-Attendance-System/
│
├── app.py
├── requirements.txt
├── README.md
│
├── models/
│   └── ...
│
├── services/
│   ├── attendance_service.py
│   └── report_service.py
│
├── templates/
│   ├── base.html
│   ├── dashboard.html
│   └── ...
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── database/
│   └── ...
│
└── data/
    └── ...
```

> The project structure may vary depending on the current implementation.

⚙️ Installation

 1. Clone the repository

```bash
git clone https://github.com/RAGUL34/AI-Smart-Attendance-System.git
```

 2. Navigate to the project directory

```bash
cd AI-Smart-Attendance-System
```

 3. Create a virtual environment

```bash
python -m venv venv
```

 4. Activate the virtual environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

 5. Install dependencies

```bash
pip install -r requirements.txt
```

 6. Run the application

```bash
python app.py
```

Open the application in your browser:

```text
http://127.0.0.1:5000
```

 📋 Requirements

The main Python dependencies include:

* Flask
* Flask-WTF
* Flask-SQLAlchemy
* OpenCV
* NumPy
* Pandas
* ReportLab
* OpenPyXL
* Face Recognition

See `requirements.txt` for the complete dependency list.

 🎯 Project Objective

The main objective of this project is to reduce the manual effort involved in maintaining student attendance by using AI-based face recognition technology.

The system automatically identifies registered students and records their attendance along with the corresponding date and time.

🔮 Future Enhancements

* Cloud-based attendance storage
* Mobile application integration
* Email/SMS attendance notifications
* Advanced facial recognition models
* Multi-class and multi-department support
* Real-time attendance analytics
* Improved security and authentication

 👨‍💻 Author

**Ragul S**

MCA Student | AI & Software Development Enthusiast

GitHub: https://github.com/RAGUL34

LeetCode: https://leetcode.com/u/Ragul_Sehwag/

---

⭐ If you find this project useful, consider giving it a star!
