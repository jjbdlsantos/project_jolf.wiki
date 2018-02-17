# Dev work
* Implement the actual objective of a golf game (to sink a ball in a hole)
* Start looking into firing different types of guns
* Start looking into networking play
* Local multiplayer - turn-based
* Camera tracking of ball

# Fixes/Upgrades
* still possible to enact super high force on ball 
* high speed objects clip through walls/other objects

# Graphics
* Assets for different guns (Different skins/materials)

# Architecture 
* All physics related functions should occur in a FixedUpdate() method (not Update())
* Use Awake() for music player (awake function is good for singleton design)

# UI
* There is no UI...
* Style???

# Blender/3D Modelling
* Look into making assets

# Game Modes
* JJRENA 
* Power ups/Debuffs

# Misc
* lots of unused variables that hasn't been cleaned up yet
* lots of debug/test code that isn't needed anymore
* code style guide?
* needs more commenting

# COMPLETED TASKS
* Implement proper bullet trajectory/aiming
* z-rotation of ball/player offsets mouse tracking
* math calculations in MouseTracking is a bit messy