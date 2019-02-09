In this article, we'll walk through the steps required to create a window using the GLFW library and how to manipulate basic properties of that 
window like title, position or size. You can find GLFW's documentation about window creation [here](https://glfw.org/docs/latest/window_guide.html) 
and behind every element in the following table of contents.

1. [Initialization](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Creating-a-Window#1-initialization) *(see 
[GLFW Wiki](https://glfw.org/docs/latest/intro_guide.html#intro_init))*
2. [Window Creation Hints](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Creating-a-Window#2-window-creation-hints) *(see 
[GLFW Wiki](https://glfw.org/docs/latest/window_guide.html#window_hints))*
3. [Window Creation](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Creating-a-Window#3-window-creation) *(see 
[GLFW Wiki](https://glfw.org/docs/latest/window_guide.html#window_creation))*
4. [Changing Window Properties](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Creating-a-Window#4-changing-window-properties) *(see 
[GLFW Wiki](https://glfw.org/docs/latest/window_guide.html#window_properties))*
5. [Showing and Updating the Window](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Creating-a-Window#5-showing-and-updating-the-window) *(see GLFW Wiki 
[here](https://glfw.org/docs/latest/window_guide.html#window_hide) and [here](https://glfw.org/docs/latest/window_guide.html#window_events))*
6. [Memory Management and Termination](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Creating-a-Window#6-memory-management-and-termination) 
*(see GLFW Wiki [here](https://glfw.org/docs/latest/window_guide.html#window_destruction) and 
[here](https://glfw.org/docs/latest/intro_guide.html#intro_init_terminate))*

---

*Reading time: ~10 minutes*

I will concentrate all window related functionalities in a class named `Window` I created in the package `glfw` and recommend you take a look at the 
finished `Window` class [here](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/blob/master/src/glfw/Window.java) before continuing to get a 
better idea of what we will have at the end of this tutorial.


#### 1. Initialization
As a native library deeply tied into your operating system GLFW needs to be initialized in order for most calls to work. This can be done by simply 
calling: `GLFW.glfwInit()`. This method returns a `boolean`, in case of a failed initialization when the computer doesn't support GLFW for instance 
the return value will be `false`. We have to make sure the initialization process was successful before continuing:
```java
boolean success;
success = GLFW.glfwInit();
if(!success) throw new IllegalStateException( "GLFW initialization failed" );
```
In order to get meaningful error output, it is generally a good idea to define a `GLFWErrorCallback` like this (this can also be done before 
initializing GLFW):
```java
GLFWErrorCallback.createPrint( System.err ).set();
```
It makes sense calling our initialization code in the constructor of our `Window` class, but we need to ensure it only gets called once. A static 
`boolean` to keep track if GLFW has been initialized and wrapping our initialization code in an if-statement does the trick:
```java
private static boolean glfwInitialized;
```
```java
if(!glfwInitialized) {
    // initialization code
    glfwInitialized = true;
}
```


#### 2. Window Creation Hints
Window creation hints are properties that - as the name suggests - can only be changed before a window is created. GLFW has different types of 
window hints which you can read about [here](https://www.glfw.org/docs/latest/window_guide.html#window_hints_values).<br>
If you plan on working with multiple windows it's always smart to reset the window hints to their default values using 
`GLFW.glfwDefaultWindowHints()`.<br>
Changing the value of a window hint can be done by calling `GLFW.glfwWindowHint( hint,value )`; hints and values are available as constants in the 
`GLFW` class.<br>
There are some window creation hints I always change when creating a new window:
```java
GLFW.glfwWindowHint( GLFW.GLFW_RESIZABLE,GLFW.GLFW_FALSE ); // user cannot resize window
GLFW.glfwWindowHint( GLFW.GLFW_VISIBLE,GLFW.GLFW_FALSE ); // window is not automatically visible after creation
```
It also can be useful to know how to specify the version of OpenGL you want your window to use as GLFW also takes care of creating the OpenGL 
context used for rendering. By applying these window hints we make sure OpenGL 3.3 is used which is required for later tutorials:
```java
GLFW.glfwWindowHint( GLFW.GLFW_CONTEXT_VERSION_MAJOR,3 );
GLFW.glfwWindowHint( GLFW.GLFW_CONTEXT_VERSION_MINOR,3 );
```


#### 3. Window Creation
After initializing GLFW and making sure the created window has the desired properties on creation we can command GLFW to create the actual window. 
This is done by calling `GLFW.glfwCreateWindow( width,height,title,monitor,share )`. While the first three parameters are rather easy to grasp 
`monitor` and `share` require some explanation:
 - `monitor` refers to the monitor we want the window to be displayed on when in fullscreen mode. Setting this to `MemoryUtil.NULL` will cause the 
window to be displayed in normal windowed mode.
 - `share` can be used to create a second OpenGL context on a second thread for example. Also setting this to `MemoryUtil.NULL` is a good idea for 
now.

The method `glfwCreateWindow` returns a `long` by which we can identify the window. GLFW itself does not handle windows as objects and the id of a 
window is used to interact with it; this value is referred to as the *window handle*.<br>
Let's add a field `private long glfwWindow` in our class and then create the window, saving the window handle in `glfwWindow`:
```java
glfwWindow = GLFW.glfwCreateWindow( 1280,720,"Window Title",MemoryUtil.NULL,MemoryUtil.NULL );
```
Window creation can fail at this stage not returning any value which means we have to make sure the window creation was successful:
```java
if(glfwWindow == MemoryUtil.NULL) throw new IllegalStateException( "GLFW window creation failed" );
```
Common reasons for the window creation failing are:
- GLFW was not initialized.
- Problems with the window creation hints (e.g. unsupported version of OpenGL).
- The specified width or height value is negative or zero.


#### 4. Changing Window Properties
Certain properties of a window - basically all that ar not rendering context related - can be changed using GLFW's static 
`glfwSet...( windowHandle,value )` methods. Here's a list of the most useful set-methods:
```java
GLFW.glfwSetWindowTitle( windowHandle,title );
GLFW.glfwSetWindowSize( windowHandle,width,height );
GLFW.glfwSetWindowPos( windowHandle,xPos,yPos );
```
Get-methods require some explanation as they don't directly return the requested value but require a target for the requested value(s) to be 
specified:
```java
int[] xPosArray = new int[1];
int[] yPosArray = new int[1];
GLFW.glfwGetWindowPos( windowHandle,xposArray,yposArray ); // example of getting the window position
int xPos = xposArray[0];
int yPos = yposArray[0];
```
Some set-methods like `glfwSetWindowTitle` have no corresponding get-method and have to be retrieved differently (see 
[Advanced GLFW](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Advanced-GLFW)). It also is important to keep in mind that these get- and 
set-methods cannot be called while `glfwWindow` is still `NULL` meaning using these methods before `glfwCreateWindow` is impossible.


#### 5. Showing and Updating the Window
We previously set the window hint `GLFW_VISIBLE` to be `false` to hide our window until we are ready to show it. In between window creation and 
showing the window there usually are a few more steps like setting up OpenGL and loading resources for a splash screen. Setting up OpenGL actually 
is something we still have to do by calling `GLFW.makeContextCurrent( windowHandle )` after the window creation.<br>
We now can show our window by calling `GLFW.glfwShowWindow( windowHandle )`. Hiding it again - which can be done at any point for example while 
changing the windows position and size when the user changed the in-game settings follows the same principle `GLFW.glfwHideWindow( windowHandle )`.

In order for GLFW windows to function, they regularly have to communicate with the operating system to get information like if the exit button 
has been pressed or if the user has pressed a key (see [Keyboard Input](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Keyboard-Input)). 
GLFW does this when `GLFW.pollEvents()` is called. This method is not bound to a particular window and should only be called once per frame which is 
why it is smart to wrap this in a static method instead of a regular method.<br>
A second method called `glfwSwapBuffers( windowHandle )` needs to be called every iteration of your game loop after everything has been rendered and 
before the screen is reset and the rendering process for the next frame begins. This method signals the window to change the position of the front 
and back buffers making the image that was rendered to the back buffer appear on screen while the old front buffer can be reset and now is rendered 
to as the new back buffer.


#### 6. Memory Management and Termination
Because GLFW windows are native objects they allocate resources Java has no access to. To destroy these resources after a window is no longer needed 
we have to call `GLFW.glfwDestroyWindow( windowHandle )`.<br>
By default, the window will not close itself when the user clicks the exit button which is why there is a method 
`GLFW.glfwWindowShouldClose( windowHandle )` that returns `true` if the exit button has been pressed. You then have to make sure your game exits 
correctly and calls the aforementioned `glfwDestroyWindow` method.

If you are closing your game you also want to get rid of the native resources GLFW has piled up since calling `glfwInit`. This can be done with the 
method `GLFW.glfwTerminate()`.

---

This is a shortened version of how [my class](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/blob/master/src/glfw/Window.java) looks now:
```java
private static boolean glfwInitialized;
private long glfwWindow;
```
```java
public Window() {
    if(!glfwInitialized) {
        GLFWErrorCallback.createPrint( System.err ).set();
        
        boolean success;
        success = GLFW.glfwInit();
        if(!success) throw new IllegalStateException( "GLFW initialization failed" );
        
        glfwInitialized = true;
    }
    
    GLFW.glfwDefaultWindowHints();
    GLFW.glfwWindowHint( GLFW.GLFW_RESIZABLE,GLFW.GLFW_FALSE );
    GLFW.glfwWindowHint( GLFW.GLFW_VISIBLE,GLFW.GLFW_FALSE );
    GLFW.glfwWindowHint( GLFW.GLFW_CONTEXT_VERSION_MAJOR,3 );
    GLFW.glfwWindowHint( GLFW.GLFW_CONTEXT_VERSION_MINOR,3 );
    
    glfwWindow = GLFW.glfwCreateWindow( 1280,720,"Window Title",MemoryUtil.NULL,MemoryUtil.NULL );
    if(glfwWindow == MemoryUtil.NULL) throw new IllegalStateException( "GLFW window creation failed" );
    
    GLFW.glfwMakeContextCurrent( glfwWindow );
}
```
```java
public static void pollEvents() {
    GLFW.glfwPollEvents();
}
public static void terminateGlfw() {
    GLFW.glfwTerminate();
}
```
```java
public void setTitle( String title ) {
    GLFW.glfwSetWindowTitle( glfwWindow,title );
}
public void setSize( int width,int height ) {
    GLFW.glfwSetWindowSize( glfwWindow,width,height );
}
public void setPos( int xPos,int yPos ) {
    GLFW.glfwSetWindowPos( glfwWindow,xPos,yPos );
}
public int getWidth() {
    int[] widthArray = new int[ 1 ];
    GLFW.glfwGetWindowSize( glfwWindow,widthArray,null );
    return widthArray[ 0 ];
}
public int getHeight() {
    int[] heightArray = new int[ 1 ];
    GLFW.glfwGetWindowSize( glfwWindow,null,heightArray );
    return heightArray[ 0 ];
}
public int getXPos() {
    int[] xPosArray = new int[ 1 ];
    GLFW.glfwGetWindowPos( glfwWindow,xPosArray,null );
    return xPosArray[ 0 ];
}
public int getYPos() {
    int[] yPosArray = new int[ 1 ];
    GLFW.glfwGetWindowPos( glfwWindow,null,yPosArray );
    return yPosArray[ 0 ];
}
```
```java
public void show() {
    GLFW.glfwShowWindow( glfwWindow );
}
public void hide() {
    GLFW.glfwHideWindow( glfwWindow );
}
public void swapBuffers() {
    GLFW.glfwSwapBuffers( glfwWindow );
}
public void destroy() {
    GLFW.glfwDestroyWindow( glfwWindow );
}
```
