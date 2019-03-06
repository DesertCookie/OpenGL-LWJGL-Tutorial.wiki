This article will walk you through the basic steps of rendering something using OpenGL. Though OpenGL's Immediate Mode was declared deprecated in 
OpenGL 3.3 upwards, it is a good place to start because it requires the same set-up process as the new shader-based rendering pipeline we will go on 
using later and introduces you to the basics of rendering.


1. [Setting up OpenGL](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Rendering-with-Immediate-Mode#1-setting-up-opengl)
2. [Starting and Stopping Rendering](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Rendering-with-Immediate-Mode#2-starting-and-stopping-rendering)
3. [OpenGL's Coordinate System(s)](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Rendering-with-Immediate-Mode#3-opengls-coordinate-systems)
4. [Rendering a Quad](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Rendering-with-Immediate-Mode#4-rendering-a-quad)
5. [Coloring the Quad](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Rendering-with-Immediate-Mode#5-coloring-the-quad)
6. [Rendering the Quad using `GL_TRIANGLES`](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Rendering-with-Immediate-Mode#6-rendering-the-quad-using-gl_triangles)

---

*Reading time: ~10 minutes*

All rendering-related code will go in a class `RenderManager` in the `opengl` package. You can find this class 
[here](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/blob/master/src/opengl/RenderManager.java). I recommend you take a brief look at this 
class before continuing to get a rough idea of what this class will be doing in the end.<br>
An example of using both the `Window` and `RenderManager` class for you to test can be found 
[here](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/blob/master/test/ImmediateModeRendering.java).


#### 1. Setting up OpenGL
We made sure to tell GLFW to be ready for creating the rendering context using `glfwMakeContextCurrent( windowHandle )`, but haven't actually 
created the OpenGL rendering context. This can be done by calling `GL.createCapabilities()`.

After context creation OpenGL allows us to configure the rendering behavior using `glEnable` and `glDisable` found in the class `GL11` (this class 
contains functionality from OpenGL 1.1; similarly `GL30` contains OpenGL functionalities from the release 3.0). For now, we will only change one 
setting that enables transparency allowing us to draw transparent quads in a second:
 ```java
GL11.glEnable( GL11.GL_BLEND );
GL11.glBlendFunc( GL11.GL_SRC_ALPHA,GL11.GL_ONE_MINUS_SRC_ALPHA );
 ```
In later tutorials more will be added to this list, so keep in mind where to find it.

There also needs to be a method resetting the content of the frame buffer every frame - otherwise, we would be drawing over the existing content, 
which makes for an interesting effect but isn't what we want. This can be done by calling 
`GL11.glClear( GL11.GL_COLOR_BUFFER_BIT | GL11.GL_DEPTH_BUFFER_BIT )` to clear both the stored color data and the stored information about the depth 
of vertices.

We can also change the color this reset buffer has: `glClearColor( 1F,1F,1F,1F )`. This method expects four `float`s and allows us to change the 
background color of the empty frame buffer, which by default is black; we changed it to be white and non-transparent (colors range from `0.0` to 
`1.0`.


#### 2. Starting and Stopping Rendering
To begin the rendering process in Immediate Mode we have to start a new drawcall to the graphics card, indicating we will be sending data its way. 
This data can be information about a single point (vertex), the color that vertex should be or a coordinate that corresponds to a texture to specify 
which part of the texture this vertex should get its colors from. We will only get into drawing a colored quad in this article and extend the 
rendering to include images in the [Texturing](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki#texturing) tutorial.

To start a drawcall we have to call `GL11.glBegin( int )`, the parameter being the shape we want to draw, in our case `GL11.GL_QUADS`. To later end 
that drawcall we have to call `GL11.glEnd()`.


#### 3. OpenGL's Coordinate System(s)
The coordinate system used by OpenGL is a right-handed three-dimensional coordinate system in which the axes are defined as follows:
<p align="center"><img src="https://i.imgur.com/4zpT5iR.png" alt="OpenGL coordinate system" height="400"></p>
Instead of using pixel-perfect coordinates, meaning one pixel of the monitor corresponds to one unit in OpenGL, the edges of the window have the 
following coordinates:
<p align="center"><img src="https://i.imgur.com/Ebyqts0.png" alt="OpenGL screen coordinates" height="400"></p>
To keep this in mind is important when we attempt to render a quad in a second.


#### 4. Rendering a Quad
Now that we know how to work with OpenGL's coordinates we can put together a list of vertex positions that will display a centered quad:
<p align="center"><img src="https://i.imgur.com/u9BBHD4.png" alt="Coordinates for a quad" height="400"></p>

```java
-0.5, 0.5, 0.0, // vertex 0
-0.5, -0.5, 0.0, // vertex 1
0.5, -0.5, 0.0, // vertex 2
0.5, 0.5, 0.0 // vertex 3
```
Note that we have to work with floats everywhere. OpenGL provides methods to specify vertex positions as `double` but it's best to use `float` to 
follow conventions. It also is convention to specify vertices in counter-clockwise order, which is why in the second line we change the y-coordinate 
instead of the x-coordinate and so forth.

To relay these vertex positions to the graphics card we can use `glVertex3f( float,float,float )`, but since we're only drawing a 2D quad we can 
also use `glVertex2f( float,float )` and completely omit the z-coordinate. This puts all quads at position `0` on the z-axis, which - looking at our 
list of vertex positions above - they would be at anyway.

I wrapped the functionality to draw a rectangle in a method that takes in the position and size of the quad and calculates the vertex positions 
accordingly:
```java
public void drawQuad( float x,float y,float w,float h ) {
    GL11.glBegin( GL11.GL_QUADS );
    GL11.glVertex2f( x,y );
    GL11.glVertex2f( x,y + h );
    GL11.glVertex2f( x + w,y + h );
    GL11.glVertex2f( x + w,y );
    GL11.glEnd();
}
```
Quads drawn by this method have their origin in the bottom left corner instead of having it in the center. It is at the bottom left because the 
y-axis is pointing upwards in OpenGL - as we know since the last chapter.


#### 5. Coloring the Quad
Telling OpenGL the color of a vertex is as easy as calling `glVertexColor4f( float,float,float,float )` and specifying the red, green, blue and 
alpha value as `float`s between `0.0` and `1.0`. The specified color gets applied to all following vertex declarations until a new color is 
specified.

If you want you can use the `Color` class in `java.awt` as a parameter for your render method. Since it stores color values in ranges from `0` to 
`255` though, you have to convert this by dividing through 255:
```
float red = color.getRed() / 255.0F;
// ...
```
*Don't forget to calculate with `float` values instead of `int`s to get decimals!*


#### 6. Rendering the Quad using `GL_TRIANGLES`
We just rendered a quad using `GL_QUADS` in the `glBegin` method. Why would we do the same using `GL_TRIANGLES` now? Well, most models only consist 
out of triangles and it is generally a good idea to keep all rendering limited to triangles (for now). This means we will have to specify a total of 
six vertices instead of four. Right now this will look like we are making the rendering worse because we have to specify more data to get the same 
result, but once we get into shaders and rendering using indices we can draw these 6 vertices, while only specifying 4 vertex positions - it's a 
little bit like magic.

Just for reference, this is how getting our vertex position now looks visualized:
<p align="center"><img src="https://i.imgur.com/SVTCF9o.png" alt="Coordinates for a quad using triangles" height="400"></p>


This is how the vertex declaration in your `drawQuad`-method should look like now:
```java
GL11.glVertex2f( x,y ); // vertex 0
GL11.glVertex2f( x,y + h ); // vertex 1
GL11.glVertex2f( x + w,y + h ); // vertex 2
GL11.glVertex2f( x + w,y + h ); // vertex 2
GL11.glVertex2f( x + w,y ); // vertex 3
GL11.glVertex2f( x,y ); // vertex 0
```
Rendering now truly is as easy as pie. Just call this draw method in your game loop 
([example](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/blob/master/test/ImmediateModeRendering.java)) before swapping your window buffers 
and after clearing the screen and you should see a quad, made up of triangles.


#### Bonus
If you want to render using screen space coordinates instead, you can easily convert between them like this (this positions the origin in the top 
left; `x`, `y`, `w` and `h` being the position and size as `int`s in pixels):
```java
float fx = x * 2.0F / window.getWidth() - 1;
float fy = y * -2.0F / window.getWidth() + 1;
float fw = (float) w * 2 / window.getWidth();
float fh = (float) h * -2 / window.getHeight();
```
I created a method `drawPixelPerfectQuad( int,int,int,int,Color )` for this. Keep in mind though that the windows title bar counts as height too. On 
Windows the title bar already occupies 30 pixels. A quad positioned at `x:50` and `y:50` like in 
[this example](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/blob/master/test/ImmediateModeRendering.java#L23) would look like it's closer 
to the top.

---

This is a shortened version of how my class 
[RenderManager](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/blob/master/src/opengl/RenderManager.java) looks now:

```java
public RenderManager() {
    GL.createCapabilities();
    GL11.glClearColor( 1F,1F,1F,1F );
    GL11.glEnable( GL11.GL_BLEND );
    GL11.glBlendFunc( GL11.GL_SRC_ALPHA,GL11.GL_ONE_MINUS_SRC_ALPHA );
}
```
```java
public void clearScreen() {
    GL11.glClear( GL11.GL_COLOR_BUFFER_BIT | GL11.GL_DEPTH_BUFFER_BIT );
}
public void drawQuad( float x,float y,float w,float h,Color color ) {
    GL11.glBegin( GL11.GL_QUADS );
    
    GL11.glColor4f( color.getRed() / 255.0F,color.getGreen() / 255.0F,color.getBlue() / 255.0F,color.getAlpha() / 255.0F );
    
    GL11.glVertex2f( x,y );
    GL11.glVertex2f( x,y + h );
    GL11.glVertex2f( x + w,y + h );
    GL11.glVertex2f( x + w,y );
    
    GL11.glEnd();
}
public void drawBetterQuad( float x,float y,float w,float h,Color color ) {
    GL11.glBegin( GL11.GL_TRIANGLES );
    
    GL11.glColor4f( color.getRed() / 255.0F,color.getGreen() / 255.0F,color.getBlue() / 255.0F,color.getAlpha() / 255.0F );
    
    GL11.glVertex2f( x,y );
    GL11.glVertex2f( x,y + h );
    GL11.glVertex2f( x + w,y + h );
    
    GL11.glVertex2f( x + w,y + h );
    GL11.glVertex2f( x + w,y );
    GL11.glVertex2f( x,y );
    
    GL11.glEnd();
}
public void drawPixelPerfectQuad( Window window,int x,int y,int w,int h,Color color ) {
	float fx = x * 2.0F / window.getWidth() - 1;
	float fy = y * -2.0F / window.getWidth() + 1;
	float fw = (float) w * 2 / window.getWidth();
	float fh = (float) h * -2 / window.getHeight();
	this.drawBetterQuad( fx,fy,fw,fh,color );
}
```
