## Overview

The Skill Tracker application allows users to track their progress learning new skills. Users can define skills, set goals for each skill, record activities toward those goals, update or delete that data, and view everything in one place.

---

## Starting the Application

1. Download the latest release from [GitHub Releases](https://github.com/mkruzil/CS690-FinalProject/releases).
2. Extract the zip file (for example, `SkillTracker-v2.0.0.zip`).
3. Open a terminal window and navigate to the extracted `publish` folder.
4. Run the application:

```
dotnet SkillTracker.dll
```

The main menu will appear.

**Note:** You need .NET 8 installed. If you see `dotnet: command not found`, install it from [https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download).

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

   10. View Skills

[Session]

   11. Exit

Select an option:
```

Select an option by entering the number and pressing **Enter**.

If you enter an invalid option (for example, 6 or text), the system will display "Invalid option." Press Enter to return to the menu.

---

## Add a Skill

Adds a new skill.

### Steps

1. Enter `1`.
2. Enter the skill name (for example, `Cooking`).
3. When the skill is added, you see **Skill added successfully.**
4. Press **Enter** to return to the main menu.

**Errors:** If you enter an invalid option (for example, 6 or text), the system will display "Invalid option." Press Enter to return to the menu.

---

## Add a Goal

Creates a goal for a skill. New goals start with status **NotStarted**.

### Steps

1. Enter `2`.
2. Review **Available Skills** and enter the **Skill ID**.
3. Enter the **goal title** (for example, `Learn to cook pasta`).
4. When the goal is added, you see **Goal added successfully.**
5. Press **Enter** to return to the main menu.

**Errors:** If you enter an invalid option (for example, 6 or text), the system will display "Invalid option." Press Enter to return to the menu.

---

## Add an Activity

Logs work toward a goal. If the goal was **NotStarted**, adding an activity sets it to **InProgress**.

### Steps

1. Enter `3`.
2. Enter the **Skill ID**, then pick a **Goal ID** from the list for that skill.
3. Enter the **activity title** (for example, `Watched pasta tutorial`).
4. When the activity is added, you see **Activity added successfully.**
5. Press **Enter** to return to the main menu.

**Errors:** If you enter an invalid option (for example, 6 or text), the system will display "Invalid option." Press Enter to return to the menu.

---

## Update Skill

Changes the name of an existing skill.

### Steps

1. Enter `4`.
2. Enter the **skill ID** to update.
3. Enter the **new skill name**.
4. You see **Skill updated successfully.**

**Errors:** If you enter an invalid option, the system will display "Invalid option." Press Enter to return to the menu.

---

## Update Goal

Updates an existing goal’s **title** or **status** (one per visit). To change both, run **Update Goal** twice. **Add Activity** still moves **NotStarted** → **InProgress** when you log work.

### Steps

1. Enter `5`.
2. Enter the **goal ID** to update.
3. Choose **1** (change title) or **2** (change status).
   * If **1:** enter the **new goal title**. 
   * If **2:** enter: **1** for **NotStarted**, **2** for **InProgress**, **3** for **Completed**
4. You see **Goal updated successfully.**

**Errors:** If you enter an invalid option, the system will display "Invalid option." Press Enter to return to the menu.

---

## Update Activity

Changes the **title** of an existing activity (the date is not edited).

### Steps

1. Enter `6`.
2. Enter the **activity ID** to update.
3. Enter the **new activity title**.
4. You see **Activity updated successfully.**

**Errors:** Invalid activity ID, activity not found, or empty title.

---

## Delete Skill

Removes a skill and **all** of its goals and activities.

### Steps

1. Enter `7`.
2. Enter the **skill ID** to delete.
3. You see **Skill deleted.**

**Errors:** Invalid skill ID or skill not found.

---

## Delete Goal

Removes a goal and **all** activities recorded for that goal.

### Steps

1. Enter `8`.
2. Enter the **goal ID** to delete.
3. You see **Goal deleted.**

**Errors:** Invalid goal ID or goal not found.

---

## Delete Activity

Removes one activity. The goal and other activities stay.

### Steps

1. Enter `9`.
2. Enter the **activity ID** to delete.
3. You see **Activity deleted.**

**Errors:** Invalid activity ID or activity not found.

---

## View Skills

Shows all skills, with nested goals and activities. Each goal shows **NotStarted**, **InProgress**, or **Completed**.

### Steps

1. Enter `10`.
2. Review the list.
3. Press **Enter** to return to the main menu.

Example layout:

```
Skill: Cooking (ID: 1)

  Goal: Learn to cook pasta (ID: 3, Status: InProgress)

    Activity: Watched pasta tutorial (3/18/2026 1:54 PM)
```

---

## Data Storage and Backup

Data is stored in three JSON files under a `data` folder next to where you run the app:

- `data/skills.json`
- `data/goals.json`
- `data/activities.json`

To **back up**, copy the `data` folder. To **restore**, put `data` back before starting the app.

---

## Exiting the Application

1. Enter `11`.

The application closes.