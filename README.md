# 🗳️ AI Based Online Voting System with Face Recognition

An intelligent and secure **Online Voting System** built using **Flask + AI Face Recognition + OTP Authentication + SQLite**.

This system ensures:
✔ Secure voter authentication  
✔ One person → One vote  
✔ Face recognition login  
✔ OTP verification  
✔ Real-time vote counting  
✔ Admin dashboard  

Designed to reduce fraud, impersonation, and manual voting errors.

---

## 🚀 Features

- 👤 Face Recognition based voter login
- 🔐 OTP verification for extra security
- 🧠 AI powered identity verification
- 🗳️ One vote per registered user
- 📊 Live results dashboard
- 🛠️ Admin panel for election management
- 💾 SQLite database storage
- 🌐 Web based interface using Flask

---

## 🧩 System Architecture

### Flow

1. Voter Registration
2. Face image captured & stored
3. Login with face recognition
4. OTP verification
5. Cast vote
6. Vote saved in database
7. Results generated

---

## 📁 Project Structure

```text
ai-online-voting-system/
│
├── app.py                  # Main Flask application
├── requirements.txt        # Python dependencies
├── voting.db               # Voting database
├── Election.db             # Election details database
│
├── templates/
│   ├── index.html
│   ├── Voter_login.html
│   ├── Voter_registration.html
│   ├── Admin.html
│   ├── candidates.html
│   └── result.html
│
├── static/
│   ├── uploads/            # Stored face images
│   └── images/             # UI assets
│
├── flask_session/          # Session storage
│
└── README.md
```



## 🛠️ Tech Stack

### Backend
- Python
- Flask

### AI / Security
- OpenCV
- Face Recognition
- OTP Authentication

### Database
- SQLite

### Frontend
- HTML
- CSS
- Bootstrap


## ⚙️ Installation & Setup

Follow these steps to run the project locally.

---

### 1️⃣ Clone Repository

git clone https://github.com/your-username/ai-online-voting-system.git  
cd ai-online-voting-system

---

### 2️⃣ Create Virtual Environment (recommended)

python -m venv venv

Activate Environment

Linux / Mac  
source venv/bin/activate  

Windows  
venv\Scripts\activate

---

### 3️⃣ Install Dependencies

pip install -r requirements.txt

---

### 4️⃣ Run Application

python app.py

---

### 5️⃣ Open Browser

http://127.0.0.1:5000

---
### 6️⃣ Troubleshooting (Optional)

If face recognition or camera fails:

pip install opencv-python face-recognition
