# Database Schema

This section describes the database schema used in the application. The application uses MongoDB as its database.

## Collections

### Activity Collection (`events`)

| Field             | Type        | Description                              |
|-------------------|-------------|------------------------------------------|
| `_id`             | ObjectId    | Unique identifier for the activity       |
| `createdByUser`   | ObjectId    | ID of the user who created the activity  |
| `eventTitle`      | String      | Title of the activity                    |
| `eventDescription`| String      | Description of the activity              |
| `eventCategory`   | String      | Category of the activity                 |
| `eventDate`       | Date        | Date of the activity                     |
| `eventStartTime`  | String      | Start time of the activity               |
| `eventEndTime`    | String      | End time of the activity                 |


> See src/activity/schemas/activity.schema.ts for the complete object

### User Collection (`users`)

| Field             | Type        | Description                              |
|-------------------|-------------|------------------------------------------|
| `_id`             | ObjectId    | Unique identifier for the user           |
| `name`            | String      | Username                                 |
| `email`           | String      | Email address                            |
| `password`        | String      | Hashed password                          |
| `role`            | Enum        | User's role for RBAC                     |

