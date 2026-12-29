# Task Management System API

An Express and PostgreSQL test assignment covering email confirmation, cookie-based authentication and task management. A task has a title, description, integer priority, due date and completion flag.

## Local setup

Install Node.js and npm, create a disposable PostgreSQL database and set the following values in a local `.env` file.

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string. [The connection module](db/configuration.js) appends `?sslmode=no-verify`. Review TLS settings before using a remote database. |
| `EMAIL`, `EMAIL_PASSWORD` | Test Gmail sender credentials used by Nodemailer |
| `JWT_SECRET_KEY` | Private signing secret |
| `PORT` | Optional HTTP port, default `3000` |

Run `npm ci` and `npm start`. Sequelize synchronizes the models on startup.

## Create a first task

Use an HTTP client that retains cookies. Send JSON bodies to `http://localhost:3000`.

1. `POST /auth/signup` with `username`, `email` and `password`.
2. `PUT /auth/confirm` with `username` and the emailed `confirmCode`.
3. `POST /auth/signin` with `username` and `password`. Keep the `JWToken` cookie.
4. `POST /task/createTask` with a body like this one.

```json
{
  "title": "Review draft",
  "description": "Check the installation instructions",
  "priority": 2,
  "date": "2030-04-15T12:00:00Z"
}
```

## Updating tasks

[The task router](routes/taskRouter.js) identifies tasks by `title`. Use distinct titles in test data. `GET /task/done` and `GET /task/notDone` change completion state and expect a JSON request body containing the title. Some clients drop GET bodies.

Use `PUT /task/editTask` to edit and `DELETE /task/deleteTask` to remove a task. The current `updatePriority` branch writes to the description, so check the saved record after editing. Sign out with `GET /auth/signout`.
