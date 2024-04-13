## Team Members
* Jacob Brown
* Zachary Driskill
* Kaden Klein (person who pitched idea)
* Tyler Pearson
* Julia Routh
* Kenneth Salomonson
* Weston Smith

## Project Description
Basically a simple web app that makes it easy to do a daily planning adding todos really simply and rewards you for completing your todo's for the day. It will need lists to complete for each todo, and a fun interface that is super simple and easy to set up to be used daily. Hopefully add some reminders as well to get good habits going.

<details close>
<summary>More Details</summary>

### Develop in:
 - Flask/Python
 - Java android app

### Features:
Tasks vs Reoccuring tasks (habits)
 - Name
 - Date to complete by / when it occurs
 - Importance/Difficulty level --> Points

Different lists/groups of tasks

Game part
To do list ------> Points -----> Game\n

Notifications


### Plan for tasks organization:
- manual
- jetbrains
- notion
- trello board
</details>

## Status Reports
- [Status Report 2/3/2024](https://docs.google.com/spreadsheets/d/1-p3SQTt4Sn89Iqk0GZdRx_zznXwzaKBbUZ_kRlWxi7s/edit?usp=sharing)
- [Status Report 2/10/2024](https://docs.google.com/spreadsheets/d/10rgGhGMILRl05apIf_nzjuPP0d4UYXlzwwCD1psq5sE/edit?usp=sharing)
- [Status Report 2/17/2024](https://docs.google.com/spreadsheets/d/1C88JjdJBfChOJSTv9vxzOzEy-Lb1geyEvD3LjpMkUds/edit?usp=sharing)
- [Status Report 2/24/2024](https://docs.google.com/spreadsheets/d/1ZaHNbZE5H5dAl0XF6pawxFwTla3lodfLJCq_oQkiKy8/edit?usp=sharing)
- [Status Report 3/1/2024](https://docs.google.com/spreadsheets/d/1u5m1bzfbw7J2QyTtXsgQJ95kCwqHgsRKyjIo5bo1S5Q/edit?usp=sharing)
- [Status Report 3/9/2024](https://docs.google.com/spreadsheets/d/1QJTY5BZQtlK5HW1rPZfstyTeCJvBWqAZCytT-_ntIc4/edit?usp=sharing)
- [Status Report 3/16/2024](https://docs.google.com/spreadsheets/d/1ntq-koYW1N_sDdnqRcOrLz7-9ex74W0okeRsrwWyvX8/edit?usp=sharing)
- [Status Report 3/23/2024](https://docs.google.com/spreadsheets/d/1rCQ3w38q9eqfWxxKQ8GxIrhI11x1oZxdTXfaUl9knYE/edit?usp=sharing)
- [Status Report 3/30/2024](https://docs.google.com/spreadsheets/d/1YiaFZVbUXpx0aonU9ff4D7ZC_oW7gyyUsFDbdyxBO8o/edit?usp=sharing)
- [Status Report 4/13/2024](https://docs.google.com/spreadsheets/d/1GwfzT3m4lPcOB9dSmEHV9mh_onXxYNt5WAhWVtle7_A/edit?usp=sharing)


## Organization Chart 

<details close>
<summary> Org Chart and Role Descriptions </summary>

![Minimalist Colorful Organizational Structure List Graph](https://github.com/cs428TAs/w2024/assets/99697554/7dc2f8e4-e4f4-4954-9c71-ba16551e2f2e)

The Gamifiy ToDo App will be broken into 3 teams: Management Team (project manager and chief architect), Front End Team, and Back End. The connection between all will be Quality Assurance to ensure proper testing done in both ends of the product.

Project Manager: Julia Routh
 - Handle tasks and planning for each team
 - Works with Chief Architect to prioitize features and keep the project on schedule
 - Handle status reports at the end of each week

Chief Architect: Kaden Klein
 - Final word on design decisions and implementations
 - Responsible for creating a conherent design that maintains conceptual integrity


Quality Assurance: Kenneth Salomonson
 - Create test plans for front and back end
 - Implement unit, integration, and system testing
 - Ensure there is no technical debt (ex coding standard)
 - Communicate with both ends and Chief Architect to make system parts easily integrateable

Front End: Jacob Brown and Tyler Pearson
 - Responsible for the design and implementation of mobile application
 - Coordinates with Back End about the availability of API's to populate data

Back End: Weston Smith and Zach Driskill
 - Responsible for the implementation of a web server to populate our mobile front end with data
 - Communicate with Chief Architect to create correct API's for front end
</details>


## Project Requirements
<details close>

## Basic Features
User account
- login and credentials
- that keeps track of habits and todos stored in a database

Notifications
- daily planning

Add new habit
-name
-due date
-reoccurring


Reward System
- Complete a task and get a reward
- difficulty level (attached to amount of points you get)
- Betting system


Game Both:
- Create Game save Object


Game (Adventure)
- Get loot and items from points
- Adventuring gets you XP
- You need both to progress

## Prototype

### Front end
- Viewable UI
- Login page with working user

### Back end
- Authorization and authentication of user
- Create and store new items in database (SQLite)

All objects:
- Task: task name, difficulty, due date, recoccuring, create, update, delete
- Player: character name, level, points
- User: username, password, userID

- Spending points in game

## WIP Demo
- All types of tasks and their features are functional
- Notifications for daily planning, due dates, recoccuring tasks
- Basic leveling up for game
- Single level in game

## Final Demo
Full game functionality
Finished ui

## Not adding:
- Friends
- Subtasks


</details>

## Pert & Gantt Charts

<details close>
<summary>Pert Chart (img)</summary>

![Pert GamePlan](https://github.com/cs428TAs/w2024/assets/99697554/9ba8a03d-ee54-4aca-93c9-743e58fcf123)

</details> 

- [Pert Chart (link)](https://www.canva.com/design/DAF85A-FGkc/RlZJqZNoeUB9h87HYUqQgw/edit?utm_content=DAF85A-FGkc&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

- [Gantt](https://docs.google.com/spreadsheets/d/1hZbrWPim-0oZ4ZVL65LpPjKvo2-H-UYJw5tcTWryeyQ/edit?usp=sharing)

## Architecture and Design
<details close>
<summary>Preliminary Architecture</summary>

![prelim architecture](https://github.com/cs428TAs/w2024/assets/99697554/b7fa0b82-373c-4c32-b1cb-a8949457437b)

</details>

- [Finished Design & Architecture](https://docs.google.com/document/d/1s87CJm0j2XwfMIxWv8dlj6_vMpM2Z_mvEioLxcK13gE/edit?usp=sharing)

## SQA (Test Plan)
- [Software testing plans and coding standards](https://docs.google.com/document/d/1b-XNt_QH2vpXiUQkam0pAmt3iBsttZ6p8vzmy9-gpQg/edit?usp=sharing)


