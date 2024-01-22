# Members / potential members
Ethan Michaelis (ethanmchls@gmail.com)   
Darien Campbell (darienac@byu.edu)  
Zach Driskill (zadriskill@gmail.com)   
Benjamin Tolley (tolleyb999@gmail.com)   
Collin Webb (collinw6@byu.edu)   

# Overview
Imagine classic Super Mario games but in a vertical format. Instead of getting to the far right side of the map, your goal is to get to the very top. Your character can be controlled with a d-pad to jump and move side-to-side. There will also be obstacles and enemies approaching from the top and bottom, and you can jump off of them. There will be no double-jump like in Mario, but you can wall jump.

# Technologies
- The game would likely be programmed using Godot and gdscript. We could discuss using a different engine and/or language, but Godot makes sense for 2D game dev.
- Art would be done in a pixel art style and can be as simple or complex as we want. The character sprite could be simple to start with as well. This can be done with Aseprite, Photoshop, Procreate, or any number of art programs.

# Challenges and sub-tasks
- We would need to create block tiles and find some way to save and load levels. This could be done using a Json 2D array of block IDs.
- Key mappings are simple in Godot, but we will need to figure out exactly how jumping works. Does the character jump straight up? Does it jump to whatever direction it's facing? How high can in jump? Etc.
- The map will need to scroll as the character jumps.
- The character can only jump if it is on a block or touching the side of a block (with some margin for error).
- We must determine how big the levels are and create and test a few levels as a proof of concept.