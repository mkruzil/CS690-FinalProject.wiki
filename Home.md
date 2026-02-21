# Welcome to the CS690-FinalProject wiki!

## Scenario: A Day in the Life of Mia

**Morning**: Mia sits at her desk, staring at the list of skills she wants to develop this year: coding, photography, and cooking. “Where should I even start?” she wonders, feeling overwhelmed by the sheer number of things she wants to learn.

**Late Morning**: While on a break, Mia talks to her friend Leo, who shares his approach to skill-building. “I track my learning progress,” he says. “I set goals for each skill, like taking one photography lesson a week, and log what I achieve.” Mia nods, thinking that sounds useful but worries about how to manage all the details.

**Lunch**: During lunch, Mia watches a tutorial on JavaScript. She takes notes in a notebook, but by the end of the video, she realizes she hasn’t practiced the examples. “I need a way to keep track of what I’ve learned and what I still need to do,” she mutters.

**Afternoon**: Later in the day, Mia remembers a cooking technique she learned last month but can’t recall the recipe she applied it to. “If I had a system to log my progress, I wouldn’t lose track of these details,” she thinks.

**Evening**: At the end of the day, Mia reflects on the skills she practiced. Between scribbled notes and random bookmarked tutorials, she feels like she’s making progress but has no clear way to measure it. “If I could log what I’ve done and set milestones, I’d feel more accomplished,” she resolves.

## Business Requirement
We need to create software that enables users to track skills and learning progress so they can manage the learning details effectively and achieve their goals.

