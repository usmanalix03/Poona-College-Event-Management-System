Poona College Event Management System
A comprehensive, full-stack web application designed to streamline event management for college students and administrators. Built with a PERN (PostgreSQL, Express.js, React, Node.js) stack, this platform provides role-based access for students and administrators to create, manage, and register for college events.

<!-- Optional: Add a screenshot URL here -->

Key Features
Role-Based Authentication: Separate registration and login flows for Students and Administrators with secure password handling.

Admin Dashboard: Admins can create, edit, and delete events, view registration counts, and see a list of registered students for events they manage.

Student Dashboard: Students can view and edit their profile, see a list of events they are registered for, and browse all upcoming events to register.

Event Registration: Seamless one-click registration for free events.

Mock Payment Gateway: A simulated payment flow for paid events, demonstrating a complete registration process.

Dynamic UI: A modern, dark-themed, and responsive user interface built with custom CSS, featuring blurred backgrounds and smooth transitions.

Secure Backend: A robust API built with Node.js and Express, connected to a PostgreSQL database.

Tech Stack
Frontend: React (with React Router), Axios

Backend: Node.js, Express.js, PostgreSQL (pg library)

Authentication: bcrypt for password hashing

Styling: Custom CSS

Local Setup & Installation
To run this project on your local machine, please ensure you have Node.js and PostgreSQL installed.

1. Clone the repository:

git clone [https://github.com/usmanalix03/your-repo-name.git](https://github.com/usmanalix03/your-repo-name.git)
cd your-repo-name

2. Backend Setup:

# Navigate to the server directory
cd server

# Install dependencies
npm install

# Create a .env file in the /server directory and add your database credentials:
# DB_HOST=localhost
# DB_PORT=5432
# DB_DATABASE=college_events
# DB_USER=event_manager
# DB_PASSWORD=manager@123
# PORT=5000

# Start the server
node server.js

The backend will run on http://localhost:5000.

3. Frontend Setup:

# Navigate to the client directory from the root
cd client

# Install dependencies
npm install

# Run the client development server
npm run start

The frontend will be available at http://localhost:3000.

4. Database Schema:
Connect to your PostgreSQL instance and create a database named college_events. Then, execute the following SQL script to create all the necessary tables and types.

-- Create ENUM for department types
CREATE TYPE department_type AS ENUM (
    'Computer Science',
    'Mathematics',
    'Physics',
    'Chemistry',
    'Biology',
    'Commerce',
    'Arts'
);

-- Table for Approved Student IDs
CREATE TABLE ApprovedStudentIds (
    student_id VARCHAR(255) PRIMARY KEY
);

-- Table for Approved Admin IDs
CREATE TABLE ApprovedAdminIds (
    admin_id VARCHAR(255) PRIMARY KEY
);

-- Table for Users (Students)
CREATE TABLE Users (
    user_id SERIAL PRIMARY KEY,
    full_name VARCHAR(255) NOT NULL,
    student_id VARCHAR(255) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    phone_number VARCHAR(255) NOT NULL,
    reset_password_token VARCHAR(255),
    reset_password_expires TIMESTAMP,
    department department_type
);

-- Table for Admins
CREATE TABLE Admins (
    admin_id SERIAL PRIMARY KEY,
    full_name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    phone_number VARCHAR(255) NOT NULL,
    reset_password_token VARCHAR(255),
    reset_password_expires TIMESTAMP,
    department department_type,
    admin_id_manual VARCHAR(255) UNIQUE
);

-- Table for Events
CREATE TABLE Events (
    event_id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description TEXT NOT NULL,
    start_date DATE NOT NULL,
    start_time TIME,
    end_date DATE NOT NULL,
    end_time TIME,
    location VARCHAR(255) NOT NULL,
    admin_id INT NOT NULL,
    price NUMERIC(10, 2) NOT NULL DEFAULT 0.00,
    CONSTRAINT price_non_negative CHECK (price >= 0),
    CONSTRAINT events_admin_id_fkey FOREIGN KEY (admin_id)
        REFERENCES Admins(admin_id) ON DELETE CASCADE
);

-- Table for Event Registrations
CREATE TABLE EventRegistrations (
    registration_id SERIAL PRIMARY KEY,
    user_id INT NOT NULL,
    event_id INT NOT NULL,
    registration_date TIMESTAMP NOT NULL DEFAULT NOW(),
    CONSTRAINT unique_user_event UNIQUE (user_id, event_id),
    CONSTRAINT eventregistrations_user_id_fkey FOREIGN KEY (user_id)
        REFERENCES Users(user_id) ON DELETE CASCADE,
    CONSTRAINT eventregistrations_event_id_fkey FOREIGN KEY (event_id)
        REFERENCES Events(event_id) ON DELETE CASCADE
);