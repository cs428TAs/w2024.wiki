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

# Diagram

This project includes the two marked parts of the below Growth Spurt diagram:

![GrowthSpurt](https://github.com/cs428TAs/w2024/assets/97248640/db4d7f07-8dda-4fe6-ac4f-6c5b75e54363)

# Team

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart TD;
  pm["`**Project Manager** Zarin Loosli`"];
  ca["`**Chief Architect** Hunter Corry`"];
  a["`**Architect** Ben Giles`"];
  dm["`**Development Manager** Sam Carlsen`"];
  tm["`**Testing Manager** Ben Giles`"];
  d["`**Developer** Zarin Loosli Hunter Corry Ben Giles`"];
  t["`**Tester** Hunter Corry Sam Carlsen Zarin Loosli`"];
  ca <--> pm;
  pm --> dm;
  ca --> dm;
  dm --> tm;
  ca --> a;
  dm --> d;
  tm --> t;
```
  pm --> ca;

Zarin Loosli: **Project Manager**; Developer, Tester

Hunter Corry: **Chief Architect**; Developer, Tester

Sam Carlsen: **Development Manager**; Tester

Ben Giles: **Test Manager**; Architect, Developer

