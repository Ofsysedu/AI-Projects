# 🎓 AI-Based Career Guidance System

An intelligent career guidance web application developed using **Python, Django, and Google Gemini AI**. The system helps students identify suitable career paths based on their interests, skills, educational qualifications, and career preferences.

It generates personalized career recommendations, learning roadmaps, and career reports using Generative AI.

## 🚀 Project Overview

Choosing the right career path can be challenging for students and fresh graduates. This project aims to simplify career planning through AI-powered recommendations.

Users can register, log in, complete a career assessment, receive personalized AI-generated recommendations, manage career goals, and download career reports in PDF format.

## ✨ Key Features

### 1. User Authentication
- Student registration
- Secure login and logout
- Django authentication system
- User-specific dashboard

### 2. AI-Based Career Recommendations
- Analyze student interests
- Evaluate technical and professional skills
- Consider educational qualifications
- Understand career goals
- Consider preferred work mode and location
- Generate personalized career suggestions using Google Gemini AI

### 3. Career Assessment
- Interactive career assessment form
- Student profile information
- Skills and interests analysis
- Career preference collection

### 4. Personalized Learning Roadmap
- Recommended career paths
- Required technical and professional skills
- Suggested learning roadmap
- Career development guidance

### 5. Career Goals Management
- Add career goals
- View personal goals
- Track goal completion
- Delete completed or unwanted goals

### 6. Career Reports
- Save AI-generated recommendations
- View previous career reports
- Maintain individual report history
- Delete reports
- Download career reports as PDF

### 7. Student Dashboard
- View total career reports
- Track pending career goals
- Access career assessment
- Manage personal career development activities

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend Framework | Django |
| Frontend | HTML, CSS |
| AI Integration | Google Gemini API |
| Database | SQLite |
| PDF Generation | ReportLab |
| Authentication | Django Authentication |
| Version Control | Git & GitHub |

## 📂 Project Structure

```text
career_guide_project/
│
├── career/
│   ├── migrations/
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── urls.py
│   ├── utils.py
│   └── views.py
│
├── career_guide/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── users/
│   ├── migrations/
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
│
├── templates/
│   ├── career/
│   │   ├── dashboard.html
│   │   ├── career_test.html
│   │   ├── goals.html
│   │   ├── reports.html
│   │   └── recommendation.html
│   │
│   ├── users/
│   │   ├── login.html
│   │   └── register.html
│   │
│   └── base.html
│
├── static/
│   └── css/
│       └── styles.css
│
├── manage.py
├── requirements.txt
└── README.md
```

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/career-guide-project.git
```

### Step 2: Navigate to Project Directory

```bash
cd career_guide_project
```

### Step 3: Create Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Configure Gemini API Key

Obtain an API key from Google AI Studio:

https://aistudio.google.com/

Configure the API key as an environment variable:

**Windows PowerShell:**
```powershell
$env:GEMINI_API_KEY="YOUR_API_KEY"
```

Update Django settings to read the environment variable:

```python
GEMINI_API_KEY = os.environ.get("GEMINI_API_KEY")
```

Do not upload API keys or secret credentials to GitHub.

### Step 6: Apply Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### Step 7: Create Superuser

```bash
python manage.py createsuperuser
```

### Step 8: Run Development Server

```bash
python manage.py runserver
```

Open the application:

http://127.0.0.1:8000/

Admin panel:

http://127.0.0.1:8000/admin/

## 🤖 AI Integration

This project integrates Google Gemini AI to generate personalized career recommendations.

The AI analyzes:

- Student interests
- Technical and professional skills
- Educational background
- Career objectives
- Preferred work environment
- Preferred work location

Based on these inputs, the system generates:

1. Suitable career paths
2. Required skills
3. Personalized learning roadmap

## 🗄️ Database Models

### CareerReport
Stores:
- User information
- Career assessment input
- AI-generated recommendations
- Report creation date

### Goal
Stores:
- User information
- Goal title
- Goal description
- Completion status
- Creation date

The application uses Django's built-in User model for authentication.

## 📄 PDF Report Generation

The system uses the ReportLab library to generate downloadable career recommendation reports.

PDF reports include:
- Student information
- Assessment input details
- AI-generated recommendations
- Report creation date
- Page numbering

## 🎯 Project Objectives

- Provide AI-powered career guidance.
- Help students identify suitable career opportunities.
- Support skill development and career planning.
- Generate personalized learning roadmaps.
- Track individual career development goals.
- Maintain downloadable career recommendation reports.

## 🔮 Future Enhancements

The following features can be considered for future development:

- Resume upload and parsing.
- NLP-based skill extraction.
- Job recommendation based on student skills.
- Live job market API integration.
- Counselor dashboard.
- Admin analytics and visualization.
- Career assessment scoring.
- Advanced student performance analytics.
- Email notifications.
- Advanced role-based access control.

## 👨‍💻 Author

**Pradeep K**

Python Full Stack Developer | Data Analytics | AI & Machine Learning

GitHub: https://github.com/PRADEEPDECE/

## 📜 License

This project is developed for educational and learning purposes.

---

⭐ If you find this project useful, consider giving it a star on GitHub!