# Description

Togetherly is an app that will allow parents to assign chores to one or more kids and will allow kids to earn rewards for completing their assigned chores.

<details>
<summary><b>Original description from project proposal</b></summary>

The idea of this project is to create an app for parents to manage schedules, chores, incentives, and rewards for their kids. I grew up with random chore schedules on a sheet of paper that never lasted. Family planning for a family of 8 was a huge endeavor every week, trying to manage everyone's busy schedules and keep track of everything. The friend who gave me the idea said his sister would die for something like this to help with her family, so I thought it would make a great project.

</details>


# Deliverables

* [Organization chart](#org-chart)
* [Requirements](https://docs.google.com/document/d/1ohHp3yJdaSCTz_mtaSaosNmd9tqkvOUrg58utH8N4oI/edit?usp=sharing)
* [Gantt chart (latest snapshot)](https://app.instagantt.com/shared/s/1206626174587804/latest) and [PERT chart](https://drive.google.com/file/d/1-PqNbe6985xaLHbR6ymEZovyTMGg1oJJ/view?usp=sharing)
* [Architecture and design](https://docs.google.com/document/d/1NPbyIEzYNgzG5k7KAXYoS8LmDh26mS7brR3meQ0EzK8/edit?usp=sharing)
* [Test Plan](https://docs.google.com/document/d/1cxy9L_coIIKXruSXMO7q2uiB5m7o4aIP-l4YrAS4LCg/edit?usp=sharing)


# Weekly Status Reports

Each week's status report will run from the start of the previous Friday to the end of Thursday that week. A link to the most recent status report can be found below, with previous weeks available in the collapsible section beneath it.

**Current Status Report:** [#10 - 29 March to 13 April 2024](https://docs.google.com/spreadsheets/d/10rAKskpSJFix2V7lu-DuAe6fBt_S-lnS/edit?usp=sharing&ouid=103392720121892855818&rtpof=true&sd=true)

<details>
<summary><b>Previous Status Reports</b></summary>

* [#01 - 26 January to 1 February 2024](https://docs.google.com/spreadsheets/d/1-7EuYGh-rk8Q916AEtS0vH1RGSCERnFD/edit?usp=drive_link&ouid=103392720121892855818&rtpof=true&sd=true)
* [#02 - 2 February to 8 February 2024](https://docs.google.com/spreadsheets/d/1-KF8XULPeFCGfrtvUUyq7_Eejo5TPBiL/edit?usp=drive_link&ouid=103392720121892855818&rtpof=true&sd=true)
* [#03 - 9 February to 15 February 2024](https://docs.google.com/spreadsheets/d/1-S9vAlOz4T4iape8oGc1-CdwHZnMRC_2/edit?usp=drive_link&ouid=103392720121892855818&rtpof=true&sd=true)
* [#04 - 16 February to 22 February 2024](https://docs.google.com/spreadsheets/d/100uNl5mC0AWlSghMMM-QePVuH5Ee7n9R/edit?usp=sharing&ouid=103392720121892855818&rtpof=true&sd=true)
* [#05 - 23 February to 29 February 2024](https://docs.google.com/spreadsheets/d/10JjmPAOrq56SZRh7_CUZaKXp2Ov0Rufr/edit?usp=drive_link)
* [#06 - 1 March to 7 March 2024](https://docs.google.com/spreadsheets/d/10KykZ8fGey-2qPx1WhLQpdyHWy7s7Iou/edit?usp=sharing&ouid=103392720121892855818&rtpof=true&sd=true)
* [#07 - 8 March to 14 March 2024](https://docs.google.com/spreadsheets/d/10MBZRcL76u0xpBhPPnF0fWn8McfAUSOV/edit?usp=sharing&ouid=103392720121892855818&rtpof=true&sd=true)
* [#08 - 15 March to 21 March 2024](https://docs.google.com/spreadsheets/d/10bVqxc4vm86cozIfZGQzckXUYo_ZEsnW/edit?usp=drive_link&ouid=103392720121892855818&rtpof=true&sd=true)
* [#09 - 22 March to 28 March 2024](https://docs.google.com/spreadsheets/d/10p8z4C5vfrZ5vcTecaalXIe-SByijV3J/edit?usp=drive_link&ouid=103392720121892855818&rtpof=true&sd=true)

</details>


# Team Organization

Nathan Walker | *Project Manager, Quality Assurance Lead*  
Kylie Callaway | *Chief Architect, Library & Configuration Manager, Front-end Business Logic Developer*  
Andrew Thibaudeau | *UI Designer & Developer*  
Ryan Harper | *Database Developer*

## Org Chart

![Org Chart](https://drive.usercontent.google.com/download?id=1-Inc94C7PhCdFqnAg_kWM6CPslOqfzgl&export=download&v=3)

## Roles and Responsibilities

**Project Manager** - Nathan Walker

- Facilitate team meetings and maintain meeting notes
- Maintain the project wiki
- Maintain the task board in Asana
- Contact team members periodically to remind them of tasks and check in on progress
- Fill out and submit the weekly status report
- Report to the TA/professor

**Chief Architect** - Kylie Callaway

- Design the high-level modules of the app
- Define the interfaces between modules
- Design the flow between pages of the app

**UI Designer & Developer** - Andrew Thibaudeau

- Design the layout and style of the GUI
- Implement the GUI in Flutter

**Front-end Business Logic Developer** - Kylie Callaway

- Implement the model classes in Dart
- Implement the providers that connect the UI and service layers
- Coordinate with the UI and Database developers
- Work with the Chief Architect to refine interface definitions

**Database Developer** - Ryan Harper

- Implement the Chief Architect's database design in Supabase using SQL
- Integrate the database into the Flutter app

**Quality Assurance Lead** - Nathan Walker

- Review pull requests or delegate reviews as needed
- Ensure adequate unit test coverage

**Library & Configuration Manager** - Kylie Callaway

- Maintain the configuration and dependencies of Flutter project
- Maintain GitHub pages and any CI/CD pipelines
- Curate new libraries for critical functionality


# Key Technologies

## Front-end

* UI Framework: Flutter
* Programming Language: Dart

## Back-end

* Database: Supabase


# Other Resources

* [Team Meeting Notes](https://drive.google.com/drive/folders/1csmw0Z74vGDFJxcxIrFRjFqyae1fqSnZ?usp=sharing)
* [Repository](https://github.com/Delta-Apps-LLC/togetherly)
* [Task Board](https://app.asana.com/0/1206626174587804/1206626174587804)
