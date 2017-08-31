Welcome to the hardbopengine wiki!


Design Overview

Engine is consisting of tree executable projects and other module projects.

Target Platforms
* Unix/Linux including OSX
* Windows

Build Tool
* Use CMake to build projects
* CMake files are produced by MakeBuilder (https://github.com/mooming/make_builder)
 which generates CMakeLists.txt based on its directory structure
* Thus, each project should have its own directory and every files in the project should be placed in it.

Executables
* Test - Unit test application [done]
* Editor - Editor application [not yet]
* GameClient - Game application [not yet]

Modules
* System - Basic classes
* Resource - Managing resources
* Input - Keyboard, Mouse, Game-Pad
* Math - Mathematical classes
* Physics - Physics objects handling ray-check, collision, rigid-body simulation
* Render - Rendering Engine
* Terrain - 2D Height-map, 2D Vector-map, Voxel-map based terrains
* Animation - Skeletal animation, IK, Animation Graph, Blending ...
* Sound

[[Coding Rule]]