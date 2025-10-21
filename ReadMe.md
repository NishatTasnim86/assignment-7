 Rotating Yellow Rectangle (OpenGL)
 Overview

This program creates a simple animated rectangle using OpenGL (GLFW + GLAD + GLM).
The rectangle smoothly moves diagonally (up & right) while its color oscillates (green ↔ black) over time.

 Features

Uses GLFW for window/context creation

Uses GLAD for OpenGL function loading

Uses GLM for matrix transformations

Animated translation using sin(time)

Smooth color transition using uniform variables

 How It Works

Creates shaders for vertex and fragment processing.

Builds a rectangle from two triangles.

Continuously:

Calculates translation and color changes using time.

Updates uniforms for transformation and color.

Draws the rectangle each frame.

 Build & Run
Requirements

C++ compiler (GCC/Clang/MSVC)

GLFW

GLAD

GLM

stb_image.h (already included)

Compile Example (Linux/Mac)
g++ main.cpp -lglfw -ldl -lGL -lX11 -lpthread -lXrandr -lXi -o rectangle
./rectangle

Windows (MinGW)
g++ main.cpp -Iinclude -Llib -lglfw3 -lopengl32 -lgdi32 -o rectangle.exe
rectangle.exe

 Output

A rectangle appears in the window.

It moves smoothly along both axes.

Its color changes between green and black continuously.

 Author

Nishat Tasnim
OpenGL Animation Example – 2025
