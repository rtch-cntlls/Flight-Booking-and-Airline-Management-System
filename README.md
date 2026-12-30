# Skyline – Flight Booking and Airline Management System

Skyline is a full-stack web application for managing flight reservations and airline operations. It provides features for flight scheduling, seat management, fare management, and booking administration.

This academic project was developed in 2024 using Laravel, Blade, and Bootstrap 5.

## 📌 Project Information

| **Detail** | **Description** |
|---|---|
| Project Category | Full-Stack Web Application |
| Application | Flight Booking and Airline Management System |
| Developed | 2024 |
| Platform | Web Application |

## Technology Stack

| Technology | Purpose |
|---|---|
| ![Laravel](https://img.shields.io/badge/Laravel-F53003?style=flat&logo=laravel&logoColor=white) | Backend framework |
| ![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white) | Programming language |
| ![Blade](https://img.shields.io/badge/Blade-FF2D20?style=flat&logo=laravel&logoColor=white) | Templating engine |
| ![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat&logo=bootstrap&logoColor=white) | UI components and layout |
| ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white) | Custom styling |
| ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) | Frontend functionality |
| ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white) | Database management |

## Features

- **Flight Booking Management** – Manage flight reservations and booking details.
- **Cabin Seating Management** – Manage cabin layouts and passenger seat assignments.
- **Fare and Yield Management** – Manage flight fares and pricing.
- **Flight Scheduling** – Manage flight schedules and operations.
- **Airline Dashboard** – View and manage airline operations.
- **Reservation Management** – Monitor and manage passenger reservations.

## Getting Started

Follow these instructions to set up and run the project locally.

### Prerequisites

Make sure you have the following installed:

- [PHP](https://www.php.net/) 8.3 or later
- [Composer](https://getcomposer.org/)
- [MySQL](https://www.mysql.com/)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/rtch-cntlls/skyline.git
   ```

2. Navigate to the project folder:

   ```bash
   cd skyline
   ```

3. Install PHP dependencies:

   ```bash
   composer install
   ```

4. Create the environment file:

   ```bash
   cp .env.example .env
   ```

5. Generate the application key:

   ```bash
   php artisan key:generate
   ```

6. Create a MySQL database and update your `.env` file:

   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=your_database
   DB_USERNAME=your_username
   DB_PASSWORD=your_password
   ```

7. Run database migrations:

   ```bash
   php artisan migrate
   ```

8. Start the development server:

   ```bash
   php artisan serve
   ```

9. Open the application in your browser:

   [http://127.0.0.1:8000](http://127.0.0.1:8000)
