On this side, you will find a **list of all released and planned tutorials** with links to the corresponding article and source code.<br>
If you have no or little prior experience with game engine development I recommend following the tutorials in the specified order. If you already 
have decent experience and are just looking to learn a new aspect of rendering with OpenGL I recommend the list of tutorials sorted by their topic 
at the bottom of the file.

1. [Creating a Window](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#glfw) - Creating a window using the GLFW library.
2. [Rendering with Immediate Mode](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#basic-rendering) - Simple rendering using OpenGL's 
fixed function pipeline.
3. [Texturing](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#basic-rendering) - Loading and rendering images.
4. [Introduction to Shaders](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#shaders) - Introduction to OpenGL's new programmable 
pipeline.
5. [Shader Programs](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#shaders) - Shader Programs, the master of shaders.
6. [Vertex Shaders](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#shaders) - Processing vertex data.
7. [Fragment Shaders](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#shaders) - Processing pixel data.
8. [Rendering with Vertex Buffer Objects (VBOs)](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#3d-rendering) - Efficient rendering 
using VBOs.
9. [Rendering with Vertex Array Objects (VAOs)](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#3d-rendering) - Even more efficient 
rendering using VAOs.
10. [Indexed Rendering](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#3d-rendering) - Super efficient rendering using indexes.
11. [Rendering with a Transformation Matrix](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#3d-rendering) - Moving models in the 3D 
world.
12. [Rendering with a View and Projection Matrix](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#3d-rendering) - Simulating perspective 
and camera movement.
13. [Mouse Input](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#glfw) - Getting mouse input using GLFW.
14. [Keyboard Input](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#glfw) - Getting keyboard input using GLFW.
15. [Sprites](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#2d-rendering) - Rendering 2D sprites using a sprite sheet.
16. [Sprite Animation](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#2d-rendering) - Animating 2D sprites with shaders.
17. [BitMap Fonts](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#text-rendering) - Rendering fonts using bitmap font information.
18. [Signed Distance Field Fonts](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#text-rendering) - Advanced font rendering using signed 
distance fields.
19. [Creating Fonts at Runtime](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#text-rendering) - Creating bitmap fonts at runtime.
20. [Advanced GLFW](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#glfw) - Advanced techniques to control your GLFW window.
21. [Gamepad Input](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#glfw) - Getting gamepad input using GLFW.
22. [Clipboard Input](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#glfw) - Getting clipboard input using GLFW.
23. [Loading OBJ Files](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#basic-rendering) - Loading `.obj` files into a VAO.


#### Tutorials by Topic
##### GLFW
- [Creating a Window](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Creating-a-Window) - Creating a window as render target using the 
GLFW library. *([code](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/blob/master/src/glfw/Window.java))*
- [Advanced GLFW](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Advanced-GLFW) - Advanced techniques like multisampling and vsync. 
*([code]())*
- [Mouse Input](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Mouse-Input) - Getting mouse input and changing mouse behavior using 
GLFW. *([code]())*
- [Keyboard Input](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Keyboard-Input) - Getting keyboard input and changing key press 
behavior using GLFW. *([code]())*
- [Gamepad Input](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Gamepad-Input) - Getting gamepad input and changing gamepad mappings 
using GLFW. *([code]())*
- [Clipboard Input](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Clipboard-Input) - Getting and setting clipboard values using GLFW. 
*([code]())*
##### Basic Rendering
- [Immediate Mode](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Rendering-with-Immediate-Mode) - Simple rendering using OpenGL's old fixed function 
pipeline. *([code]())*
- [Texturing](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Texturing) - Loading and rendering images with immediate mode. 
*([code]())*
- [Loading OBJ Files](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Loading-OBJ-Files) - Loading an `.obj` model file into a VAO. 
*([code]())*
##### 3D Rendering
- [Vertex Buffer Objects (VBOs)](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/VBOs) - Efficient rendering using VBOs to store vertex 
data on the graphics card. *([code]())*
- [Vertex Array Objects (VAOs)](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/VAOs) - Even more efficient rendering using VAOs by 
connecting multiple VBOs. *([code]())*
- [Indexed Rendering](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Indexed-Rendering) - Super efficient rendering using indexes to 
shorten vertex data. *([code]())*
- [Transformation Matrix](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Transformation-Matrix) - Moving models in the 3D world with 
shaders. *([code]())*
- [View and Projection Matrix](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/View-and-Projection-Matrix) - Simulating perspective and 
camera movement with shaders. *([code]())*
##### 2D Rendering
- [Sprites](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Sprites) - Rendering 2D sprites with shaders using a sprite sheet. 
*([code]())*
- [Sprite Animation](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Sprite-Animation) - Animating 2D sprites with shaders. 
*([code]())*
##### Text Rendering
- [BitMap Fonts](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Bitmap-Fonts) - Rendering fonts with shaders using bitmap font 
information. *([code]())*
- [Signed Distance Field Fonts](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Signed-Distance-Field-Fonts) - Advanced font rendering 
with shaders using signed distance fields to produce scalable text. 
*([code]())*
- [Generating Fonts at Runtime](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Generating-Fonts-at-Runtime) - Creating bitmap fonts at 
runtime instead of manually generating bitmap fonts. 
*([code]())*
##### Shaders
- [Introduction to Shaders](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Introduction-to-Shaders) - Introduction to OpenGL's fast new 
programmable shader pipeline. *([code]())*
- [Shader Programs](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Shader-Programs) - Shader Programs, the master of shaders and how to 
manipulate shader values at runtime. *([code]())*
- [Vertex Shaders](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Vertex-Shaders) - Processing vertex data using a vertex shader. 
*([code]())*
- [Fragment Shaders](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Fragment-Shaders) - Processing pixel data using a fragment shader. 
*([code]())*
