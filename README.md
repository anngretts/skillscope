This is my copy of a team project built with three other developers during the Vali-IT bootcamp. Contributors are visible in the commit history.

# SkillScope

A test platform for learners, built as a 3-week team project during a 6-week software development bootcamp (ValiIT!). 
Admins and managers create new tests and new questions. Admins can create new levels and competences. 
Both admin and managers can assign test to the users, and users complete the tests assigned to them. Users can see active tests assigned to them as active and done tests as completed.
Based on that they will either be directed to start the test and afterwards can see their results.

> **Status:** work in progress. Not all planned features are finished (see "Project status" below).

## Features

The platform has three user roles:

- **Admin**: creates tests and questions, links questions to levels and competencies, adds competencies and levels, invites users and managers, and can see all users of the platform.
- **Manager**: creates and assigns tests, creates questions, completes tests assigned to them, invites and manages users, creates groups and adds users to them.
- **User**: sees a dashboard and the tests assigned to them, and can complete them.

## Tech stack

- **Backend:** Java 21, Spring Boot 4.x, Gradle, PostgreSQL
- **Frontend:** Vue 3, Vite, Vue Router, Pinia, Axios, Bootstrap, JavaScript, HTML, CSS

## Project structure

```
backend/    Spring Boot REST API
frontend/   Vue 3 + Vite single-page app
docs/       Documentation and database scripts
```

## Getting started

### Requirements

- Java 21
- Node.js 20.19+ or 22.12+
- PostgreSQL (running locally)

### Database

PostgreSQL must be running on localhost with a database named `vali_it`:

```
jdbc:postgresql://localhost:5432/vali_it
```

Run the scripts from `docs/database` in this order:

1. `1_reset_database.sql`: drops and recreates the `testi_platvorm` schema
2. `2_create.sql`: creates all tables
3. `3_import.sql`: inserts the initial data

All tables live in the `testi_platvorm` schema. Connection settings (username, password) are in `backend/src/main/resources/application.properties`.

### Backend

```
cd backend
./gradlew bootRun
```

Other useful commands:
```
./gradlew build    # build the project
./gradlew test     # run tests
```

### Frontend

```
cd frontend
npm install
npm run dev
```

The app runs at http://localhost:8081.

## My contribution

Our team had 4 people and the first week at least was spent on planning, creating the database, mockups in Figma,
creating tasks and dividing them. 
My part of the project coding wise was the following:

- Worked on the login view together with the team in the start of the project to get started. Created a POST request for /login.
- Built the /tests view that shows all tests in the system. Only managers and admin can see this view. I fetched all test data from the backend with a GET API request and built a reusable card component where the test information is viewed. Other views use this component as well.

![TestsView.PNG](docs/images/TestsView.PNG)

- Built the "My tests" view on /my-tests, which reuses the same components but shows only the tests assigned to the logged-in user (GET request tied to the user).

![MyTestsView.PNG](docs/images/MyTestsView.PNG)

- Created the POST endpoint in the backend for creating questions in the question bank. Due to tight timeframe the frontend side of this feature, which at the moment sits in a modal was completed with AI assistance. 

![CreateNewQuestion.PNG](docs/images/CreateNewQuestion.PNG)


## Project status

The core views and role structure are in place. Many planned functionalities are not finished yet, because the project was built in three weeks but it is in progress.

User passwords in the sample data are now hashed and a new user creation hashes the password. At the moment it is only a small step security wise.
The sample data is dummy data only. Do not use real passwords with this project.

To test this project on your local machine you can access the admin account with the following credentials:
admin (only account that currently is not using an email for login due to faster login while testing)
adminPW3223

What else needs to be finished first off:

User table and handling needs fixes and updates. New users should be only invited via an email link by admin and manager but at the moment they can add the user themselves in their account.

Competence and Levels pages creation

Assigning tests to a user

A page to view your test results and score.

