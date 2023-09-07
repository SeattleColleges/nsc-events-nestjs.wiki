# Installation

Follow these steps to set up the project on your local machine:

## Prerequisites
- Node.js (v18.x or higher)
- npm (v6.x or higher)
- MongoDB (v4.x or higher)

## Steps

1. **Clone the Repository**
    ```bash
    git clone https://github.com/SeattleColleges/nsc-events-nestjs.git
    ```

2. **Navigate to Project Directory**
    ```bash
    cd nsc-events-nestjs
    ```

3. **Install Dependencies**
    ```bash
    npm install
    ```

4. **Environment Variables**
    - Copy `.env.sample` to `.env`
    - Update the variables in `.env` as per your local setup

5. **Database Setup**
    - Start your MongoDB instance
    - Update `DATABASE_URL` in `.env`

6. **Run the Application**
    ```bash
    npm run start
    ```

Your application should now be running at `http://localhost:3000`.

