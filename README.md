# SmartSolar – Solar Energy Management System

## About the Project

SmartSolar is a web-based solar energy management application developed using Python Flask. It provides pages and tools related to solar system registration, energy monitoring, savings calculations, analytics, government subsidies, and environmental impact.

The application includes user authentication and uses a relational database through Flask-SQLAlchemy.

## Features

- **User Authentication:** Login and registration pages.
- **Solar System Registration:** Enter solar installation details such as system capacity, installation year, panel type, and meter IDs.
- **Dashboard:** View solar generation, grid consumption, exported energy, and monthly savings information.
- **Solar Calculator:** Access the solar calculation page.
- **Analytics:** View the analytics section.
- **Savings:** JavaScript functionality for savings-related information.
- **Subsidy Information:** Access the subsidy section.
- **Environmental Impact:** View information related to environmental benefits.
- **Gamification and Leaderboard:** Access points and leaderboard pages.
- **User Profile:** Access the profile page.

> Note: The project contains the pages and front-end scripts listed above. Some dashboard values in the current Flask code are sample values.

## Technologies Used

- **Backend:** Python, Flask
- **Database ORM:** Flask-SQLAlchemy
- **Database connectivity:** PyMySQL
- **Frontend:** HTML, CSS, JavaScript
- **Template engine:** Jinja2
- **Password security:** Werkzeug password hashing
- **Database:** MySQL (configured in the application)

## Project Structure

```text
SmartSolar_Project/
├── requirements.txt
├── activate venv.txt
└── Solar_Project/
    ├── app.py
    ├── instance/
    │   └── smartsolar.db
    ├── static/
    │   ├── css/
    │   │   └── style.css
    │   └── js/
    │       ├── analytics.js
    │       ├── calculator.js
    │       ├── dashboard.js
    │       ├── gamification.js
    │       ├── impact.js
    │       ├── main.js
    │       └── savings.js
    └── templates/
        ├── analytics.html
        ├── base.html
        ├── calculator.html
        ├── dashboard.html
        ├── gamification.html
        ├── impact.html
        ├── index.html
        ├── leaderboard.html
        ├── login.html
        ├── profile.html
        ├── register-install.html
        ├── register-solar.html
        ├── register-type.html
        └── subsidy.html
```

## Requirements

Make sure you have installed:

- Python 3
- MySQL Server
- pip (Python package manager)
- A code editor such as Visual Studio Code

## Installation and Setup

### 1. Clone the repository

```bash
git clone <repository-url>
```

Or download and extract the project ZIP file.

### 2. Open the project folder

Open the `SmartSolar_Project` folder in Visual Studio Code or your preferred editor.

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

**Windows (Command Prompt):**

```bash
venv\Scripts\activate
```

**Windows (PowerShell):**

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install dependencies

From the project root folder, run:

```bash
pip install -r requirements.txt
```

### 6. Configure MySQL

1. Start your MySQL server.
2. Create a database named `smart_solar_advisor`.
3. Open `Solar_Project/app.py`.
4. Configure `SQLALCHEMY_DATABASE_URI` with your own MySQL username, password, host, and database name.

Example format:

```python
app.config['SQLALCHEMY_DATABASE_URI'] = (
    'mysql+pymysql://YOUR_USERNAME:YOUR_PASSWORD@localhost/smart_solar_advisor'
)
```

Do not upload real database passwords, secret keys, or other credentials to GitHub. Use environment variables for sensitive configuration before publishing or deploying the application.

The application calls `db.create_all()` when it starts, which creates missing tables based on the models. It does not automatically create the MySQL database itself.

### 7. Run the application

From the project root folder:

```bash
cd Solar_Project
python app.py
```

### 8. Open the application

Visit the following address in your browser:

```text
http://127.0.0.1:5000/
```

## Database Models

The Flask application defines the following database models:

- `User`
- `Location`
- `ElectricityUsage`
- `SolarSystem`
- `SolarGeneration`
- `InstallationCost`
- `FinancialAnalysis`
- `EnvironmentalImpact`

These models store user details, electricity usage, solar system information, generation data, installation costs, financial analysis, and environmental impact information.

## Application Pages

| Page | Route |
|---|---|
| Home | `/` |
| Dashboard | `/dashboard` |
| Analytics | `/analytics` |
| Calculator | `/calculator` |
| Gamification | `/gamification` |
| Leaderboard | `/leaderboard` |
| Profile | `/profile` |
| Subsidy | `/subsidy` |
| Environmental Impact | `/impact` |
| Login | `/login` |
| Solar Registration | `/register-solar` |
| Installation Registration | `/register-install` |

## Dependencies

The project dependencies are listed in `requirements.txt`:

- Flask
- Flask-SQLAlchemy
- Werkzeug
- PyMySQL
- cryptography

Install them using:

```bash
pip install -r requirements.txt
```

## Future Improvements

- Move database credentials and the Flask secret key into environment variables.
- Add input validation and stronger account registration/password handling.
- Connect dashboard charts to actual solar generation and electricity usage records.
- Add automated tests and deployment configuration.

## Author

Developed as a SmartSolar project.

---

**SmartSolar – Making Solar Energy Management Smarter.**
