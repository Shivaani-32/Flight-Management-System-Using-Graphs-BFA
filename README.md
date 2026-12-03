# ✈️ Flight Management System Using Graphs

A C++ console-based Flight Management System that uses weighted graphs and shortest-path algorithms to identify cost-effective and time-efficient routes between cities.

### Features
- User registration and login using file handling.
- View available cities: Delhi, Mumbai, Chennai, Kolkata and Kerala.
- Find direct and connecting flight routes.
- Optimize routes based on minimum fare or travel time.
- Display suggested routes, fares and estimated travel duration.
- Book tickets for multiple passengers.
- Store user credentials and passenger details in text files.

### Tech Stack
- **Language:** C++
- **Concepts:** Graphs, Weighted Adjacency Matrix, Shortest Path Algorithms, OOP, File Handling
- **Data Structures:** Arrays and Structures

### Algorithm
Uses a Floyd–Warshall-style approach with three nested loops to iteratively evaluate intermediate cities and update route costs and travel times.

### How to Run

**Prerequisites:** GCC/G++ compiler installed.

1. Clone the repository:

```bash
git clone https://github.com/Shivaani-32/Flight-Management-System-Using-Graphs-BFA.git
```

2. Navigate to the project:

```bash
cd Flight-Management-System-Using-Graphs-BFA
```

3. Compile:

```bash
g++ -std=gnu++17 pgm.cpp -o flight_management
```

4. Run:

**Linux / macOS**
```bash
./flight_management
```

**Windows**
```bash
flight_management.exe
```

### Data Storage
The application uses text files to persist user credentials and passenger booking details. Files such as `login.txt` and `passenger.txt` are created during execution.

