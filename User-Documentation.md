## Overview

The Skill Tracker application allows users to track their progress learning new skills. Users can define skills, set goals for each skill, and set activities toward achieving those goals.

---

# Starting the Application

1. Open a terminal window.
2. Navigate to the application directory.

```bash
cd CS690-FinalProject/SkillTracker
```

3. Run the application:

```bash
dotnet run
```

The main menu will appear.

---

# Main Menu

```
=== Skill Tracker ===
1. Add Skill
2. Add Goal
3. Add Activity
4. View Skills
5. Exit
```

Select an option by entering the number and pressing **Enter**.

If you enter an invalid option (for example, 6 or text), the system will display "Invalid option." Press Enter to return to the menu.

---

# Add a Skill

This feature allows users to add a new skill.

## Steps

1. Select 1
2. Enter the name of the skill. Example: Cooking
3. The system will confirm the skill was added.

Example:

```
Skill added successfully.
```

4. Press Enter to return to the main menu

**Error messages:** If you leave the skill name empty or enter only spaces, the system will display "Skill name cannot be empty."

---

## Add Goal

This feature allows users to create a goal associated with a specific skill.

### Steps

1. Select 2
2. A list of available skills will appear.

Example:

```
Available Skills:
1. Cooking
```

3. Enter the Skill ID. For example: 1
4. Enter the goal title. For example: "Learn to cook pasta"
5. The system will confirm the goal was added.

Example:

```
Goal added successfully.
```

6. Press Enter to return to the main menu

**Error messages:** If you enter an invalid Skill ID or leave the goal title empty, the system will display "Invalid skill ID." or "Goal title cannot be empty."

---

## Add Activity

Activities are actions toward completing a goal.

### Steps

1. Select 3
2. Choose a skill from the list.

Example:

```
Available Skills:
1. Cooking
```

3. Enter the Skill ID.
4. The system will show goals associated with that skill.

Example:

```
Available Goals:
1. Learn to cook pasta (NotStarted)
```

5. Enter the Goal ID.
6. Enter the activity title. For example: "Watched pasta tutorial"
7. The system will confirm the activity was added.

Example:

```
Activity added successfully.
```

8. Press Enter to return to the main menu

**Error messages:** If you enter an invalid Skill ID, invalid Goal ID, or leave the activity title empty, the system will display "Invalid skill ID.", "Invalid goal ID.", or "Activity title cannot be empty."

---

## View Skills

This feature displays all skills, goals, and activities. Each goal shows a status: **NotStarted**, **InProgress**, or **Completed**. (Note: Status is set when the goal is created and cannot be changed in the current version.)

### Steps

1. Select 4
2. The system will display the list of entered skills.

Example:

```
Skill: Cooking (ID: 1)

  Goal: Learn to cook pasta (ID: 3, Status: InProgress)

    Activity: Watched pasta tutorial (03/18/2026 01:54)
```

3. Press Enter to return to the main menu

---

# Data Storage and Backup

Your data is stored in three JSON files in the `data` folder in the same directory as the application:

- `skills.json`
- `goals.json`
- `activities.json`

To back up your data, copy this folder to a safe location. To restore, place the `data ` folder back in the application directory before running the app.

---

# Exiting the Application

To exit the program:

1. Select 5

The application will exit.

