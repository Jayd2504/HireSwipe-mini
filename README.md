
# HireSwipe – Job Seeker & Employer Portal

HireSwipe is a web-based job portal developed using PHP, MySQL, HTML, CSS, and JavaScript. It provides a platform where job seekers can discover job opportunities and employers can find suitable candidates.

The platform includes role-based registration, profile management, job posting, swipe-based job and candidate discovery, application management, and interview scheduling.

## 🚀 Features

### 👨‍💼 Job Seeker
- User registration and login
- Job seeker onboarding and profile management
- Browse available job opportunities
- Swipe left to reject and right to express interest
- View job details
- Manage applications and invitations
- View and manage interview details
- Notifications and account management

### 🏢 Employer
- Employer registration and company onboarding
- Company profile management
- Post and manage job vacancies
- Discover potential candidates
- Swipe left to reject and right to express interest
- Manage candidate applications
- Schedule and manage interviews
- Notifications and account management

### ⚙️ General Features
- Role-based authentication
- Separate dashboards for job seekers and employers
- Responsive user interface
- Interactive swipe functionality
- MySQL database integration
- User-friendly navigation

## 🛠️ Technologies Used

- **Frontend:** HTML5, CSS3, JavaScript
- **Backend:** PHP
- **Database:** MySQL
- **Development Environment:** XAMPP
- **Database Management:** phpMyAdmin

## 📁 Project Structure

```text
HireSwipe/
│
├── app/
│   ├── layout.php
│   ├── bootstrap.php
│   └── footer.php
│
├── config/
│   ├── config.php
│   └── database.php
│
├── database/
│   └── schema.sql
│
├── public/
│   ├── index.php
│   ├── assets/
│   │   ├── style.css
│   │   └── app.js
│   └── uploads/
│
└── README.md
```

## 💻 Installation & Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash

```

### 2. Move Project to XAMPP

Copy the project folder into:

```text

```

### 3. Start XAMPP

Open XAMPP Control Panel and start:

- Apache
- MySQL

### 4. Create the Database

1. Open phpMyAdmin.
2. Create a new database.
3. Import the `database/schema.sql` file.
4. Make sure the database name matches your configuration.

### 5. Configure Database Connection

Open:

```text
config/database.php
```

Update the database credentials according to your local MySQL configuration.

### 6. Run the Project

Open your browser and visit:

```text
http://localhost/HireSwipe/public/
```

## 📌 Project Objectives

- To simplify the job search process.
- To help employers discover suitable candidates.
- To provide an interactive job discovery experience.
- To manage job applications and interview processes efficiently.
- To provide separate experiences for job seekers and employers.

## 🔮 Future Improvements

- Email notifications
- Advanced job search and filtering
- Real-time chat between employers and job seekers
- Resume upload and management
- Improved analytics and reporting
