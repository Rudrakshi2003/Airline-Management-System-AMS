# Airline Management System (AMS)

## Description

The Airline Management System (AMS) is a Java-based desktop application built using Swing for the graphical user interface (GUI). It allows users to book airline seats and administrators to view all bookings. The application connects to an Oracle database to store and retrieve reservation data, including seat number, passenger name, age, email, source, and destination.

This project demonstrates basic CRUD operations (Create, Read) in a database-driven application, with a simple authentication mechanism for admin access.

## Features

- **User Interface**: Intuitive Swing-based GUI with separate interfaces for admin and user roles.
- **Admin Access**: Password-protected admin panel to view all existing bookings.
- **Seat Booking**: Users can book seats by entering details like seat number, name, age, email, source, and destination.
- **Database Integration**: Uses Oracle JDBC to interact with an Oracle database.
- **Data Validation**: Checks for duplicate seat bookings and provides feedback.
- **Error Handling**: Basic error handling for database connections and operations.

## Prerequisites

Before running the application, ensure you have the following installed:

- **Java Development Kit (JDK)**: Version 8 or higher.
- **Oracle Database**: A running Oracle instance (e.g., Oracle XE).
- **Oracle JDBC Driver**: The `ojdbc.jar` file should be placed in the `lib` folder.
- **IDE**: Visual Studio Code with Java extensions, or any Java IDE.

## Database Setup

1. Ensure Oracle Database is running on `localhost:1521/XE`.
2. Create a user with credentials:
   - Username: `SYSTEM`
   - Password: `mysql`
3. The application will automatically create the `AMS` table if it does not exist. The table schema is:

   ```sql
   CREATE TABLE AMS (
       SEATNO NUMBER(5,0) PRIMARY KEY,
       NAME VARCHAR2(25) NOT NULL,
       AGE NUMBER(3,0) NOT NULL,
       EMAIL VARCHAR2(30) NOT NULL,
       SRC VARCHAR2(10) NOT NULL,
       DEST VARCHAR2(10) NOT NULL
   );
   ```

## Installation and Setup

1. **Clone or Download the Project**:
   - Place the project files in a directory, e.g., `d:/AMS`.

2. **Add JDBC Driver**:
   - Download `ojdbc.jar` (Oracle JDBC driver) and place it in the `lib` folder.

3. **Compile the Code**:
   - Open a terminal in the project root (`d:/AMS`).
   - Compile the Java files:
     ```
     javac -cp "lib/*" -d bin src/*.java
     ```

4. **Run the Application**:
   - Execute the main class:
     ```
     java -cp "bin:lib/*" Main
     ```

## Usage

1. **Launch the Application**:
   - Run the command above to start the GUI.

2. **Main Menu**:
   - **Admin**: Enter password "unlock" to access the admin panel, which displays all bookings.
   - **User**: Open the booking form to enter passenger details and book a seat.
   - **Exit**: Close the application.

3. **Booking a Seat**:
   - Enter seat number, name, age, email, source, and destination.
   - Click "Submit" to book. The system checks if the seat is already booked.

4. **Viewing Bookings (Admin)**:
   - After authentication, all bookings are displayed in a text area.

## Project Structure

- `src/`: Contains the source code.
  - `Main.java`: Entry point with GUI setup and event handlers.
  - `Backend.java`: Handles database operations (retrieve and insert data).
  - `DatabaseManager.java`: Manages database table creation.
- `lib/`: Directory for external libraries (e.g., JDBC driver).
- `bin/`: Compiled class files (generated after compilation).
- `README.md`: This file.

## Dependencies

- Java Swing (built-in with JDK).
- Oracle JDBC Driver (`ojdbc.jar`).

## Troubleshooting

- **Database Connection Issues**: Ensure Oracle is running and credentials are correct. Update the JDBC URL, username, and password in `Backend.java` and `DatabaseManager.java` if needed.
- **Compilation Errors**: Verify JDK is installed and `javac` is in PATH. Ensure `lib/ojdbc.jar` exists.
- **Runtime Errors**: Check console for SQL exceptions. Ensure the database user has permissions to create tables and perform queries.

## Contributing

Feel free to fork the repository and submit pull requests for improvements.

## License

This project is for educational purposes. Use at your own risk.
