## Overview

Skill Tracker is a **C# console application** on **.NET 8**. Users manage skills, goals, and activities through a text menu. Data persists between runs in **JSON** files under a `data` folder.

---

## Development Environment

- **Language:** C#
- **Framework:** .NET 8 (`SkillTracker.csproj` targets `net8.0`)
- **IDE:** Visual Studio Code (typical; any editor works)

---

## Architecture

- **User interface:** Console menu loop (`ConsoleUI`)
- **Application logic:** Add/update/delete flows and views for skills, goals, and activities
- **Persistence:** JSON text files via `FileSaver`
- **Shared console and domain helpers:** `Helpers` centralizes repeated patterns (pauses, ID prompts, formatted lists, IDs, parsing, counts, progress math) so `ConsoleUI` stays focused on each flow

---

## Data Storage

Files (relative to the working directory when you run the app):

```
data/skills.json
data/goals.json
data/activities.json
```

The `FileSaver` class loads and saves lists of domain objects using `System.Text.Json`.

---

## Project Structure

```
CS690-FinalProject/
├── SkillTracker/
│   ├── Program.cs           Entry point; starts ConsoleUI
│   ├── ConsoleUI.cs         Menu loop; CRUD and views (uses Helpers for shared prompts/output)
│   ├── Domain.cs            Skill, Goal, Activity, ProgressStatus
│   ├── FileSaver.cs         JSON load/save helpers
│   ├── Helpers.cs           Console helpers (pause, prompts, list output) plus IDs, parsing, counts, progress
│   └── SkillTracker.csproj
├── SkillTracker.Tests/      xUnit test project (optional local checks)
└── docs/wiki/               Wiki copy for User / Development / Deployment docs
```

---

## Key Classes

| Class | Responsibility |
| --- | --- |
| `Program` | Entry point; creates `ConsoleUI` and calls `Show()` |
| `ConsoleUI` | All console I/O, menu, CRUD for skills/goals/activities, view progress, list/details; delegates repeated input/output to `Helpers` |
| `FileSaver` | Generic `LoadData` / `SaveData` for JSON files |
| `Helpers` | **Console:** `Pause` (optional message), `PromptForSkill` / `PromptForGoal` / `PromptForActivity`, `WriteSkills` / `WriteGoals` / `WriteActivities`. **Data/math:** `TrimText`, `ParseIntOrNull`, `GetNextSkillId`, `GetNextGoalId`, `GetNextActivityId`, `CountGoalsForSkill`, `CountCompletedGoalsForSkill`, `CountActivitiesForGoal`, `CalculateProgressPercent` |
| `Skill` | `Id`, `Name` |
| `Goal` | `Id`, `SkillId`, `Title`, `Status` (`ProgressStatus`) |
| `Activity` | `Id`, `GoalId`, `Title`, `Date` |

---

## Domain Model Notes

- **Progress** is tracked at the **goal** level (`NotStarted`, `InProgress`, `Completed`).
- **Activities** are log entries; adding an activity can move a goal from `NotStarted` to `InProgress`.

---

## Dependencies

- **System.Text.Json** (included with the .NET SDK) for serialization.

**Test project** (`SkillTracker.Tests`) additionally references:

- `Microsoft.NET.Test.Sdk`
- `xunit`
- `xunit.runner.visualstudio`

---

## Unit Tests

The `SkillTracker.Tests` project contains xUnit tests. Run from the repository root:

```
dotnet test SkillTracker.Tests/SkillTracker.Tests.csproj
```

---

## Development Workflow

Clone the repository:

```
git clone https://github.com/mkruzil/CS690-FinalProject.git
```

Run the app from the `SkillTracker` folder:

```
cd CS690-FinalProject/SkillTracker
dotnet run
```

Build:

```
dotnet build
```

Release build:

```
dotnet build -c Release
```
