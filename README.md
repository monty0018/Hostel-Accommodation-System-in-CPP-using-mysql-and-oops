Hostel Accommodation System

A C++ application for managing hostel bed reservations with MySQL database integration.

Features

- MySQL database connectivity for persistent storage
- Hostel management (add, view hostels)
- Bed reservation system
- Real-time availability tracking
- Simple console-based interface

Prerequisites

- MySQL Server installed and running
- MySQL C Connector libraries
- C++ compiler (supporting C++11 or later)
- Windows OS (due to Sleep() function usage)

Installation

1. Clone this repository
2. Create a MySQL database named "mydb"
3. Create a table with:
   ```sql
   CREATE TABLE hostel (
     Name VARCHAR(50),
     Bed INT,
     Fee INT
   );
