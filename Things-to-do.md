# Dev work
* Implement the actual objective of a golf game (to sink a ball in a hole)
* Start looking into firing different types of guns
* Start looking into networking play

# Graphics
* Assets for different guns (Different skins/materials)

# Architecture 
* All physics related functions should occur in a FixedUpdate() method (not Update())
* Use Awake() for music player (awake function is good for singleton design)

# UI
* Style???

# Blender/3D Modelling
* Make maps!
* Make reusable assets

# Game Modes
* JJRENA 
* Power ups/Debuffs

# Misc
* lots of unused variables that hasn't been cleaned up yet
* lots of debug/test code that isn't needed anymore
* code style guide?
* needs more commenting

# Bugs
* Something wrong with collisions (???)
* Player is displaced from gun when hit
* No respawn
* still possible to enact super high force on ball 
* high speed objects clip through walls/other objects

# COMPLETED TASKS
* Implement proper bullet trajectory/aiming
* z-rotation of ball/player offsets mouse tracking
* math calculations in MouseTracking is a bit messy
* Local multiplayer - turn-based
* Camera tracking of ball
* There is no UI...
* Look into making assets