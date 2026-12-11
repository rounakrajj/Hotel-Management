# Hotel Management System

A Java-based, menu-driven Hotel Management System designed to manage hotel operations efficiently. The application allows users to manage customer details, book rooms, order food, check room availability, and generate bills.

## Features

- **Customer Management:** Store and manage customer details.
- **Room Booking:** Book rooms across four different room categories.
- **Room Availability:** Check available rooms and view their features.
- **Food Ordering:** Order food for specific rooms.
- **Room Checkout:** Unbook rooms and generate the final bill.
- **File Handling:** Store customer details, room bookings, and food orders in files to preserve data between program executions.
- **Multithreading:** Perform file-writing operations in a separate thread.
- **Exception Handling:** Handle unexpected errors and prevent booking of already occupied rooms using user-defined exceptions.

## Concepts Used

- Classes and Objects
- Inheritance
- ArrayList
- Interfaces
- File Handling with Objects
- Multithreading
- User-Defined Exceptions
- Exception Handling

## How It Works

The application runs through a menu-driven interface and continues until the user chooses to exit.

It saves the current hotel information when the program exits and retrieves the previously stored information when restarted, ensuring data persistence.

## Technologies Used

- Java
- Object-Oriented Programming (OOP)
- Java File Handling
- Multithreading

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/rounakrajj/Hotel-Management.git
   ```

2. Navigate to the project directory.

3. Compile the Java source files:

   ```bash
   javac *.java
   ```

4. Run the main class:

   ```bash
   java Hotel
   ```

   Replace `Hotel` with the actual main class name if different.

