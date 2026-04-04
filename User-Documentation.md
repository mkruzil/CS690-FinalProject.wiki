## Overview

The Skill Tracker application helps you track learning progress. You can define **skills**, add **goals** for each skill, log **activities** toward those goals, update or delete that data, **see progress** (completed goals vs total goals), and **browse skills** as a simple list or drill into one skill’s details.

---

## Starting the Application

1. Download the latest release from [GitHub Releases](https://github.com/mkruzil/CS690-FinalProject/releases).
2. Extract the zip file (for example, `SkillTracker-v2.0.0.zip`).
3. Open a terminal window and navigate to the extracted `publish` folder (the folder that contains `SkillTracker.dll`).
4. Run the application:

```
dotnet SkillTracker.dll
```

The main menu will appear.

You need **.NET 8** (or the runtime matching the published release) installed. If you see `dotnet: command not found`, install the SDK or runtime from [https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download).

---

## Main Menu

```
=== Skill Tracker ===

[Manage Skills]

   Add
   1. Skill
   2. Goal
   3. Activity

   Update
   4. Skill
   5. Goal
   6. Activity

   Delete
   7. Skill
   8. Goal
   9. Activity

[View Progress]

   10. View Progress

[View Skills]

   11. View Skills List
   12. View Skill Details

[Session]

   13. Exit

Select an option:
```

Enter the number and press **Enter**.

If you enter an option that is not on the menu at the main screen, you see **Invalid option.** Press Enter to return to the menu.

---

## Add a Skill

Adds a new skill. Skill names must be unique.

### Steps

1. Enter `1`.
2. Enter the skill name (for example, `Cooking`).
3. When the skill is added, you see **Skill added successfully.**
4. Press Enter to return to the main menu.

### Errors

- Empty name: **Skill name cannot be empty.**
- Duplicate name: **A skill with that name already exists.**

---

## Add a Goal

Creates a goal for a skill. New goals start with status **NotStarted**.

### Steps

1. Enter `2`.
2. Review **Available Skills** and enter the **Skill ID**.
3. Enter the goal title (for example, `Learn to cook pasta`).
4. When the goal is added, you see **Goal added successfully.**
5. Press Enter to return to the main menu.

### Errors

- No skills yet: **No skills found. Please add a skill.**
- Bad or unknown skill ID: **Invalid skill ID.**
- Empty title: **Goal title cannot be empty.**

---

## Add an Activity

Logs work toward a goal. If the goal was **NotStarted**, adding an activity sets it to **InProgress**.

### Steps

1. Enter `3`.
2. Enter the **Skill ID**, then pick a **Goal ID** from the list for that skill.
3. Enter the activity title (for example, `Watched pasta tutorial`).
4. When the activity is added, you see **Activity added successfully.**
5. Press Enter to return to the main menu.

### Errors

- No skills or no goals for the chosen skill: messages explain that you must add a skill or goal first.
- Bad IDs or empty title: similar validation messages as above.

---

## Update Skill

Changes the name of an existing skill.

### Steps

1. Enter `4`.
2. Enter the skill ID to update.
3. Enter the new skill name.
4. You see **Skill updated successfully.**

### Errors

- No skills, bad ID, not found, empty name, or duplicate name used by another skill.

---

## Update Goal

Updates an existing goal’s **title** or **status** (one change per visit). To change both, run **Update Goal** twice. **Add Activity** still moves **NotStarted** → **InProgress** when you log work.

### Steps

1. Enter `5`.
2. Enter the goal ID to update.
3. Choose `1` (change title) or `2` (change status).
   - If `1`: enter the new goal title.
   - If `2`: enter `1` for **NotStarted**, `2` for **InProgress**, `3` for **Completed**.
4. You see **Goal updated successfully.**

### Errors

- Invalid submenu choice or status choice, empty title, etc.

---

## Update Activity

Changes the **title** of an existing activity (the date is not edited in this screen).

### Steps

1. Enter `6`.
2. Enter the activity ID to update.
3. Enter the new activity title.
4. You see **Activity updated successfully.**

### Errors

- No activities, invalid ID, activity not found, or empty title.

---

## Delete Skill

Removes a skill and **all** of its goals and activities.

### Steps

1. Enter `7`.
2. Enter the skill ID to delete.
3. You see **Skill deleted.**

### Errors

- Invalid skill ID or skill not found.

---

## Delete Goal

Removes a goal and **all** activities recorded for that goal.

### Steps

1. Enter `8`.
2. Enter the goal ID to delete.
3. You see **Goal deleted.**

### Errors

- Invalid goal ID or goal not found.

---

## Delete Activity

Removes one activity. The goal and other activities stay.

### Steps

1. Enter `9`.
2. Enter the activity ID to delete.
3. You see **Activity deleted.**

### Errors

- Invalid activity ID or activity not found.

---

## View Progress

Calculates and displays **progress** per skill and overall. Progress is the share of goals with status **Completed** (shown as a percent). For each goal you also see its **status** and how many **activities** are logged.

### Steps

1. Enter `10`.
2. Read the summary (per skill and **Overall**).
3. Press Enter to return to the main menu.

### Example (layout)

```
Skill: Cooking (ID: 1)
  Goals completed: 1 / 2
  Progress: 50%
    Goal: Learn to cook pasta — Status: InProgress, Activities logged: 1
    Goal: Master sauces — Status: Completed, Activities logged: 0

--- Overall ---
Goals completed: 1 / 2
Overall progress: 50%
```

If there are no goals yet for a skill, progress for that skill shows **0%** and **0** goals.

---

## View Skills List

Shows a **simple list** of all skills (ID and name only).

### Steps

1. Enter `11`.
2. Review the list.
3. Press Enter to return to the main menu.

### Example

```
1. Cooking
2. Photography
```

---

## View Skill Details

Shows **one** skill’s goals and activities. You pick the skill by ID.

### Steps

1. Enter `12`.
2. Review the skills list on screen and enter a **Skill ID**.
3. You see that skill’s goals and, under each goal, its activities (with date/time).
4. Press Enter to return to the main menu.

### Example layout

```
Skill: Cooking (ID: 1)
  Goal: Learn to cook pasta (ID: 3, Status: InProgress)
    Activity: Watched pasta tutorial (3/18/2026 1:54 PM)
```

If the skill has no goals, you see **No goals for this skill.**

---

## Data Storage and Backup

Data is stored in three JSON files under a `data` folder next to where you run the app:

- `data/skills.json`
- `data/goals.json`
- `data/activities.json`

To back up, copy the `data` folder. To restore, put `data` back before starting the app.

---

## Exiting the Application

1. Enter `13`.

The application closes.
