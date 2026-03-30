## Overview

The Skill Tracker application is a **C# console-based application built using .NET.** It allows users to manage skills, define goals for each skill, and record activities toward achieving their goals. Data is stored locally using JSON files to provide data storage between application executions.

---

## Development Environment

- **Language:** C#
- **Framework:** .NET 8
- **IDE:** Visual Studio Code

---

## Architecture

- **User interface:** Console menu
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
CS690-FinalProject/
├── SkillTracker/
│   ├── Program.cs         Entry point; starts ConsoleUI
│   ├── ConsoleUI.cs       Menus, prompts, validation, CRUD flows
│   ├── Domain.cs          Skill, Goal, Activity, ProgressStatus
│   ├── FileSaver.cs       JSON load/save
│   ├── Helpers.cs         TrimText, TryParseInt, GetNext*Id helpers
│   └── SkillTracker.csproj
├── SkillTracker.Tests/    xUnit tests (see below)
└── docs/wiki/             Wiki source copies (optional)
```

---

## Key Classes

| Class | Responsibility |
| --- | --- |
| `Program` | Entry point; creates `ConsoleUI` and calls `Show()` |
| `ConsoleUI` | All console I/O, menu loop, add/update/delete/view flows |
| `FileSaver` | Generic `LoadData<T>` / `SaveData<T>` for JSON files |
| `Helpers` | `TrimText`, `TryParseInt`, `GetNextSkillId`, `GetNextGoalId`, `GetNextActivityId` |
| `Skill` | `Id`, `Name` |
| `Goal` | `Id`, `SkillId`, `Title`, `Status` |
| `Activity` | `Id`, `GoalId`, `Title`, `Date` |

---

## Dependencies

- **System.Text.Json** (built-in) for serialization

Test project additionally references:

- **xunit**, **xunit.runner.visualstudio**, **Microsoft.NET.Test.Sdk**

---

## Unit Tests

The `SkillTracker.Tests` project contains automated tests.

From the repository root:

```
dotnet test SkillTracker.Tests/SkillTracker.Tests.csproj
```

---

## Development Workflow

Clone the repository:

```
git clone https://github.com/mkruzil/CS690-FinalProject.git
```

Navigate to the application directory:

```
cd CS690-FinalProject/SkillTracker
```

Run the app:

```
dotnet run
```

Build only:

```
dotnet build
```