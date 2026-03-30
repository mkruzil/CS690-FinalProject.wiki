# Development Documentation

## Overview

Skill Tracker is a C# **console** application targeting **.NET 8**. Users manage skills, goals, and activities; data persists as **JSON** files between runs.

---

## Development Environment

- **Language:** C#
- **Framework:** .NET 8
- **IDE (typical):** Visual Studio Code

---

## Architecture

- **User interface:** Console menu (`ConsoleUI`)
- **Application logic:** Menu handlers and validation in `ConsoleUI`; shared input/ID helpers in `Helpers`
- **Persistence:** JSON files via `FileSaver`
- **Models:** `Skill`, `Goal`, `Activity`, `ProgressStatus` in `Domain`

---

## Data Storage

```
data/skills.json
data/goals.json
data/activities.json
```

The **`FileSaver`** class loads and saves lists using `System.Text.Json`.

End-user behavior (menus, goal status rules, data folder location) is documented in [User Documentation](User-Documentation.md).

---

## Project Structure

```
CS690-FinalProject/
├── SkillTracker/
│   ├── Program.cs           Entry point; starts ConsoleUI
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

The **`SkillTracker.Tests`** project contains automated tests for **`FileSaver`**, **`Domain`** (JSON round-trip for `Skill`), and **`Helpers`** (`GetNextSkillId` on an empty list).

From the repository root:

```
dotnet test SkillTracker.Tests/SkillTracker.Tests.csproj
```

Each test file includes `using Xunit;` for `[Fact]` and `Assert`.

---

## Development Workflow

Clone the repository:

```
git clone https://github.com/mkruzil/CS690-FinalProject.git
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

### Optional: Docker

If you use the .NET SDK in a container (example):

```
docker run --rm -it -v "$PWD":/src -w /src/SkillTracker mcr.microsoft.com/dotnet/sdk:8.0 dotnet run
```

Adjust paths to match your clone location.
