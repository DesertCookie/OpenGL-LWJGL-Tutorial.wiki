In this article, we'll get into retrieving user input, specifically from the mouse using GLFW. You can find GLFW's documentation about mouse input 
[here](https://glfw.org/docs/latest/input_guide.html#input_mouse).


1. [Button Input](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Mouse-Input#1-button-input) (see 
[GLFW Wiki](https://www.glfw.org/docs/latest/input_guide.html#input_mouse_button))
2. [Cursor Position](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Mouse-Input#2-cursor-position) (see 
[GLFW Wiki](https://www.glfw.org/docs/latest/input_guide.html#cursor_pos))
3. [Scroll Wheel Input](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Mouse-Input#3-scroll-wheel-input) (see 
[GLFW Wiki](https://www.glfw.org/docs/latest/input_guide.html#scrolling))
4. [Is the Cursor in the Window?](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Mouse-Input#4-is-the-cursor-in-the-window) (see 
[GLFW Wiki](https://www.glfw.org/docs/latest/input_guide.html#cursor_enter))

---

*Reading time: ~10 minutes*

I will create a class `Mouse` in the `glfw` package which you can use as a reference for your own implementation of getting mouse input. You can find 
this class [here](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/blob/master/src/glfw/Mouse.java).


#### 1. Button Input
Input is handled via callbacks in GLFW that get called every time window events are polled using `glfwPollEvents`. To get notified when a mouse 
button gets pressed or released we have to set the `GLFWMouseButtonCallback` of our window. To get access to our window we need its handle which is 
why I added it as a parameter to the constructor. It is also in the constructor where I will set the callback.

There is a specific setter for every callback available in GLFW. In our case that's 
`GLFW.glfwSetMouseButtonCallback( long,GLFWMouseButtonCallbackI )` (note, there's also a method that does require a `GLFWMouseButtonCallback` as 
second parameter but we will use the one requiring the interface). Registering our callback looks like this:
```java
GLFW.glfwSetMouseButtonCallback( windowHandle,new GLFWMouseButtonCallbackI() {
    @Override
    public void invoke( long window,int button,int action,int mods ) {
        // ...
    }
} );
```
With Java 8 Lambdas were introduces that help us shorten this (your IDE most like has a shortcut to do this):
```java
GLFW.glfwSetMouseButtonCallback( windowHandle,( window,button,action,mods ) -> {
    // ...
} );
```
As you can see, this specific callback has four arguments of which we only need two now: `button` the id of the button that caused the event and 
`action` that tells us what happened to the button. We will use this syntax to test if a button is pressed: `action != GLFW_RELEASED`.<br>
We can save this information - `true` if the button is pressed and `false` if it's currently released - in a `boolean` array in our class. This 
array needs to be of the size `GLFW_MOUSE_BUTTON_LAST` (GLFW only supports eight buttons, three of them being left, middle, right). *See the bottom 
of this article for an example of this.*

Since the argument `button` tells us the id of the pressed button which is one of `GLFW_BUTTON_0`, `GLFW_BUTTON_2`, ..., `GLFW_BUTTON_8` we can use 
it to know where in our array of button states we have to put the information about the button state.<br>
The completed callback could look like this:
```java
GLFW.glfwSetMouseButtonCallback( windowHandle,( window,button,action,mods ) -> {
    buttonStates[ button ] = action != GLFW.GLFW_RELEASE;
} );
```

To now retrieve the state of a button you simply have to create a method that takes a button id as parameter and returns the corresponding boolean 
value of our array like this:
```java
public boolean isButtonPressed( int button ) {
    return buttonStates[ button ];
}
```
Constants for all mouse buttons are available in the `GLFW` class. There are extra constants for the three most commonly used buttons 
`GLFW_MOUSE_BUTTON_LEFT`, `GLFW_MOUSE_BUTTON_RIGHT` and `GLFW_MOUSE_BUTTON_MIDDLE`.


#### 2. Cursor Position
The callback function for a cursor position callback is `glfwSetCursorPosCallback`. Registering it would look like this:
```java
GLFW.glfwSetCursorPosCallback( windowHandle,( window,xpos,ypos ) -> {
    // ...
} );
```
We are only interested in its last two arguments `xpos` and `ypos` which are the horizontal and vertical position of the cursor in pixels (origin in 
the top left).<br>
For this information we again create some fields in our mouse class, store the two values from the event in it like this:
```java
GLFW.glfwSetCursorPosCallback( windowHandle,( window,xpos,ypos ) -> {
    cursorX = (int) xpos;
    cursorY = (int) ypos;
} );
```
...and finally create two simple getters to retrieve the information from our `Mouse` class.


#### 3. Scroll Wheel Input
The third important input component of a mouse is its scroll wheel. To keep it simple, registering a callback for it looks like this:
```java
GLFW.glfwSetScrollCallback( windowHandle,( window,xoffset,yoffset ) -> {
    // ...
} );
```
Its two arguments `xoffset` and `yoffset` store the number of clicks the mouse wheel has been moved horizontally and vertically, since the last time 
the wheel has been scrolled. This means that instead of simply saving these values in fields in our class, we want to add them to the existing value 
stored in these fields:
```
GLFW.glfwSetScrollCallback( windowHandle,( window,xoffset,yoffset ) -> {
    scrollDX += xoffset; // '+=' instead of '=' !
    scrollDY += yoffset;
} );
```
Not doing this would result in inaccurate results because we always only would be able to retrieve the number of clicks the wheel has been moved 
during this update cycle. Imagine a fast game loop that runs 200 times a second. You'd have to scroll very very fast to ever get a value of higher 
than one click!

Having this special behaviour also requires the getters to be a little bit different. Every time the user retrieves the scroll delta the retrieved 
field should be reset to `0`. Otherwise, the value would be able to reach incredible values if the user kept scrolling up or down for a long while.
<br>
Here's my getter for the vertical scroll delta:
```java
public int getScrollDY() {
    int dy = scrollDY;
    scrollDY = 0;
    return dy;
}
```

*If you are unfamiliar with mice that allow horizontal scrolling and don't need it for your engine you also only can save the number of clicks 
scrolled vertically.*


#### 4. Is the Cursor in the Window?
One last useful callback to have in place is the `GLFWCursorEnterCallback`. It notifies us when the cursor leaves or enters the window area. This 
knowledge is useful to stop checking whether the cursor is above a UI element for example when the cursor is outside of the window, for example.<br>
I also like to return a cursor position of `-1` while the cursor is outside of the window area. This prevents problems when the user moves the mouse 
very quickly and in one instance of polling events the cursor is inside the window, for example at `x=53`, but the next time events get polled it is 
outside of the window and its position doesn't get updated. For all the program knows the cursor position still is `x=53`.

The user could prevent the program malfunctioning by manually checking whether the cursor is inside of the window, but we could also do that in our 
`Mouse` class by returning `-1`, making it easier for everyone. The syntax for this is easy:
```
if( !cursorInsideWindow ) return -1;
else return cursorX;
```
*The example code below has the full source code of setting the callback, handling its information and the changed cursor position getters.*

---

This is a shortened version of how [my class](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/blob/master/src/glfw/Mouse.java) looks now:

```java
private boolean[] buttonStates;
private int cursorX, cursorY;
private int scrollDX, scrollDY;
```
```java
public Mouse( long windowHandle ) {
    buttonStates = new boolean[ GLFW.GLFW_MOUSE_BUTTON_LAST ];
    scrollDX = 0;
    scrollDY = 0;
    
    GLFW.glfwSetMouseButtonCallback( windowHandle,( window,button,action,mods ) -> {
        buttonStates[ button ] = action != GLFW.GLFW_RELEASE;
    } );
    GLFW.glfwSetCursorPosCallback( windowHandle,( window,xpos,ypos ) -> {
        cursorX = (int) xpos;
        cursorY = (int) ypos;
    } );
    GLFW.glfwSetScrollCallback( windowHandle,( window,xoffset,yoffset ) -> {
        scrollDX += xoffset;
        scrollDY += yoffset;
    } );
}
GLFW.glfwSetCursorEnterCallback( windowHandle,( window,entered ) -> {
            cursorInsideWindow = entered;
        } );
```
```java
public boolean isButtonPressed( int button ) {
    return buttonStates[ button ];
}
public int getCursorX() {
    if(!cursorInsideWindow)
        return -1;
    return cursorX;
}
public int getCursorY() {
    if(!cursorInsideWindow)
        return -1;
    return cursorY;
}
public int getScrollDX() {
    int dx = scrollDX;
    scrollDX = 0;
    return dx;
}
public int getScrollDY() {
    int dy = scrollDY;
    scrollDY = 0;
    return dy;
}
public boolean isCursorInsideWindow() {
    return cursorInsideWindow;
}
```