## Use Cases
* UC1: Manage Skills
    * [FR1: Add Skill](https://github.com/mkruzil/CS690-FinalProject/issues/1)
    * [FR2: Update Skill](https://github.com/mkruzil/CS690-FinalProject/issues/2)
    * [FR3: Delete Skill](https://github.com/mkruzil/CS690-FinalProject/issues/3)
    * [NFR1: Usability](https://github.com/mkruzil/CS690-FinalProject/issues/7)
    * [NFR2: Performance](https://github.com/mkruzil/CS690-FinalProject/issues/8)
    * [NFR3: Reliability](https://github.com/mkruzil/CS690-FinalProject/issues/9)
    * [NFR4: Security](https://github.com/mkruzil/CS690-FinalProject/issues/10)
* UC2: Manage Goals
    * [FR4: Add Goal](https://github.com/mkruzil/CS690-FinalProject/issues/4)
    * [FR5: Update Goal](https://github.com/mkruzil/CS690-FinalProject/issues/5)
    * [FR6: Delete Goal](https://github.com/mkruzil/CS690-FinalProject/issues/6)
    * [NFR1: Usability](https://github.com/mkruzil/CS690-FinalProject/issues/7)
    * [NFR2: Performance](https://github.com/mkruzil/CS690-FinalProject/issues/8)
    * [NFR3: Reliability](https://github.com/mkruzil/CS690-FinalProject/issues/9)
    * [NFR4: Security](https://github.com/mkruzil/CS690-FinalProject/issues/10)
* UC3: Manage Activities
    * [FR7: Add Activity](https://github.com/mkruzil/CS690-FinalProject/issues/11)
    * [FR8: Update Activity](https://github.com/mkruzil/CS690-FinalProject/issues/12)
    * [FR9: Delete Activity](https://github.com/mkruzil/CS690-FinalProject/issues/13)
    * [NFR1: Usability](https://github.com/mkruzil/CS690-FinalProject/issues/7)
    * [NFR2: Performance](https://github.com/mkruzil/CS690-FinalProject/issues/8)
    * [NFR3: Reliability](https://github.com/mkruzil/CS690-FinalProject/issues/9)
    * [NFR4: Security](https://github.com/mkruzil/CS690-FinalProject/issues/10)
* UC4: View Progress
    * [FR10: Calculate Progress](https://github.com/mkruzil/CS690-FinalProject/issues/14)
    * [FR11: Display Progress](https://github.com/mkruzil/CS690-FinalProject/issues/15)
    * [NFR1: Usability](https://github.com/mkruzil/CS690-FinalProject/issues/7)
    * [NFR2: Performance](https://github.com/mkruzil/CS690-FinalProject/issues/8)
    * [NFR3: Reliability](https://github.com/mkruzil/CS690-FinalProject/issues/9)
    * [NFR4: Security](https://github.com/mkruzil/CS690-FinalProject/issues/10)
* UC5: View Skills
    * [FR12: View Skills List](https://github.com/mkruzil/CS690-FinalProject/issues/16)
    * [FR13: View Skills Details](https://github.com/mkruzil/CS690-FinalProject/issues/17)
    * [NFR1: Usability](https://github.com/mkruzil/CS690-FinalProject/issues/7)
    * [NFR2: Performance](https://github.com/mkruzil/CS690-FinalProject/issues/8)
    * [NFR3: Reliability](https://github.com/mkruzil/CS690-FinalProject/issues/9)
    * [NFR4: Security](https://github.com/mkruzil/CS690-FinalProject/issues/10)

## Constraints

* The UI will be console-based.
* You have to use dotnet latest version (10 currently)

## Prototype
<img width="1000" height="178" alt="prototype" src="https://github.com/user-attachments/assets/0ec3a500-94e4-4ebb-9937-e13f42010a9d" />

## Prioritization Explanation ##

All use cases and requirements are designated as a high priority because they define the core functionality of the system.

The use cases (Manage Skills, Manage Goals, Manage Activities, View Progress, and View Skills) represent the entire workflow that is required for tracking skills. If we remove any of these, it would prevent the system from fulfilling its intended purpose.

All functional requirements are designated as high priority because they implement critical features such as managing user data and providing progress details.

All non-functional requirements are also designated as high priority because usability, performance, reliability, and security are necessary requirements for user satisfaction and data integrity.

## Domain Model ##
<img width="1266" height="357" alt="Domain Model_V2" src="https://github.com/user-attachments/assets/15fb0ee4-c9e7-4330-8bee-402537fba10e" />

## Activity Diagram ##

### UC1: Manage Skills
<img width="1064" height="315" alt="uc1" src="https://github.com/user-attachments/assets/515d0041-3790-444f-937c-226fa55df039" />

### UC2: Manage Goals
<img width="1104" height="324" alt="uc2" src="https://github.com/user-attachments/assets/3314f9d5-20c6-49ee-84f5-09f1e4c45360" />

### UC3: Manage Activities
<img width="1309" height="318" alt="uc3" src="https://github.com/user-attachments/assets/e7624751-89bd-41e3-99ab-3b661ba55c6b" />

### UC4: View Progress
<img width="749" height="130" alt="uc4" src="https://github.com/user-attachments/assets/ddbfdfd2-0be5-488f-9a60-a1cba3afaa44" />

### UC5: View Skills
<img width="748" height="120" alt="uc5" src="https://github.com/user-attachments/assets/b8f0b866-16a5-458e-85cd-901ce83270a7" />

## User Interface Design ##

### Overview

The user interface is designed to be simple. The layout allows users to efficiently manage their skills, goals, and activities and view their progress.

### Navigation

                Dashboard
                 /      \
                /        \
       Manage Skills    View Progress
              |
              ↓
        Goals (for Skill)
              |
              ↓
      Activities (for Goal)

The navigation starts at the Dashboard. Users can access skills or directly view their progress. From Manage Skills, users navigate to the goals associated with a specific skill, and from goals they can select activities associated with a goal.

### Screen Components

Each screen follows a consistent layout:

1. A header
1. A primary action button (e.g., Add Skill, Add Goal, Add Activity)
1. A list displaying items
1. Edit and Delete buttons

The View Progress screen shows the goal status in a list format, displaying the skill, goal, and status (Not Started, In Progress, Completed).

## Architecture Diagram ##

<img width="422" height="606" alt="Architecture Diagram" src="https://github.com/user-attachments/assets/31968f42-8797-4df4-adbb-29a48c88dc71" />
