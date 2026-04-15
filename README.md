# Train Ticket Booking System

A C++ command-line application for managing train ticket bookings. This system allows users to book train tickets, manage reservations, and handle user information securely.

## Features

- **User Management**: Register and manage user profiles with Aadhar card verification
- **Train Booking**: Book train tickets by specifying train ID, name, source, and destination stations
- **Booking Management**: 
  - Book train tickets
  - Cancel existing bookings
  - View booking details
- **Data Persistence**: All bookings and user data are saved to JSON files for persistent storage
- **Template-based Design**: Generic booking service supporting multiple transport types

## Project Structure

```
ticketcpp/
├── main.cpp                 # Main entry point for the application
├── Makefile                 # Build configuration
├── db.json                  # Database file for storing bookings (JSON)
├── entities/
│   ├── train.hpp           # Train entity definition
│   ├── user.hpp            # User entity definition
│   └── vehicle.hpp         # Vehicle entity definition
├── service/
│   ├── bookingService.hpp  # Booking service interface and implementation
│   ├── bookingService.cpp  
│   ├── fileIO.hpp          # File I/O operations for data persistence
│   └── fileIO.cpp
└── external/
    └── json.hpp            # JSON library for handling data serialization
```

## Prerequisites

- **C++ Compiler**: GCC (G++) 5.0 or higher
- **C++ Standard**: C++17 or later
- **Build Tool**: GNU Make
- **Operating System**: Windows, Linux, or macOS

## Installation & Building

### 1. Clone or Download the Project
```bash
cd ticketcpp
```

### 2. Build the Project
Using Make:
```bash
make
```

This will compile all source files and generate an executable named `booking_system`.

### 3. Clean Build Artifacts
```bash
make clean
```

This will remove all compiled object files and the executable.

## Usage

### Running the Application
```bash
./booking_system
```

### User Workflow

1. **Enter User Information**:
   - User ID
   - Full Name
   - Aadhar Card Number

2. **Select an Operation**:
   - Option 1: Book a Train

3. **Book a Train**:
   - Enter Train ID
   - Enter Train Name
   - Enter Source Station
   - Enter Destination Station

4. **Confirmation**:
   - Upon successful booking, the system will display: "Train booked successfully!"

### Example Session
```
Enter User ID: USER001
Enter Name: John Doe
Enter Aadhar Card Number: 123456789012
Enter the option: 
Enter 1 to book the train
1
Enter Train ID: T001
Enter Train Name: Express Runner
Enter Source Station: New Delhi
Enter Destination Station: Mumbai
Train booked successfully!
```

## Technologies & Libraries

- **Language**: C++17
- **Build System**: GNU Make
- **JSON Handling**: External JSON library (`external/json.hpp`)
- **Compiler Flags**: 
  - `-std=c++17`: Use C++17 standard
  - `-Wall`: Enable all warnings
  - `-I.`: Include current directory for headers

## Data Storage

All booking and user data is stored in JSON format:
- `db.json`: Primary database file containing all bookings and user records

## Architecture

The system uses a **Template-based Generic Design Pattern**:

- `BookingService<T>`: Generic template class that works with any entity type (Vehicle, Train)
- **FileIO<T>**: Generic file operations for different entity types
- **Entities**: Modular representation of trains, users, and vehicles

## Future Enhancements

- User authentication and login system
- Seat availability checking
- Passenger list management
- Cancellation with refund calculation
- Admin dashboard
- GUI interface
- Multi-threading for concurrent bookings

## File Descriptions

| File | Purpose |
|------|---------|
| `main.cpp` | Entry point; handles user input and orchestrates booking flow |
| `bookingService.hpp/cpp` | Core booking logic and operations |
| `fileIO.hpp/cpp` | JSON file read/write operations |
| `user.hpp` | User data structure definition |
| `train.hpp` | Train data structure definition |
| `vehicle.hpp` | Generic vehicle/transport entity definition |
| `json.hpp` | Third-party JSON parsing library |

## License

This project is provided as-is for educational purposes.

## Author Notes

This is a booking system designed to demonstrate C++ concepts including:
- Object-oriented programming
- Templates and generics
- File I/O operations
- Data persistence with JSON
- Command-line user interfaces

---

**Last Updated**: April 2026
