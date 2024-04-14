# Project Overview

### Git repo:
https://github.com/ethanmchls/cs428-quoridor

## The Project
The idea is to make a video game version of Quoridor so you can play with others online. This would require a server client architecture. The game logic for this should be strait forward and easy to implement. The style can be as simple or detailed as needed.

![image](https://github.com/cs428TAs/w2024/assets/90005821/e5e687bb-8b33-4435-b3ab-2ac5527b802e)

## How To Play
Quoridor is a board game played with two or four players. The point of the game is to be the first to get your pawn to the opposite end of the board. On your turn you can either move your piece or place a barrier. When placing a barrier, you must leave at least one path from each pawn to their destination. With two players, each gets 10 barriers that they can place.

### Rulebook
[Rulebook](https://cdn.1j1ju.com/medias/fe/36/08-quoridor-rulebook.pdf)

[Amazon link](https://www.amazon.com/GIGAMIC-GCQO-Quoridor/dp/B00001NTXN)

## Team Members
- Samuel Olausson
  - samolausson@gmail.com
  - (801)-797-4416
- Ethan Michaelis
  - ethanmchls@gmail.com
  - (385)-321-0020
- Garrett Sapp
  - gns24@byu.edu
  - 757-334-4629
- Michael Perkins
  - mikeperkinsmdp@gmail.com
  - (801)889.0304

## Front End
- React
- Tailwind

## Back End
- Node
- Express
- Socket.io

## Milestones
- Server administration and getting initial setup
- 2 Player, working on a local machine
- Asset creation
- Multiplayer and game lobby
- Store user data
- Game logic and rules

# Org Chart
![](https://github.com/ethanmchls/cs428-quoridor/blob/main/Org%20Chart.png)

# Roles
### Project Manager
- Oversee project and milestones to keep the project on track
- Manage communication between frontend, backend, and systems engineers
### Chief Architect
- Design the interaction between all parts of the system
- Communicate with engineers and project manager
### Systems Manager
- Maintain server and database if applicable
- Manage dependencies and configure project environment and version control
### Front-end Developer
- Design and develop front-end in React
- Coordinate with full-stack developer to create a smooth user experience
- Create assets for game objects
### Back-end Developer
- Program game logic and validate game state
- Create endpoints for interaction between the back-end and front-end
- Work with full-stack developer to create websockets
### Full-stack Developer
- Oversee the interaction between the front-end and back-end
- Work with both front-end and back-end developers on websockets and express services

# Requirements
- Demo 1: 
  - Websockets set up
  - 2 player lobby
  - Lobby view that shows current online players, shows how many you are waiting for to start game
  - When a user connects, they are sent to a lobby selection screen
- Demo 2: 
  - Game logic for 2 player
  - Game view and assets
  - Highlight available moves: for pawns and wall placement
  - Have images showing how many walls each player has left
- Final Demo: 
  - Game logic for 4 players
  - Lobby for 4 players
  - If someone disconnects, send everyone back to the lobby and display message
- What we're leaving out
  - User authentication and stats

# PERT and Gantt Charts
- [PERT](https://drive.google.com/file/d/1aZKjXZ8KnGj3N1QaUnvEUQq0W-1A1DXG/view?usp=sharing)
- [Gantt](https://docs.google.com/spreadsheets/d/1xaZPAdBGd9-kQq-9bzp5hm7zNcxcEO64OwgTAATbolY/edit?usp=sharing)

# Architecture and Design Documents
[Architecture diagram](https://drive.google.com/file/d/1Dvg_bwNnQUNs7LPxxuG3iwynZb-2AFx0/view?usp=sharing)

[Documents](https://docs.google.com/document/d/1x-Re-eNGNAawSk10Go-AyZgCXj9-rd8DSwB5PLDjcLM/edit?usp=sharing)

# Testing Plan
[Testing plan](https://docs.google.com/document/d/18znJTldI46wKoKxGr9PVdPWEr1jks6sJ8KP8OW4sMi8/edit?usp=sharing)

# Status Reports
[Week 1](https://docs.google.com/spreadsheets/d/1MWsenjQA9Igda3y_-f-m2jrq5vPjbKB7CqPwPxnR0zc/edit?usp=sharing)

[Week 2](https://docs.google.com/spreadsheets/d/1ws7_UUOr9QVPay7vNuG3Kibilx7lFZsjl0W9UR5pVS0/edit?usp=sharing)

[Week 3](https://docs.google.com/spreadsheets/d/155zqzWGDSBaECgV8lymk7wBkDEHBcczJ_h36FJaIKKw/edit?usp=sharing)

[Week 4](https://docs.google.com/spreadsheets/d/1FcGLrWrIFLUgeYPTz5VsxhBFT_gP52SN/edit?usp=sharing&ouid=109976230920604322566&rtpof=true&sd=true)

[Week 5](https://docs.google.com/spreadsheets/d/1pqOkZTZP2YqgpSr6zmO7sbCVE0K18jvd/edit?usp=sharing&ouid=109976230920604322566&rtpof=true&sd=true)

[Week 6](https://docs.google.com/spreadsheets/d/1kNRgVuzkAbogneXrmGrizaVbSjxhFuJZ/edit?usp=sharing&ouid=109976230920604322566&rtpof=true&sd=true)

[Week 7](https://docs.google.com/spreadsheets/d/1dk3Vb8uSijt_6p39JNt1LSnZ6UBox9dV/edit?usp=sharing&ouid=109976230920604322566&rtpof=true&sd=true)

[Week 8](https://docs.google.com/spreadsheets/d/17DRdBlKDYpsoJLUXwOiei6RcE8V4d8Y0/edit?usp=sharing&ouid=109976230920604322566&rtpof=true&sd=true)

[Week 9](https://docs.google.com/spreadsheets/d/1iF24TfNqJS3PrBoZ0EvSKiiJFHxN9psa/edit?usp=sharing&ouid=109976230920604322566&rtpof=true&sd=true)

[Week 10](https://docs.google.com/spreadsheets/d/1iWqNPNLiIZeDTFj02pZ588WEWKpsXv_d/edit?usp=sharing&ouid=109976230920604322566&rtpof=true&sd=true)