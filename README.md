# 🏋️ BMI Calculator Web Application

A full-stack BMI (Body Mass Index) Calculator web application built with **PHP**, **MySQL**, **HTML/CSS**, **Bootstrap**, and **JavaScript**. It allows users to register, calculate their BMI, track their history with charts, and get AI-powered health advice through a built-in chatbot.

---

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Database Schema](#database-schema)
- [Installation & Setup](#installation--setup)
- [Usage](#usage)
- [Admin Panel](#admin-panel)
- [Screenshots](#screenshots)

---

## ✨ Features

### User Features
- **User Registration & Login** — Secure sign-up with personal details (name, DOB, gender, city, height, weight)
- **BMI Calculator** — Calculates BMI and classifies it as Underweight, Normal Weight, or Overweight
- **BMI History** — View past BMI records with timestamps
- **BMI Chart** — Visual chart of BMI progress over time
- **User Profile** — View and edit personal profile information
- **Change Password** — Secure password update functionality
- **Forgot Password** — Password recovery flow
- **Diet Plan Page** — Informational diet recommendations based on BMI category
- **Health Insights Page** — General health tips and information
- **Built-in Chatbot** — Answers common BMI and health-related questions

### Admin Features
- **Admin Dashboard** — Overview of system activity
- **Manage Users** — View, edit, and delete registered users
- **Manage BMI Records** — View and delete all BMI records
- **Login Logs** — Track user login activity with timestamps
- **Admin Login** — Separate secure admin authentication

---

## 🛠️ Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Frontend   | HTML5, CSS3, Bootstrap 5, JavaScript |
| Backend    | PHP (Procedural)                    |
| Database   | MySQL / MariaDB                     |
| Libraries  | AOS, Swiper, GLightbox, Bootstrap Icons, Chart.js |
| Server     | Apache (via XAMPP / WAMP)           |

---

## 📁 Project Structure

```
bmi/
├── index.html                  # Landing / Home page
├── login.php                   # User login
├── registration.php            # User registration
├── logout.php                  # Session logout
├── forgot_password.php         # Password recovery
├── change_password.php         # Change password
├── connection.php              # Database connection
├── save_bmi.php                # Save BMI record to DB
├── delete_bmi.php              # Delete a BMI record
│
├── user-index.php              # User dashboard
├── user-profile.php            # User profile page
├── user_edit.php               # Edit user profile
├── bmi-index.php               # BMI calculator page
├── bmi_chart.php               # BMI history chart
├── chart.php                   # Chart data endpoint
├── diet_plan.html              # Diet plan page
├── health-insights.html        # Health insights page
│
├── admin_login.php             # Admin login
├── admin_index.php             # Admin dashboard
├── admin_bmi.php               # Admin: manage BMI records
├── admin_registrations.php     # Admin: manage users
├── delete_user.php             # Admin: delete user
├── delete_log.php              # Admin: delete login log
│
├── chatbot/
│   ├── chatbot.html            # Chatbot UI
│   ├── chatbot.css             # Chatbot styles
│   └── chatbot.js              # Chatbot logic & responses
│
├── forms/
│   ├── contact.php             # Contact form handler
│   └── newsletter.php          # Newsletter form handler
│
├── assets/
│   ├── css/main.css            # Main stylesheet
│   ├── js/main.js              # Main JavaScript
│   ├── img/                    # Images & icons
│   └── vendor/                 # Third-party libraries
│       ├── bootstrap/
│       ├── bootstrap-icons/
│       ├── aos/
│       ├── swiper/
│       ├── glightbox/
│       └── ...
│
├── bmi-style.css               # BMI calculator styles
├── bmi-script.js               # BMI calculator script
├── login.css                   # Login page styles
└── log.txt                     # Application log file
```

---

## 🗄️ Database Schema

The application uses a MySQL database named `bmi` with three tables:

### `registrations` — User accounts
| Column          | Type           | Description                       |
|-----------------|----------------|-----------------------------------|
| id              | INT (PK)       | Auto-increment user ID            |
| full_name       | VARCHAR(100)   | Full name of the user             |
| dob             | DATE           | Date of birth                     |
| age             | INT            | Age                               |
| mobile_number   | VARCHAR(15)    | Contact number                    |
| email           | VARCHAR(100)   | Email address (used for login)    |
| password        | VARCHAR(255)   | Bcrypt hashed password            |
| height          | DECIMAL(5,2)   | Height in cm                      |
| weight          | DECIMAL(5,2)   | Weight in kg                      |
| gender          | ENUM           | male / female / others            |
| city            | VARCHAR(100)   | City                              |
| address         | TEXT           | Full address                      |
| user_type       | VARCHAR(20)    | 'user' or 'admin'                 |
| created_at      | TIMESTAMP      | Registration timestamp            |

### `bmi_records` — BMI calculation history
| Column        | Type         | Description                        |
|---------------|--------------|------------------------------------|
| id            | INT (PK)     | Auto-increment record ID           |
| user_id       | INT (FK)     | Reference to registrations.id      |
| user_gender   | VARCHAR(10)  | Gender at time of calculation      |
| weight        | FLOAT        | Weight in kg                       |
| height        | FLOAT        | Height in cm                       |
| bmi           | FLOAT        | Calculated BMI value               |
| category      | VARCHAR(50)  | underweight / normalweight / overweight |
| calculated_at | TIMESTAMP    | When BMI was calculated            |

### `login_logs` — User login activity
| Column     | Type         | Description                        |
|------------|--------------|------------------------------------|
| log_id     | INT (PK)     | Auto-increment log ID              |
| user_id    | INT (FK)     | Reference to registrations.id      |
| user_type  | VARCHAR(20)  | 'user' or 'admin'                  |
| email      | VARCHAR(255) | Email used for login               |
| login_date | TIMESTAMP    | Login timestamp                    |

---

## ⚙️ Installation & Setup

### Prerequisites
- [XAMPP](https://www.apachefriends.org/) or [WAMP](https://www.wampserver.com/) installed
- PHP 8.x
- MySQL / MariaDB

### Steps

1. **Clone or download the repository**
   ```bash
   git clone https://github.com/your-username/bmi-calculator.git
   ```

2. **Move the project to your server root**
   - For XAMPP: `C:/xampp/htdocs/bmi/`
   - For WAMP: `C:/wamp64/www/bmi/`

3. **Start Apache and MySQL** from your XAMPP/WAMP control panel.

4. **Create the database**
   - Open [phpMyAdmin](http://localhost/phpmyadmin)
   - Create a new database named `bmi`
   - Click **Import**, select `bmi.sql`, and click **Go**

5. **Configure the database connection**

   Open `connection.php` and update if needed:
   ```php
   $conn = mysqli_connect("localhost", "root", "", "bmi");
   ```

6. **Run the application**

   Open your browser and go to:
   ```
   http://localhost/bmi/
   ```

---

## 🚀 Usage

1. Visit the home page at `http://localhost/bmi/`
2. Click **Register** to create a new user account
3. Log in with your email and password
4. Navigate to the **BMI Calculator** to enter your weight and height
5. View your **BMI History** and progress chart
6. Explore the **Diet Plan** and **Health Insights** pages
7. Use the **Chatbot** for quick health Q&A

---

## 🔐 Admin Panel

Access the admin panel at:
```
http://localhost/bmi/admin_login.php
```

The admin panel provides:
- A dashboard with an overview of users and activity
- Full list of registered users with edit/delete options
- All BMI records across users
- Login logs showing login history for each user

> **Note:** To create an admin account, set `user_type = 'admin'` in the `registrations` table directly via phpMyAdmin.

---

## 📌 Notes

- Passwords are hashed using PHP's `password_hash()` with the `bcrypt` algorithm.
- The chatbot is client-side only and uses a predefined set of Q&A responses in `chatbot.js`.
- BMI categories used: **Underweight** (< 18.5), **Normal Weight** (18.5–24.9), **Overweight** (≥ 25).

---

## 📄 License

This project is intended for educational purposes.
