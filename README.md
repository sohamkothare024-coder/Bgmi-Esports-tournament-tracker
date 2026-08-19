# BGMI Esports Tournament Tracker

A simple database-driven application for managing and tracking BGMI esports tournaments.

The application allows tournament organizers to record match results, automatically calculate points, generate match-wise and final standings, and identify the tournament winner and MVP.

---

## 🎯 Project Objective

The main objective of this project is to simplify BGMI esports tournament tracking by replacing manual calculations with an automated database-driven system.

### Core Workflow

**Match Result → Point Calculation → Match Points Table → Final Standings → Winner & MVP**

---

## 🚀 Features

- 🏆 Create and manage tournaments
- 👥 Add teams and players
- 🎮 Create tournament matches
- 📝 Enter match results
- 🧮 Automatically calculate placement points
- 🔫 Automatically calculate kill points
- 📊 Generate match-wise points tables
- 🏆 Generate final tournament standings
- 👑 Identify the tournament winner
- ⭐ Identify the tournament MVP
- 🗄️ Store tournament data using SQLite
- 📈 Display tournament information through a Streamlit dashboard

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| MYSQL | Database |
| SQL | Data management and queries |
| Pandas | Data processing |
| Streamlit | Web dashboard |
| Plotly | Data visualization |
| Git | Version control |
| GitHub | Project hosting |

## 📂 Project Structure

```text
bgmi-esports-tournament-tracker/
│
├── app.py
├── database.py
├── points_calculator.py
├── standings.py
│
├── bgmi.db
│
├── requirements.txt
├── README.md
├── .gitignore
│
└── docs/
    └── PRD.md
```

## 🔄 Application Workflow

```text
Create Tournament
       ↓
Add Teams & Players
       ↓
Create Match
       ↓
Enter Match Results
       ↓
Calculate Points
       ↓
Save Results to Database
       ↓
Generate Match Points Table
       ↓
Repeat for All Matches
       ↓
Generate Final Points Table
       ↓
Identify Winner & MVP
```
## 🏆 Tournament Management
The system allows the user to create and manage a BGMI esports tournament.

Tournament Information
* Tournament name
* Start date
* End date
* Number of teams
* Number of matches

Example:
```text
Tournament Name: BGMI Masters Series 2026
Start Date: 01-08-2026
End Date: 05-08-2026
Teams: 16
Matches: 12
```

## 👥 Team & Player Management

Users can add teams participating in the tournament and assign players to each team.

Team Information
* Team ID
* Team name
  
Player Information
* Player ID
* Player name
* Team

Example:
```text
Team A
├── Player 1
├── Player 2
├── Player 3
└── Player 4
```

## 🎮 Match Management

Users can create individual matches within the tournament.

Match Information
* Match number
* Map name
* Match date
* Tournament

## 📝 Match Result Entry

After each match, the organizer enters the match results.

Input
* Team
* Position
* Kills

Automatically Calculated
* Placement points
* Kill points
* Total match points

## 🧮 Points Calculation

The system automatically calculates the score according to the configured tournament scoring rules.
```
Total Match Points = Placement Points + Kill Points
```
The scoring rules can be modified according to the tournament format.

## 🗄️ Database

The application uses MYSQL as the database.

Main Tables
```
tournaments
teams
players
matches
match_results
player_match_stats
```
Database Relationship
```
Tournament
    │
    ├── Teams
    │     └── Players
    │
    └── Matches
          ├── Match Results
          └── Player Match Stats
```
## 🖥️ Application Pages

The Streamlit application will contain the following main sections:

🏠 Tournament
* Create tournament
* View tournament details
* Tournament summary

👥 Teams & Players
* Add teams
* Add players
* View team rosters

🎮 Matches
* Create match
* Enter match results
* View match-wise points table

🏆 Final Standings
* Overall points table
* Team rankings
* Total kills
* Total points
* WWCD

👑 Winner & MVP
* Tournament winner
* Tournament MVP
* Performance statistics

## ⚙️ Installation
1. Clone the Repository
```
git clone https://github.com/YOUR_USERNAME/bgmi-esports-tournament-tracker.git
```
2. Open the Project Directory
```
cd bgmi-esports-tournament-tracker
```
4. Create a Virtual Environment
```
python -m venv venv
```
6. Activate the Virtual Environment
Windows
```
venv\Scripts\activate
```
macOS / Linux
```
source venv/bin/activate
```
8. Install Dependencies
```
pip install -r requirements.txt
```
10. Run the Application
```
streamlit run app.py
```

The application will open in your default web browser.

## 📌 Current Scope

The first version of the project focuses on:
* Tournament creation
* Team management
* Player management
* Match creation
* Match result entry
* Automatic point calculation
* Match-wise points table
* Final points table
* Ranking updates
* Tournament winner
* Tournament MVP
* MYSQL database
* Streamlit dashboard
  
## 🔮 Future Enhancements
Tournament Features
* Multiple tournament support
* Tournament history
* Live tournament updates
* Match history
* Ranking movement
* Tournament comparison

Team Analytics
* Team performance analysis
* Average points
* Average kills
* Average placement
* WWCD analysis
* Performance trends
* Team comparison

Player Analytics
* Player leaderboard
* Total kills
* Average kills
* Kill consistency
* Player performance trends
* Player comparison

Advanced Features
* Qualification calculator
* What-if points simulator
* Qualification probability
* Tournament winner prediction
* Machine learning models
* API integration
* Cloud database
* User authentication

## 🧪 Testing

The application should be tested for:
* Correct point calculation
* Correct ranking calculation
* Correct final standings
* Correct winner identification
* Correct MVP calculation
* Valid match inputs
* Invalid match inputs
* Duplicate match results
* Database operations
* Complete tournament workflow

## 📈 Future Project Architecture

The project can later be expanded into a complete esports analytics platform.
```
Match Data
    ↓
Data Validation
    ↓
Points Calculation
    ↓
SQLite Database
    ↓
Points Table
    ↓
Team & Player Analytics
    ↓
Prediction & Simulation
    ↓
Streamlit Dashboard
```
## 🎯 Project Goals

The main goals of this project are:

1. Reduce manual tournament calculations.
2. Store tournament data in a structured database.
3. Automatically calculate match points.
4. Automatically update overall standings.
5. Provide an easy-to-use tournament dashboard.
6. Identify the tournament winner.
7. Identify the tournament MVP.
8. Create a foundation for future esports analytics.


##📄 Documentation

The complete Product Requirements Document is available at:
```
docs/PRD.md
```
The PRD contains:
* Product overview
* Problem statement
* Target users
* Functional requirements
* Database requirements
* Technology stack
* MVP scope
* Future enhancements
* Success criteria

## ⚠️ Disclaimer

This is an independent educational and portfolio project.

It is not affiliated with, sponsored by, or officially connected to KRAFTON, BGMI, or any BGMI esports tournament organizer.

The tournament data used in this project is intended for educational and demonstration purposes.

## 👨‍💻 Author

Soham Kothare

Built as a practical Python + SQL + Data Analytics portfolio project.

## ⭐ Project Status

Status: 🚧 In Development

The current version focuses on tournament management, match-wise scoring, final standings, winner identification, and MVP calculation.
