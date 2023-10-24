# API Endpoints

This section provides a comprehensive list of the API endpoints available in the application, along with their descriptions.

## Activity Controller (`/events`)

- `GET /events`: Fetch all activities.
- `GET /events/find/:id`: Fetch a specific activity by its ID.
- `POST /events/new`: Create a new activity.
- `PUT /events/update/:id`: Update an existing activity by its ID.
- `DELETE /events/remove/:id`: Delete an activity by its ID.

## User Controller (`/user`)

> **Note**: These endpoints are currently commented out in the codebase.

- `POST /users/new`: Add a new user.
- `GET /users`: Fetch all users.
- `GET /users/find/:id`: Fetch a specific user by their ID.
- `GET /users/email/:email`: Fetch a user by their email.
- `PUT /users/update/:id`: Update an existing user by their ID.

## Auth Controller (`/auth`)

- `GET  /auth/login`: Authenticate a user and return a JWT token.
- `POST /auth/signin`: Register a new user.
- `POST /auth/refresh-token`: Refresh an existing JWT token. (TBD)
- `POST /auth/logout`: Log out and invalidate the JWT token. (TBD)

