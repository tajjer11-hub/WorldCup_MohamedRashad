# FIFA World Cup Matches Dashboard

A Power BI project that cleans and visualizes FIFA World Cup match data from 1930 to 2014.

![Dashboard](screenshots/dashboard.png)

## Dataset

- File: `WorldCupMatches.csv`
- Main columns: Year, Stage, Stadium, City, Home/Away Team Name, Home/Away Team Goals, Attendance, MatchID

## Data Cleaning (Power Query)

- Removed 3,720 blank rows
- Removed duplicate matches by `MatchID` (836 unique matches remain)
- Removed the `rn">` prefix from some team names
- Fixed the broken characters in "Côte d'Ivoire"
- Set the correct data types

## Dashboard

- Total matches, total goals and goals per match
- Goals per tournament
- Attendance per tournament
- Top 10 host cities by number of matches
- Year slicer

## Tools

- Power BI Desktop
- Git & GitHub

## Repository Structure

```
├── WorldCupMatches.csv
├── WorldCup_Analysis.pbix
├── screenshots/
│   └── dashboard.png
└── README.md
```

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/tajjer11-hub/WorldCup_MohamedRashad.git
   ```
2. Open `WorldCup_Analysis.pbix` in Power BI Desktop.
3. If the data source is not found, go to **Transform data → Data source settings** and select `WorldCupMatches.csv`.
