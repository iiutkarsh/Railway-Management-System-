# Railway Reservation System

A database-driven Railway Reservation System built with **Python**, **MySQL**, and a web frontend prototype (**HTML, CSS, JavaScript**). Developed as a B.Tech Computer Science and Engineering mini project (December 2024) to streamline user account management, ticket booking, reservation lookups, and cancellations.

## Features

* **User Account Management:**

  * **Sign Up:** Register new passenger accounts with personal details (`user_name`, `first_name`, `last_name`, `phone_number`, `gender`, `dob`, `age`) and duplicate username checks.

  * **Sign In:** Authenticate existing users against the MySQL database.

  * **Delete Account:** Remove registered user accounts after credential verification.

* **Ticket Reservation Services:**

  * **Book Tickets:** Reserve tickets with passenger details, source/destination stations, and validated future travel dates (`YYYY-MM-DD`).

  * **Check Tickets:** View all booked tickets linked to a 10-digit phone number in a formatted table.

  * **Cancel Tickets:** Cancel existing reservations associated with a registered phone number.

* **Web Interface Prototype:** Includes `index.html` with interactive Sign In, Sign Up, and Delete Account views designed to connect to Flask API endpoints (`/api/signin`, `/api/signup`, `/api/delete_account`).

## Tech Stack

* **Backend:** Python 3 (`mysql-connector-python`, Flask)

* **Database:** MySQL / MySQL Workbench

* **Frontend Prototype:** HTML5, CSS3, Vanilla JavaScript

## Project Structure

```
Railway-Management-System-/
├── MINI PROJECT NEW.pdf     # Project synopsis report (B.Tech CSE)
├── Railways_data.sql        # MySQL database schema and sample queries
├── railway reservation.py   # Main Python CLI application with MySQL integration
├── index.html               # Web frontend prototype for account management
├── rough.py                 # Working backup copy of the Python script
└── tempCodeRunnerFile.py    # Temporary runner file

```

## Database Setup

1. Ensure **MySQL Server** is installed and running locally.

2. Create the `railways` database and required tables by executing the schema in `Railways_data.sql`:

```
CREATE DATABASE IF NOT EXISTS railways;
USE railways;

CREATE TABLE user_account (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_name VARCHAR(100) NOT NULL UNIQUE,
    password VARCHAR(100) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    phone_number VARCHAR(10),
    gender ENUM('M', 'F', 'N') DEFAULT 'N',
    dob DATE,
    age INT
);

CREATE TABLE tickets (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    phone VARCHAR(10) NOT NULL,
    age INT NOT NULL,
    gender ENUM('M', 'F', 'N') DEFAULT 'N' NOT NULL,
    from_destination VARCHAR(100) NOT NULL,
    to_destination VARCHAR(100) NOT NULL,
    travel_date DATE NOT NULL
);

```

## Getting Started

### Prerequisites

* Python 3.x

* MySQL Server

### Installation & Running

1. **Clone the repository:**

   ```
   git clone https://github.com/iiutkarsh/Railway-Management-System-.git
   cd Railway-Management-System-
   
   ```

2. **Install required Python packages:**

   ```
   pip install mysql-connector-python flask
   
   ```

3. **Configure database credentials:**
   Update the `connect_database()` function in `railway reservation.py` with your local MySQL username and password:

   ```
   def connect_database():
       return mysql.connector.connect(
           host='localhost',
           user='your_mysql_user',
           passwd='your_mysql_password',
           database='railways'
       )
   
   ```

4. **Run the application:**

   ```
   python "railway reservation.py"
   
   ```

## Contributors

Submitted to **Er. Subodh Sharma** — *Department of Computer Science and Engineering, Institute of Engineering and Technology, Vivekanand Campus, DBRAU, Agra*

* **Utkarsh Srivastava** (`2309005370088`) — [GitHub](https://github.com/iiutkarsh)

* **Abhay Kumar Maurya** (`2309005370002`)

* **Jitesh Kumar Rana** (`2309005370043`)

* **Pratyush Kumar Nishad** (`2309005370061`)

* **Shiv Kumar** (`2309005370074`)