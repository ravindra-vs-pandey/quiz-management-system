# QuizMaster
A Flask and MySQL quiz management app with separate teacher and student workflows. Teachers create multiple choice quizzes and share access codes; students join a quiz and receive a score after submission.
## Features
- Teacher and student registration and sign in
- Create quizzes with questions, answer choices, and marks
- Join quizzes with a shareable code
- Submit answers and view calculated results
- Role-specific dashboards built with Flask templates
## Stack
- Python and Flask
- MySQL
- HTML, CSS, and JavaScript
## Run locally
1. Clone this repository and create a Python virtual environment.
2. Install Flask and the MySQL connector imported by `app.py`. This repository does not currently include a dependency file, so confirm the imports before installing packages.
3. Create the MySQL database and tables expected by the SQL statements in `app.py`. Configure the local database connection in the application. Keep real credentials out of Git.
4. Start the app with `python app.py`, then open `http://127.0.0.1:5000`.
## Repository layout
- `app.py` — Flask routes and application logic
- `templates/` — authentication, dashboards, and quiz pages
- `static/` — frontend assets
A dependency file, documented environment variables, and automated tests would make the project easier to install and review.
