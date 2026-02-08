# week-1-django-rest – Django REST API

This repository contains an isolated version of a Django REST Framework API,
created specifically for deployment and production-oriented workflows.

The project was extracted from a broader study repository in order to keep
the deployment process clean, focused, and closer to a real-world scenario.

👉 The full learning context, notes, and weekly progress for this project
are available in the main study repository:
https://github.com/FernandaIshida/dev-journey

## Tech Stack
* Python 3.11
* Django
* Django REST Framework
* SQLite (development)
* AWS EC2 (deployment)

## 1. Running Locally

Clone the repository:
git clone https://github.com/FernandaIshida/week-1-django-rest.git
cd week-1-django-rest


## 2. Create and activate a virtual environment:

python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows


## 3. Install dependencies:

pip install -r requirements.txt


## 4. Apply migrations:

python manage.py migrate


## 5. Run the development server:

python manage.py runserver

The API will be available at:
http://localhost:8000/

# Deployment Overview (AWS EC2)

This project was prepared and deployed following a real deployment workflow.

The deployment process includes:

* Configuration of the project for production, ensuring all dependencies and environment settings are properly defined.

* Creation of an AWS EC2 instance to host the application.

* Deployment of the API to the EC2 instance, transferring the required files and validating that the application runs correctly in the server environment.

* Database migration and population with the necessary data for the application
to function as expected.

* Use of the screen tool to run the application in the background, ensuring
that the service continues running even after closing the SSH session.

This approach simulates a real-world backend deployment scenario.

## Notes

This repository exists solely to support deployment and integration scenarios.

The complete learning journey, experiments, and additional exercises
are maintained in the main repository:
https://github.com/FernandaIshida/dev-journey

The project structure and separation were intentional to keep the deployment
workflow clean and focused.
