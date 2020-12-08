# Summary
Hello, welcome to Chopper War game development, this is a solid C++ project that can help to polish the OOP programming skill and get a idea how game development works. This project will also help to experience other techniques like SDL for graphics rendering, Lua scripting to manage game assets and some C++ 11 features. The project is a simple 2D game but requires lots of coding from scratch, you can controll the chopper player by W (up),A(left),S(down),D(right) on the keyboard, and as long as it hits the enemy or hit by the projectiles, the game exits, as shown in the gif demo.

![Demo](https://github.com/jiaweizhong/2DChopperGameEngine/blob/main/Demo.gif)

***

# Setup
The project is initially built on linux (ubuntu), but I believe it can be easily ported to other platforms with minimal changes. We do need to install some libraries that help to run the executable, such as Lua, SDL etc. It uses a make file to compile with native gcc compiler, not extra IDE is required. The SDLSetup.txt should show the details of project setup.

***
# Project Hierachy
The project folder includes following folder:
* src (C++ source code)
* lib (helper libraries like glm for mathematics)
* assets (all the textures/assets used in the game)

The whole project is built on a "Entity-Component" architecture, while entity class refers to each of the units/sprites in the game and components describe the behavior/features of entity, e.g. the "player" entity will have:
* transform component for its location/velocity
* sprite component to for its texture/animation
* collider component to handle its collision with other entities
* keyboard component to control its tranformation

There are also several controller/manager classes that helps to boil down the problem. The UML_Chart.jpg can help you better understand the complicated class relationship:
![UML](https://github.com/jiaweizhong/2DChopperGameEngine/blob/main/UML_Chart.jpg)

Hope you enjoy!
