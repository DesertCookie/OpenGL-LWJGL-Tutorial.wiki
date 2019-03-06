In this article we'll go into some more advanced functionalities GLFW provides like easy multisampling and vsync, as well as creating fullscreen or 
windowed fullscreen windows. You can find GLFW's documentation about these topics [here](https://glfw.org/docs/latest/window_guide.html) and 
behind every element in the following table of contents.


1. [Monitors](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Advanced-GLFW#1-monitors) *(see 
[GLFW Wiki](https://glfw.org/docs/latest/monitor_guide.html))*
2. [GLFWVidMode](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Advanced-GLFW#2-glfwvidmode) *(see 
[GLFW Wiki](https://glfw.org/docs/latest/monitor_guide.html#monitor_modes))*
3. [Fullscreen Mode](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Advanced-GLFW#3-fullscreen-mode) *(see 
[GLFW Wiki](https://glfw.org/docs/latest/window_guide.html#window_full_screen))*
4. [More Window Hints](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Advanced-GLFW#4-more-window-hints) *(see 
[GLFW Wiki](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Creating-a-Window#2-window-creation-hints))*
   - [Multisampling and limiting Framerate](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Advanced-GLFW#multisampling-and-limiting-framerate)
   - [Borderless Fullscreen Mode](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Advanced-GLFW#borderless-fullscreen-mode)
   - [Other Window Hints](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Advanced-GLFW#other-window-hints)
5. [VSync](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Advanced-GLFW#5-vsync) *(see 
[GLFW Wiki](https://glfw.org/docs/latest/window_guide.html#buffer_swap))*
6. [Window Attributes](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Advanced-GLFW#6-window-attributes) *(see 
[GLFW Wiki](https://glfw.org/docs/latest/window_guide.html#window_attribs))*
7. [Window Events](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Advanced-GLFW#7-window-events) *(see 
[GLFW Wiki](https://glfw.org/docs/latest/window_guide.html#window_properties))*
8. [Window Icons](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Advanced-GLFW#8-window-icons) *(see 
[GLFW Wiki](https://glfw.org/docs/latest/window_guide.html#window_icon))*

---

*Reading time: ~10 minutes*

There is no example class showcasing the functionalities described in this article, but there are some code examples at the end that might help you 
implementing them in your custom window class.


#### 1. Monitors
GLFW provides us with information about the connected monitors. We can use this information for example to determine the resolution and refresh rate 
of a monitor. Just like windows monitors are handled just by an id, the *monitor handle* and just like with windows this handle is of type `long`.<br>
We can easily retrieve the primary monitor by calling `glfwGetPrimaryMonitor`. To get a list of all connected monitors is a little bit more 
complicated in LWJGL because GLFW returns them as an LWJGL `PointerBuffer` which behaves a little bit like an `ArrayList`:
```java
PointerBuffer pMonitors = GLFW.glfwGetMonitors();
long glfwMonitor1 = pMonitors.get( 0 );
long glfwMonitor2 = pMonitors.get( 1 ); // if you have a second monitor!
```


#### 2. GLFWVidMode
The `GLFWVidMode` class provides us with information about a monitor's current video mode. A video mode object contains information about the width 
and height, the bit-depths of the red, green and blue channel, and the refresh rate of a monitor.<br>
Video modes are handled as objects by GLFW and we can use the method `glfwGetVideoMode( monitorHandle )` to retrieve a video mode object. Retrieving 
the video mode of the primary monitor would look like this:
```java
GLFWVidMode vidMod = GLFW.glfwGetVideoMode( GLFW.glfwGetPrimaryMonitor() );
```
You can get a list of video modes supported by a monitor using the method `glfwGetVideoModes( monitorHandle )` which returns a `GLFWVidMode.Buffer` 
that works the same as `PointerBuffer` used in [1. Monitors](#1-monitors).

#### 3. Fullscreen Mode
It is rather easy creating a window in fullscreen mode by calling `glfwCreateWindow( width,height,title,monitorHandle,share )` and instead of using 
`MemoryUtil.NULL` in place of `monitorHandle`, using the handle of the desired fullscreen monitor.<br>
Switching into fullscreen mode after window creation can be done using the method 
`glfwSetWindowMonitor( windowHandle,monitorHandle,xPos,yPos,width,height,refreshRate )`. Returning the window back into windowed mode can be done 
by using `MemoryUtil.NULL` in the place of `monitorHandle` and `0` in place of `refreshrate`; make sure that your position and size values are 
those from before maximizing the window.


#### 4. More Window Hints
There are several window hints I only hinted at last time (see what I did there?). Besides `GLFW_RESIZE` and `GLFW_VISIBLE`, there are a total of [39 
other window creation hints](https://www.glfw.org/docs/latest/window_guide.html#window_hints_values) that allow us to do great things like 
multisampling or making a windowed fullscreen window.

##### Multisampling and limiting Framerate
Two window hints, namely `GLFW_SAMPLES` and `GLFW_REFRESH_RATE` allow us to enable multisampling and control the maximum framerate. The latter one 
is easy to apply, just call `glfwWindowHint( GLFW_REFRESH_RATE,value )` with `value` being the desired amount of frames per second.<br>
Enabling multisampling on the window's framebuffers is a little more complicated as the `glfwWindowHint` call on its own isn't enough. You 
additionally also have to call `GL11.glEnable( GL13.GL_MULTISAMPLE )` after creating the OpenGL rendering capabilities.

##### Borderless Fullscreen Mode
Nowadays borderless fullscreen mode or windowed fullscreen mode has become the easy to use cure to get get rid of the mayhem traditional fullscreen 
windows sometimes cause when slipping in or out of focus.<br>
In GLFW we can create a borderless fullscreen window by apllying the following window creation hints:
```java
GLFWVidMode vidMode = GLFW.glfwGetVideoMode( monitorHandle ); // monitor handle of the monitor the window should be on
GLFW.glfwWindowHint( GLFW.GLFW_RED_BITS,vidMode.redBits() );
GLFW.glfwWindowHint( GLFW.GLFW_GREEN_BITS,vidMode.greenBits() );
GLFW.glfwWindowHint( GLFW.GLFW_BLUE_BITS,vidMode.blueBits() );
GLFW.glfwWindowHint( GLFW.GLFW_REFRESH_RATE,vidMode.refreshRate() );
windowHandle = GLFW.glfwCreateWindow( vidMode.width(),vidMode.height(),"Window Title",monitorHandle,MemoryUtil.NULL );
```
... or when switching to it from windowed mode after window creation:
```java
GLFWVidMode vidMode = GLFW.glfwGetVideoMode( monitorHandle ); // monitor handle of the monitor the window should be on
GLFW.glfwSetWindowMonitor( windowHandle,monitorHandle,xPos,yPos,vidMode.width(),vidMode.height(),vidMode.refreshRate() );
```

##### Other Window Hints
It also can be useful to know how to specify the version of OpenGL you want your window to use as GLFW also takes care of creating the OpenGL 
context used for rendering. By applying these window hints we make sure OpenGL 3.3 is used which is required for later tutorials:
```java
GLFW.glfwWindowHint( GLFW.GLFW_CONTEXT_VERSION_MAJOR,3 );
GLFW.glfwWindowHint( GLFW.GLFW_CONTEXT_VERSION_MINOR,3 );
```


#### 5. VSync
Vertical-Sync is a very useful tool to prevent tearing and hardware working harder than it needs to, thus using more energy, thus running hotter, 
thus being less efficient, thus needing more energy and finally shortening the lifecycle of your hardware - or something similar.<br>
Setting the level of vertical-sync in GLFW can be done with the method `glfwSwapInterval( level )` after `glfwMakeContextCurrent` has been called. 
These are the commonly used v-sync levels:
- `0` maxFPS = infinite
- `1` maxFPS = monitor refreshrate (commonly 60)
- `2` maxFPS = monitor refreshrate / 2 (commonly 30)


#### 6. Window Attributes
Window attributes, for the most part, are window creation hints that changed their name after window creation. They can be retrieved using 
`glfwGetWindowAttrib( attribute )` (see a full list of attributes [here](https://glfw.org/docs/latest/window_guide.html#window_attribs)). By calling 
`GLFW.getWindowAttrib( GLFW.GLFW_VISIBLE )` for instance, it is possible to check whether a window is visible or hidden (`GLFW_TRUE` when it's 
visible).<br>
While there are a total of 25 window attributes you can get the values of, only specific window attributes can be changed after window creation 
using `glfwSetWindowAttrib( windowHandle,attribute,value )`, namely `GLFW_DECORATED`, `GLFW_RESIZABLE`, `GLFW_FLOATING`, `GLFW_AUTO_ICONIFY` and 
`GLFW_FOCUS_ON_SHOW`.


#### 7. Window Events
GLFW has many events to listen to, as you might have noticed if you read through the 
[Mouse Input](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Mouse-Input) or 
[Keyboard Input](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Keyboard-Input) tutorials. In total GLFW provides 9 window related 
events you can listen to:
- `FramebufferSizeCallback` - called when the framebuffer is resized
- `MonitorCallback` - called when a monitor is connected to or disconnected
- `WindowCloseCallback` - called when the user attempts to close the window
- `WindowFocusCallback` - called when the window gains or loses input focus
- `WindowIconifyCallback` - called when the window is iconified or restored
- `WindowMaximizeCallback` - called when the window is maximized or restored
- `WindowPosCallback` - called when the window is moved
- `WindowRefreshCallback` - called when the client area of the window needs to be redrawn
- `WindowSizeCallback` - called when the window is resized

Registering a callback is the same as we did in the input tutorials:
```java
GLFW.glfwSet...Callback( windowHandle,( parameters ) -> {
    // my code
} );
```
... for example:
```java
GLFW.glfwSetWindowFocusCallback( windowHandle,( window,focused ) -> {
    if( focused ) System.out.println( "The window is in focus!" );
} );
```


#### 8. Window Icons
The icon or icons (if you use multiple - usually of different sizes) of a window can be set with `glfwSetWindowIcon( windowHandle,icon )` where 
`icon` needs to be of type `GLFWIcon`. Such an icon can be easily created using `new GLFWIcon( data )` where `data` is an LWJGL `ByteBuffer` 
containing the image data. We learned how to read an image file into a buffer in the 
[Texturing](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Texturing) tutorial.<br>
You can set multiple icons by packaging them inside a `GLFWImage.Buffer` like shown in 
[this](https://gamedev.stackexchange.com/questions/105555/setting-window-icon-using-glfw-lwjgl-3) example.

---

##### Maybe somewhat useful code:

Getting all connected monitors as an array:
```java
public long[] getMonitors() {
    PointerBuffer pMonitors = GLFW.glfwGetMonitors();
    long[] monitorHandles = new long[ pMonitors.sizeof() ];
    for( int i = 0;i < pMonitors.sizeof();i++ )
        monitorHandles[ i ] = pMonitors.get( i );
    return monitorHandles;
}
```
Getting a monitor's compatible video modes as an array:
```java
public GLFWVidMode[] getSupportedVidModes( long monitorHandle ) {
    GLFWVidMode.Buffer vidModesBuffer = GLFW.glfwGetVideoModes( monitorHandle );
    GLFWVidMode[] vidModes = new GLFWVidMode[ vidModesBuffer.sizeof() ];
    for( int i = 0;i < vidModesBuffer.sizeof();i++ )
        vidModes[ i ] = vidModesBuffer.get( i );
    return vidModes;
}
```
Getting all connected monitor's current video mode an an array:
```java
public GLFWVidMode[] getVidModes() {
    long[] monitorHandles = getMonitors();
    GLFWVidMode[] vidModes = new GLFWVidMode[ monitorHandles.length ];
    for( int i = 0;i < monitorHandles.length;i++ )
        vidModes[ i ] = GLFW.glfwGetVideoMode( monitorHandles[ i ] );
    return vidModes;
}
```
Centering a window using `GLFWVidMode`:
```java
public void center() {
	GLFWVidMode vidMode = GLFW.glfwGetVidMode( GLFW.glfwGetPrimaryMonitor() );
	int xPos = (vidMode.width-width) / 2; // with 'width' being the window's width
	int yPos = (vidMode.height-height) / 2; // with 'height' being the window's height
	glfwSetWindowPos( windowHandle,xPos,yPos );
}
```
