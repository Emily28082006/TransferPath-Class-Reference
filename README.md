# TransferPath

TransferPath is a Java Swing desktop app for organizing a university transfer search. It keeps colleges, application tasks, deadlines, research notes, personal priorities, and location information together.

![TransferPath dashboard preview](demo-dashboard.png)

## Features

### Dashboard

Keep the college list in one place. Search by college name or target major, sort by name, application deadline, or task progress, and see summary values for saved schools, average application progress, and the next upcoming deadline. College details can be opened from their dashboard entries.

### Transfer research

Enter a transfer-admissions URL to analyze the main page and up to five relevant linked pages. TransferPath collects available details about eligibility, application requirements, transfer credit, deadlines, application fees, testing, and financial aid. It keeps links to successfully reviewed pages and reports pages it could not read. Extracted requirements can also be used to suggest application tasks.

### Priorities and personal fit

Create your own criteria, such as location, cost, or campus life, and assign each a weight. Rate each college from 1 to 5 for the criteria that matter to you. The app calculates a weighted fit percentage using criteria you have rated, so unrated items do not count as zero. Your criteria and ratings can be edited as your priorities change.

### Compare

Review saved colleges together in a sortable table with target major, application deadline, days remaining, fee, status, application progress, and personal-fit score. Sort schools by name, deadline, fee, progress, or fit.

### Planner

See the next dated task, tasks due within seven days, later tasks, and tasks without due dates. The planner also lists each school's application deadline and summarizes expected application fees, helping you track both work and costs.

### Map

View college markers and select a school to focus the map and see its details. Enter a home city and state to compare distances. The map supports pan and zoom, uses built-in coordinates for known cities, and can look up other locations online. Online map tiles and geocoding require internet access; location results are cached locally.

### Local data

College records, tasks, ratings, research links, and preferences are stored in text files in the app's working folder. They are not sent to a TransferPath server. Map cache files are stored under the user's home directory.

## Try the app

1. Run `run.bat` on Windows with a JDK installed.
2. Add a college on the Dashboard, either by entering its information or analyzing its transfer-admissions page.
3. In **Priorities**, set your home city/state, define weighted criteria, and rate each school.
4. Use **Compare** to sort schools and review their deadlines, progress, fees, and personal-fit scores.
5. Use **Planner** to work through suggested tasks and see what is urgent or coming up.
6. Open **Map** to explore college locations and distances from home.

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
