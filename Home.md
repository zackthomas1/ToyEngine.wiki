Welcome to the ToyEngine wiki!

# Overview

Toy Engine is a simplistic OpenGL game engine. The purpose of the project is to create a test bed for learning and explore computer graphics topics. 
The overall goal of this project is to build a simple/basic game engine for the purpose of learning about graphics programming. The engine will have a . To start OpenGL will rasterization l

# Goals 
* Learn about game engine/software architecture. Particularly C++ applications.
* Build an engine that I can later use to learn other topics such as physics, rendering, and
* Create a test suite for engine 

# Development

## Phase 1 - Basic Desktop Application
* Basic C++ desktop windows application
* Logging using spdlog
* Basic interface built with ImGUI 
* 3D rendering with basic lighting model (phong)
* Import 3D models at runtime using assimp library.

## Phase 2 
* More advanced Lighting model (Disney PBR)

## Phase 3
* Add physics engine (Bullet)

# Features
* Cluster Deferred Rendering
* Physical Basic Rendering (BDRF)
* Basic physics (Bullet Physics Engine)
* Basic UI using ImGUI
* Test suite

Technologies
* OpenGL - Graphics API
* ImGUI - Graphic User Interface library
* Spdlog - Logging library
* assimp - Model importing
* bulletphysics - Physics library

## Software Object Model

* Is your game engine designed in an object-oriented manner?

yes the engine in designed in an object-oriented manner

* What language will you use? C? C++? Java? OCaml?

C++

* How will the static class hierarchy be organized? One giant monolithic
hierarchy? Lots of loosely coupled components?

* Will you use templates and policy-based design, or traditional polymorphism?

Transitional polymorphism

* How are objects referenced? Straight old pointers? Smart pointers?
Handles?
Smart Pointers

* How will objects be uniquely identified? By address in memory only?
By name? By a global unique identifier (GUID)?


* How are the lifetimes of game objects managed?

Resource Acquisition Is Initialization (RAII) - programming technique where the lifetime of a resource (like memory, files, or network connections) is tied to the lifetime of an object. Essentially, when an object is created (initialized), it acquires the resource, and when the object is destroyed (goes out of scope or is explicitly deleted), the resource is automatically released. 

* How are the states of the game objects simulated over time?






