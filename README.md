# CI Python Project

## 📌 Description
This project demonstrates Continuous Integration (CI) using GitHub Actions.

## ⚙️ Setup Instructions

1. Clone the repository
2. Open in VS Code
3. Create virtual environment:
   python -m venv venv

4. Activate:
   venv\Scripts\activate

5. Install dependencies:
   pip install -r requirements.txt

## 🧪 Run Tests
pytest

## 🚀 Run Application
python app.py

## 🤖 CI Pipeline
- Runs automatically on every push
- Performs:
  - Code linting (pylint)
  - Automated testing (pytest)

## ✅ Output
- If tests pass → CI success
- If tests fail → CI fails