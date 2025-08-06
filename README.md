# 🔐 Django Token Authentication API (Mini Project)

This is a simple Django REST Framework API demonstrating **Token-based Authentication** using `rest_framework.authtoken`.

It includes:
- ✅ User Registration
- ✅ Login (with Token generation)
- ✅ Logout (Token deletion)
- ✅ Protected route (requires authentication)

---

## 🚀 Features

- Django REST Framework (DRF)
- Token Authentication via `rest_framework.authtoken`
- Class-based views using `APIView`
- Custom register/login/logout APIs
- Secure password hashing
- Token-based user session management

---

## 📦 Installation

1. **Clone the repository**  
```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name

2. Create virtual environment & activate
python -m venv env
source env/bin/activate  # Linux/macOS
env\Scripts\activate     # Windows

3.Install dependencies
pip install -r requirements.txt

4.Add to settings.py
INSTALLED_APPS = [
    ...,
    'rest_framework',
    'rest_framework.authtoken',
    'authapp',  # your app name
]

5.migrate database
py manage.py migrate

🔧 API Endpoints
Method	Endpoint	Description
POST	/api/register/	Register a new user
POST	/api/login/	Login and get token
POST	/api/logout/	Logout (delete token)
GET	/api/protected/	Auth-only test endpoint

📁 Project Structure
Copy
Edit
├── authapp/
│   ├── views.py
│   ├── serializers.py
│   └── urls.py
├── project/
│   ├── settings.py
│   └── urls.py
├── manage.py
└── README.md

🛠️ Tech Stack
   Python 3.11+
  Django 5.x
  Django REST Framework
  Token Authentication

🧠 Author
Made with 💙 by MUGADA SRINADH
