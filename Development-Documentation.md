## Overview

The Skill Tracker application is a **C# console-based application built using .NET**. It allows users to manage skills, define goals for each skill, and record activities toward achieving their goals. Data is stored locally using JSON files to provide data storage between application executions.

---

## Development Environment

The application was developed using:

- **Language:** C#
- **Framework:** .NET 8
- **Development Tools:** Visual Studio Code

---


## Architecture

The application follows a simple structure:

- **User Interface:** Console menu
- **Application Logic:** Handles skill, goal, and activity operations
- **Data Storage:** JSON text files

---

## Data Storage

The application stores data in the following JSON files:

```
data/skills.json
data/goals.json
data/activities.json
```

The `FileSaver` class manages reading and writing to these files.

---

## Project Structure

```
SkillTracker/
├── Program.cs       Entry point; creates ConsoleUI and calls Show()
├── ConsoleUI.cs     Main menu and user interaction logic
├── Domain.cs        Data models (Skill, Goal, Activity, ProgressStatus)
├── FileSaver.cs     JSON read/write for skills, goals, and activities
└── SkillTracker.csproj
```

---

## Key Classes

| Class | Responsibility |
|-------|----------------|
| `Program` | Application entry point; instantiates ConsoleUI and starts the menu loop |
| `ConsoleUI` | Handles all user input/output, menu flow, and validation |
| `FileSaver` | Loads and saves data to JSON files using generic methods |
| `Skill` | Model for a skill (Id, Name) |
| `Goal` | Model for a goal (Id, SkillId, Title, Status) |
| `Activity` | Model for an activity (Id, GoalId, Title, Date) |

---

## Dependencies

The application uses:

- **System.Text.Json** – Built-in .NET library for JSON serialization

---

## Known Limitations

- Goal status is always set to `NotStarted` when creating a goal and cannot be changed in the UI
- No delete or edit functionality for skills, goals, or activities
- Data is stored in the project directory; moving the app may require copying the JSON files

---

## Development Workflow

Navigate to the application directory:

```bash
cd CS690-FinalProject/SkillTracker
```

Make code changes as needed.

Run the application:

```bash
dotnet run
```

After running the program, the console menu will appear allowing users to interact with the system.
