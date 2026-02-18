# 🏥 Hospital Management System

A full-stack Hospital Management System built using Flask, Firebase, SQLite, and SendGrid.

---

## 🚀 Features

- 🔐 Admin & User Authentication (Firebase)
- 👨‍⚕️ Doctor Management (Firestore)
- 🧑‍🤝‍🧑 Patient Management (Firestore)
- 📅 Appointment Booking (SQLite)
- 📧 Email Notifications (SendGrid)
- 🔒 Role-Based Access Control
- 🎨 Responsive UI (Bootstrap)

---

## 🛠 Tech Stack

**Backend**
- Python (Flask)
- Firebase Admin SDK

**Database**
- Firebase Firestore (Users, Doctors, Patients)
- SQLite (Appointments)

**Email Service**
- SendGrid API

**Frontend**
- HTML
- CSS
- Bootstrap
- JavaScript

---

## 📂 Project Structure

```
hospital-management-system/
│
├── app.py
├── requirements.txt
├── static/
├── package/
├── hospital.db
├── .env (not committed)
└── README.md
```

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository

```
git clone https://github.com/abhiram849/hospital-management-system.git
cd hospital-management-system
```

---

### 2️⃣ Create Virtual Environment

Windows:
```
python -m venv venv
venv\Scripts\activate
```

Mac/Linux:
```
python3 -m venv venv
source venv/bin/activate
```

---

### 3️⃣ Install Dependencies

```
pip install -r requirements.txt
```

---

### 4️⃣ Create `.env` File

Create a file named `.env` in the root folder and add:

```
SECRET_KEY=your-secret-key
ADMIN_EMAIL=admin@hospital.com
ADMIN_PASSWORD=admin_password
SENDGRID_API_KEY=your-sendgrid-api-key
FROM_EMAIL=your-email@hospital.com
FIREBASE_CREDENTIALS=path-to-your-firebase-json
```

⚠ Do NOT commit this file to GitHub.

---

### 5️⃣ Run the Application

```
python app.py
```

App will run at:

```
http://localhost:10000
```

---

## 🔐 Security Notes

- Firebase service account key is NOT included in repository
- `.env` file is ignored using `.gitignore`
- Secrets must be configured locally or in hosting environment

---

## 🌍 Deployment

This application can be deployed on:

- Render
- Railway
- Azure
- Heroku (legacy support)

For production, use:

```
gunicorn app:app
```

---

## 👨‍💻 Author

**Abhiram** \\
📧 Email: devaruppulaabhiram71@gmail.com
🔗 LinkedIn: https://www.linkedin.com/in/devaruppulaabhiram/ 

---

## 📌 Future Improvements

- Convert SQLite to PostgreSQL
- Add Docker support
- Improve UI/UX
- Add analytics dashboard
- Implement audit logging

---

⭐ If you like this project, give it a star!
