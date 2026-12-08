# TransferPath

TransferPath is a Java Swing desktop app for organizing a university transfer search. It keeps colleges, application tasks, deadlines, research notes, personal priorities, and location information together.

![TransferPath dashboard preview](demo-dashboard.png)

## Features

- **Dashboard:** Browse and search saved colleges, sort them, and see task progress and upcoming deadlines.
- **Transfer research:** Analyze a college transfer page and linked pages for eligibility, requirements, deadlines, fees, testing, and financial-aid information.
- **Priorities:** Define weighted criteria and rate each college against them.
- **Compare:** View college details and personalized fit scores side by side.
- **Planner:** Track application tasks, due dates, urgent work, application deadlines, and estimated costs.
- **Map:** View college locations and distance from a home city. Online map tiles and geocoding require an internet connection.
- **Local persistence:** College records and preferences are saved in text files in the app's working folder.

## Try the app

1. Run `run.bat` on Windows with a JDK installed.
2. Add a college from the Dashboard. Enter details manually or analyze its transfer-admission webpage.
3. Open **Priorities**, add criteria such as location or financial aid, then rate your colleges.
4. Open **Compare** to review the weighted fit scores and sort the schools.
5. Open **Planner** to review suggested application tasks and deadlines.
6. Open **Map** to view locations. Enter a home city and state under Priorities to compare distances.

The repository intentionally does not include personal college or preference data. On first run, the app starts with an empty local list.

## Run on Windows

Install JDK 11 or newer, then double-click `run.bat` from the project folder. Or run:

```bat
javac -d out src\*.java
java -cp out Main
```

The app has no third-party Java dependencies. Some features, including webpage analysis and online map data, need internet access.

## Project layout

- `src/` - Java source code
- `resources/` - UI and map image assets
- `TransferPath.iml` - IntelliJ project configuration
- `TransferPath_Class_Reference.doc` - class and relationship reference

## Privacy note

College lists and preferences are stored locally in `transferpath_colleges.txt` and `transferpath_preferences.txt`. Those files are excluded from this public source bundle; do not commit personal application information.
