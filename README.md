# Question App

A Django quiz application for creating timed or scheduled quizzes, serving multiple-choice questions, recording user answers, and ranking participants by score.

## Features

- Create quizzes with start and end dates
- Organize multiple questions under each quiz
- Provide multiple answers per question, with correct-answer flags
- Require Django user authentication before submitting answers
- Award 5 points per recorded correct response
- Display a leaderboard of users and accumulated points
- Include separate administration pages for managing quiz content
- Use the Django admin interface at `/admin/`

## Tech Stack

- Python
- Django 2.2.7
- SQLite3
- HTML templates
- django-bootstrap4 0.1.1
- pytz 2021.3
- sqlparse 0.4.2

## Project Structure

```text
main/                         Quiz application logic
  models.py                   Quiz, question, answer, result, and score models
  views.py                    Index, quiz, success, and administration views
  url.py                      Application routes
  forms.py                    Django form definitions
  today_context_processor.py  Current-date template context
project/                      Django project settings and configuration
  settings.py                 Database, middleware, templates, and installed apps
  urls.py                     Project-level route configuration
  wsgi.py                     WSGI application entry point
templates/main/               User-facing templates
templates/admincomp/          Administration templates
manage.py                     Django command-line entry point
requirements.txt              Python dependencies
```

## Getting Started

### Prerequisites

- Python 3.7 or newer
- `pip`
- `venv` recommended

### Installation

```bash
git clone https://github.com/yazid0al/question-app.git
cd question-app

python -m venv .venv
source .venv/bin/activate
# On Windows: .venv\Scripts\activate

pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open <http://127.0.0.1:8000/> in your browser.

## Available Routes

| Route | Description |
| --- | --- |
| `/` | Quiz list and user leaderboard |
| `/quiz/<question_id>/` | Answer a question |
| `/success/` | Submission confirmation |
| `/administration/` | Quiz administration overview |
| `/administration/quiz/<quiz_id>/` | Questions and answers for a quiz |
| `/admin/` | Django administration interface |

> Authentication is required when submitting quiz answers.

## Database

The project uses SQLite3 by default. Django stores the database in `db.sqlite3` at the repository root.

Before running the application for the first time, create the schema:

```bash
python manage.py migrate
```

## Development

Run Django’s built-in checks:

```bash
python manage.py check
```

Start the development server:

```bash
python manage.py runserver
```

Run tests:

```bash
python manage.py test
```

## Data Model

- `Quiz`: quiz name and optional start/end dates
- `Questions`: a quiz question and its type
- `Answers`: an answer option linked to a question
- `CorrectAnswer`: associates a correct answer with a user submission
- `Points`: stores point totals for each user submission

## Security Notes

The checked-in Django settings contain development-only values, including `DEBUG = True` and a fixed secret key. Replace these values and configure allowed hosts through environment variables before deploying the application.

## License

No license has been specified for this repository.
