# Dev work
* Implement proper bullet trajectory/aiming
* Implement the actual objective of a golf game (to sink a ball in a hole)
* Start looking into firing different types of guns

# Fixes/Upgrades
* still possible to enact super high force on ball
* high speed objects clip through walls/other objects
* z-rotation of ball/player offsets mouse tracking

# Graphics
* Assets for different guns

# Architecture 
* Why does BallMovement contain the code to fire bullets?
* Maybe find a better name for InputForce.cs
* All physics related functions should occur in a FixedUpdate() method (not Update())
* Use Awake() for music player (awake function is good for singleton design)

# UI
* There is no UI...

# Misc
* lots of unused variables that hasn't been cleaned up yet
* lots of debug/test code that isn't needed anymore
* math calculations in MouseTracking is a bit messy
* code style guide?
* needs more commenting
