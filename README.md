# Student Registration and Management System

This project is a **Student Registration and Management System** developed using **Python and Tkinter**.  
It is a desktop-based application that helps manage student accounts, login, and basic student information in an organized way.

This project was built as part of my learning process to understand GUI development, database handling, and application flow in Python.

## Project Overview

The system provides two main interfaces:

- **Student Portal**
- **Admin Portal**

It allows students to create accounts, log in, and manage their details, while admins can manage student records from the admin side.

The project uses **SQLite** for storing data and **Tkinter** for building the graphical user interface.

## Folder Structure

```
Student_Registration_Management_System/
│
├── icons
├── temp_data
├── admin_data.py
├── srms_project
├── README.md
├── LICENSE
└── .gitignore
```

## Features

### Student Features

- Student account creation (sign up)
- Secure login using Student ID and password
- View personal details
- Update personal information
- Change account password
- Recover password using registered email
- Generate and save student ID card
- Delete account if required

### Admin Features

- Admin login
- View and manage student records
- Add new student accounts
- Access student details from the dashboard

## Technologies Used

- Python
- Tkinter (GUI)
- SQLite (Database)
- PIL (Image handling)
- SMTP (Email for password recovery)

## Project Structure

The project is divided into multiple Python files, each handling a specific part of the system such as:

- Login pages
- Dashboards
- Account creation
- Database operations
- Utility and configuration data

This modular structure makes the code easier to understand and maintain.

## Purpose of the Project

The main goal of this project was to:

- Learn GUI development using Tkinter
- Understand how user authentication works
- Practice database integration in Python
- Build a complete, working desktop application

This project helped me gain confidence in handling larger Python programs and understanding how different components work together.

## Install dependencies

1. Clone this repository:

```
git clone https://github.com/sdkrmehta/student-registration-and-management-system.git
cd student-registration-and-management-system
```

2. Install dependencies:

```
pip install -r requirements.txt
```

3. Set up email configuration:
   Open admin_data.py and set:

```
my_email = 'email_here'
my_password = 'password_here'
```

## Author

Suraj Deep Kumar Mehta
