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
<img width="963" height="154" alt="Domain Model" src="https://github.com/user-attachments/assets/6d03d435-bf7f-446b-840a-87239d39cc28" />

