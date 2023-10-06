# Configuration

This section outlines the necessary configurations to get the application up and running effectively.

## Environment Variables

The `.env` file contains various settings that you can modify according to your needs. Here are some key variables along with example values:

- `MONGODB_URI`: URL for connecting to the MongoDB database.
  - Example: `mongodb+srv://username:password@cluster.example.net/db_name`
- `JWT_SECRET`: Secret key for JWT authentication.
  - Example: `your-secret-key`
- `JWT_EXPIRES`: JWT token expiration time.
  - Example: `3d`

> **Note**: The example values are for demonstration purposes. Replace them with your own values.

## Database Configuration

The application uses MongoDB as its database. Make sure to update the `MONGODB_URI` in the `.env` file to point to your MongoDB instance for working in your local development environment. You can use a local MongoDB database or MongoDB Atlas cloud setup.

## Authentication Configuration

The `AuthModule` is responsible for authentication. It uses JWT for token-based authentication. Update the `JWT_SECRET` and `JWT_EXPIRES` in the `.env` file for added security and token expiration settings.

