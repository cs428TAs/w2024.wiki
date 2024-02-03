# NOTE TO READER
Due to the fact that this project is part of a research lab, **we have chosen to limit the team to the four currently signed up.** If you still find this project utterly fascinating (this would be remarkably flattering) email me at carlsensam1@gmail.com and we can discuss possible arrangements.

# Growth Spurt Overview

The BYU Record Linking Lab specializes in finding computational methods of maintaining and growing the Family Tree on familysearch.org. Growth Spurt is an ongoing project which aims to grow the Family Tree by tracking record-person pairings which are suspected to be related (referred to as "hints" or "record hints"). When one of these hints has been verified (or "attached") via an automated or manual review process, we update the Family Tree to reflect this. Consequently, Family Search generates new hints using that new information.

## HarvesterGS

When we have verified that every person on a record has been reviewed and attached to that record, Growth Spurt (via HarvesterGS) looks at the Family Tree profiles of each person found on the record and "harvests" new hints from Family Search.

## ShakerGS

In addition to implementing this cycle, our project also includes the creation of a component called ShakerGS. This component will perform two functions: 1.) automatically decide whether to attach a hint and 2.) assign a difficulty level to a hint if it could not be automatically attached. Results from the former function will go in a separate database than results from the latter function.

## TLDR;

**In other words, Growth Spurt uses attached hints to locate brand new hints (HarvesterGS) and then attempts to attach the new hints (ShakerGS), thereby creating a self-sustaining cycle of hint attachment and hint discovery. Through this process, we hope to grow the Family Tree safely and efficiently.**

# The Project (HarvesterGS and ShakerGS)

Our project is to implement the HarvesterGS and ShakerGS components of Growth Spurt for a subset of hint types. While what we describe here represents the core functionality of the broader project, Growth Spurt contains significant extended functionality that we have not addressed here and which falls out of the realistic scope of a semester-long project.

# Status Reports
 * [CS428 Weekly Status Report.xlsx](https://github.com/cs428TAs/w2024/files/14154503/CS428.Weekly.Status.Report.xlsx)

# Diagram

This project includes the two marked parts of the below Growth Spurt diagram:

![GrowthSpurt](https://github.com/cs428TAs/w2024/assets/97248640/db4d7f07-8dda-4fe6-ac4f-6c5b75e54363)

# Team
```mermaid
flowchart BT;
  pm["<strong>Project Manager</strong><br> Zarin Loosli"];
  ca["<strong>Chief Architect</strong><br> Hunter Corry"];
  a["<strong>Architect</strong><br> Ben Giles"];
  dm["<strong>Development Manager</strong><br> Sam Carlsen"];
  tm["<strong>Testing Manager</strong><br> Ben Giles"];
  d["<strong>Developer</strong><br> Zarin Loosli<br> Hunter Corry<br> Ben Giles"];
  t["<strong>Tester</strong><br> Hunter Corry<br> Sam Carlsen<br> Zarin Loosli"];
  %% ca <--> pm;
  %% pm --- ca;
  dm --> pm;
  dm --> ca;
  tm --> dm;
  a --> ca;
  d --> dm;
  t --> tm;
```

## Role descriptions

**Project Manager:** Primary interface between the TAs and the team. Responsible for keeping track of assignments and deadlines.

**Chief Architect:** Primary source of vision and design for the project. Defines project structure and interfaces to be implemented by the _Development Manager's_ team.

**Development Manager:** Primarily responsible for implementation of the _Chief Architect_'s design. Reports to the _Project Manager_ about development progress and the _Chief Architect_ about potential issues with the design. Works with the _Testing Manager_ to coordinate testing of developed code.

**Developer:** Receives assignments from the _Development Manager_ to implement specific features, and carries them out.

**Testing Manager:** Primary responsible for the quality assurance of the final project. Ensures that the final product has complete test coverage.

**Tester:** Receives assignments from the _Testing Manager_ to implement specific tests, and carries them out.