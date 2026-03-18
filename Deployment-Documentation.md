## Overview

The Skill Tracker application is a console-based .NET application that allows users to manage skills, goals, and activities. This guide explains how to deploy the application.

---

## Requirements

- .NET 8 SDK (or compatible version)

Verify installation with:

```bash
dotnet --version
```

---

## Download the Application

Clone the repository (or download and extract the project zip):

```bash
git clone https://github.com/mkruzil/CS690-FinalProject.git
```

Navigate to the application directory:

```bash
cd CS690-FinalProject/SkillTracker
```

---

## Run the Application

Run the application using:

```bash
dotnet run
```

The console menu will appear and the application will be ready for input.

---

## Data Location

The application creates three JSON files in the same directory as the project when you first add data:

- `skills.json`
- `goals.json`
- `activities.json`

To back up your data, copy these files to a safe location.

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `dotnet: command not found` | Install the .NET 8 SDK from [https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download) |
