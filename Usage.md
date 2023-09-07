# Usage

## Starting the Application

After installation and configuration, start the application with the following command:

```bash
npm run start:dev
```

Your application should now be running at `http://localhost:3000`.



## API Endpoints

### Activity Controller (/events)
- **Get All Activities**: GET /events
- **Find Activity by ID**: GET /events/find/:id
- **Add New Event**: POST /events/new
- **Update Activity by ID**: PUT /events/update/:id
- **Delete Activity by ID**: DELETE /events/remove/:id

### User Controller (/user) [Commented Out]
- **Add User**: POST /user/add
- **Get All Users**: GET /user
- **Get User by ID**: GET /user/:id
- **Get User by Email**: GET /user/email/:email
- **Update User**: PUT /user/update/:id

## Auth Controller (/auth)
- **Login**: POST /auth/login
- **Sign-up**: POST /auth/signup
- **Refresh Token**: POST /auth/refresh-token (TBD)
- **Logout**: POST /auth/logout (TBD)

> To authenticate, use the /auth/login endpoint to receive a JWT token. Include this token in the Authorization header for subsequent requests.

### Examples Using Postman

#### Sign-up
1. Open Postman.
2. Set the request type to POST.
3. Enter the URL http://localhost:3000/auth/signup.
4. Under Body, choose raw and JSON (application/json).
5. Enter the JSON data, e.g., {"name": "new_username", "email": "new_email", "password": "new_password", "role": "user_role"}.
6. Send the request.

#### Login
1. Open Postman.
2. Set the request type to POST.
3. Enter the URL http://localhost:3000/auth/login.
4. Under Body, choose raw and JSON (application/json).
5. Enter the JSON data, e.g., {"email": "your_email", "password": "your_password"}.
6. Send the request.

### Fetching All Activities
1. Open Postman.
2. Set the request type to GET.
3. Enter the URL http://localhost:3000/events.
4. This route is unguarded so it doesn't require AUTHORIZATION in the header
5. Send the request.

### Creating a New Activity
1. Open Postman.
2. Set the request type to POST.
3. Enter the URL http://localhost:3000/events/new.
4. Under Headers, set Authorization to Bearer YOUR_JWT_TOKEN.
5. Under Body, choose raw and JSON (application/json).
6. Enter the JSON data, e.g., ```bash {
    "eventCreatorId": "64f6b79583e4cdccda1a02b2",
    "eventTitle": "Sample Event",
    "eventDescription": "description",
    "eventCategory": "Tech",
    "eventDate": "2023-08-15",
    "eventStartTime": "10:00 AM",
    "eventEndTime": "1:00 PM",
    "eventLocation": "123 Main Street, City",
    "eventCoverPhoto": "https://ourCloudStorage.com/sample-event.photo.png",
    "eventHost": "Sample Organization",
    "eventWebsite": "https://example.com/sample-event",
    "eventRegistration": "Register at https://example.com/registration",
    "eventCapacity": "100",
    "eventCost": "$10",
    "eventTags": ["Tech", "Conference", "Networking"],
    "eventSchedule": "10:00 AM - Registration\n11:00 AM - Keynote\n12:00 PM - Lunch\n2:00 PM - Workshops\n4:00 PM - Closing Remarks",
    "eventSpeakers": ["John Doe", "Jane Smith"],
    "eventPrerequisites": "None",
    "eventCancellationPolicy": "Full refund if canceled at least 7 days before the event.",
    "eventContact": "club@email.com",
    "eventSocialMedia": {
        "facebook": "https://www.facebook.com/sampleevent",
        "twitter": "https://twitter.com/sampleevent",
        "instagram": "https://www.instagram.com/sampleevent",
        "hashtag": "#SampleEvent2023"
    },
    "eventPrivacy": null,
    "eventAccessibility": "Wheelchair accessible venue."
}```
7. Send the request.

