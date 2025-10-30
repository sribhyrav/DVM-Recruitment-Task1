# Metro Ticket Purchasing System

A command-line application for purchasing metro tickets with route planning, transfer instructions, and graphical metro map visualization.

## Features

-  **Metro Network Management**: View all stations and lines
-  **Ticket Purchasing**: Buy tickets with automatic route calculation
-  **Route Planning**: Find shortest paths between stations
-  **Transfer Instructions**: Get detailed transfer guidance
-  **Visualization**: Interactive metro map with Matplotlib
-  **Data Persistence**: CSV-based data storage
-  **User Management**: Multiple user accounts

## Installation

1. **Clone or download the project**
2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

### Running the Application

```bash
python main.py
```

### Main Menu Options

1. ** User Management**
   - Login as existing user
   - Create new user account
   - View all users

2. ** View Metro Stations**
   - Display all stations organized by line
   - Show transfer stations

3. ** Purchase Ticket**
   - Select origin and destination stations
   - View route information and price
   - Confirm purchase

4. ** View My Tickets**
   - Display all purchased tickets
   - Show journey details and transfer instructions

5. ** View Metro Map**
   - Interactive graphical metro network
   - Color-coded lines and stations

6. ** Find Route**
   - Plan journey between any two stations
   - View detailed route information
   - Optional route visualization

7. ** Save Data**
   - Save all data to CSV files

8. ** Exit**
   - Exit the application

## Sample Metro Network

The system comes with a pre-configured metro network featuring:

- **5 Metro Lines**: Red, Blue, Green, Yellow, Purple
- **20 Stations**: Including transfer stations
- **Realistic Connections**: Forming a connected network

### Sample Stations

- **Central Station** (S001) - Main hub
- **Airport** (S004) - Airport connection
- **University** (S003) - Educational district
- **Stadium** (S010) - Sports complex
- **Port District** (S020) - Industrial area

## Data Structure

### CSV Files

- **`stations.csv`**: Station information and connections
- **`lines.csv`**: Metro line definitions and station orders
- **`users.csv`**: User account information
- **`tickets.csv`**: Purchased ticket records

### File Format

**Stations CSV**:
```csv
id,name,connected_station_ids
S001,Central Station,S002;S005
S002,Market Square,S001;S003;S006
```

**Lines CSV**:
```csv
id,name,color,station_ids
L001,Red Line,#FF0000,S001;S002;S003;S004
L002,Blue Line,#0000FF,S005;S006;S007;S008
```

## Pricing Model

- **Base Fare**: $2.00
- **Per Station**: $1.50
- **Example**: 3 stations = $2.00 + (3 × $1.50) = $6.50

## Technical Details

### Object-Oriented Design

- **Station**: Represents metro stations with connections
- **Line**: Metro lines with ordered stations
- **Ticket**: Purchased tickets with route information
- **User**: User accounts with ticket history
- **MetroNetwork**: Main system controller

### Algorithms

- **Shortest Path**: Breadth-First Search (BFS)
- **Transfer Detection**: Line change analysis
- **Price Calculation**: Distance-based pricing

### Visualization

- **Matplotlib Integration**: Interactive metro maps
- **NetworkX Support**: Graph visualization
- **Color Coding**: Line-specific colors
- **Route Highlighting**: Journey visualization

## Example Usage

### 1. Create User Account
```
 USER MANAGEMENT
1. Create new user
Enter your name: John Doe
 Account created successfully!
Your User ID is: U001
```

### 2. Purchase Ticket
```
 PURCHASE TICKET
Available stations:
  • Central Station (ID: S001)
  • Airport (ID: S004)
  ...

Enter origin station ID: S001
Enter destination station ID: S004

 ROUTE INFORMATION
From: Central Station
To: Airport
Distance: 3 stations
Price: $6.50

 TRANSFER INSTRUCTIONS:
  1. Transfer at Market Square

Purchase ticket for $6.50? (y/n): y
 Ticket purchased successfully!
```

### 3. View Metro Map
```
 METRO MAP
Generating metro map...
[Interactive map opens in new window]
```

## Troubleshooting

### Common Issues

1. **Matplotlib not displaying maps**:
   ```bash
   pip install matplotlib
   ```

2. **CSV files not found**:
   - Ensure `data/` directory exists
   - Check file permissions

3. **Import errors**:
   - Run from project root directory
   - Check Python path configuration

### System Requirements

- **Python**: 3.8 or higher
- **Dependencies**: matplotlib, networkx, pandas
- **OS**: Windows, macOS, Linux

## Development

### Project Structure
```
metro-ticket-system/
├── main.py                 # Main application
├── models/                 # OOP classes
│   ├── station.py
│   ├── line.py
│   ├── ticket.py
│   ├── user.py
│   └── metro_network.py
├── data/                   # CSV data files
│   ├── stations.csv
│   ├── lines.csv
│   ├── users.csv
│   └── tickets.csv
├── visualization.py        # Map visualization
├── requirements.txt        # Dependencies
└── README.md              # This file
```

### Adding New Stations

1. Edit `data/stations.csv`
2. Add station connections
3. Update line definitions in `data/lines.csv`
4. Restart application

### Customizing Pricing

Modify pricing in `MetroNetwork` class:
```python
self.base_fare = 2.0
self.per_station_fare = 1.5
```

## License

This project is for educational purposes. Feel free to modify and extend as needed.

## Support

For issues or questions:
1. Check the troubleshooting section
2. Verify all dependencies are installed
3. Ensure CSV files are properly formatted
4. Run from the correct directory
