Members:

Ethan Michaelis (ethanmchls@gmail.com)

Imagine old-school Super Mario games but in a vertical format. Instead of getting to the far right side of the map, your goal is to get to the very top. Your character can be controlled with a d-pad to jump and move side-to-side in the air. There will also be obstacles and enemies approaching from the top and bottom, and you can jump off of them. There will be no double-jump like in Mario, but you can wall jump.

Technologies:
- The game would likely be programmed using Godot and gdscript. I could be convinced to use a different engine and/or language, but Godot makes 2D game dev fairly simple.
- Art would be done in a pixel art style and can be as simple as needed. The character sprite could be simple to start with as well. This can be done with Aseprite, Photoshop, Procreate, or any number of art programs.

Challenges and sub-tasks:
- We would need to create block tiles and find some way to save and load levels. This could be done using a Json 2D array of block IDs.
- Key mappings are simple in Godot, but we will need to figure out exactly how jumping works. Does the character jump straight up? Does it jump to whatever direction it's facing? Etc.
- The map will need to scroll as the character jumps.
- The character can only jump if it is on a block or touching the side of a block (with some margin for error).
- We must determine how big the levels are and create and test a few levels as a proof of concept.