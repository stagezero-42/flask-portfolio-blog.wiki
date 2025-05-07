# Welcome to the flask-portfolio-blog wiki!
## Project Overview

This application serves as a template and starting point for a personal website featuring:
* A portfolio section to display projects.
* A blog section for articles and posts.
* A clean, modular structure for easy expansion.

## Features

* Flask application factory pattern.
* Modular design using Blueprints (`main` blueprint for core content).
* Database integration with Flask-SQLAlchemy.
* Database migrations with Flask-Migrate.
* Form handling with Flask-WTF (including CSRF protection).
* Environment-based configuration.
* Basic error handling (404, 500).
* Static file serving (CSS, JS, images).
* Jinja2 templating with a base layout.

### Running the Application

1.  **Using the Flask CLI (recommended for development):**
    ```bash
    flask run
    ```
    The application will typically be available at `http://127.0.0.1:5000/`.
    The `.flaskenv` file sets `FLASK_APP=run.py` and `FLASK_DEBUG=1`.


## Project Structure



