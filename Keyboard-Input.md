In this article, we'll go through the steps needed to get keyboard input from a GLFW window. You can find GLFW's documentation about keyboard input 
[here](https://glfw.org/docs/latest/input_guide.html#input_keyboard).


1. [Key Input](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Keyboard-Input#1-key-input) *(see 
GLFW Wiki [here](https://glfw.org/docs/latest/input_guide.html#input_key) and [here](https://glfw.org/docs/latest/input_guide.html#input_key_name))*
2. [Text Input](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Keyboard-Input#2-text-input) *(see 
[GLFW Wiki](https://glfw.org/docs/latest/input_guide.html#input_char))*

---

*Reading time: ~5 minutes*

I will create a class `Keyboard` in the `glfw` package which you can use as a reference for your own implementation of keyboard input. You can find 
this class [here](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/blob/master/src/glfw/Keyboard.java).<br>
I also advise you to read the [Mouse Input](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Mouse-Input) tutorial if you haven't as the 
basics of registering GLFW callbacks are explained in there and my `Keyboard` class follows the same basic structure.


#### 1. Key Input
Registering a callback that gets called every time a key is pressed and then making this data accessible to the user is easy and follows the same 
steps as we used to get 
[Button Input in the Mouse Input tutorial](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/wiki/Mouse-Input#1-button.input).<br>
We want to have a `boolean` array that holds information about the state of all buttons - `true` for pressed and `false` for released. This array 
can be of the size `GLFW.GLFW_KEY_LAST-32` as the first key code in GLFW is `32`; offsetting our array like this allows us to have an array 32 
booleans shorter. In the callback and when requesting if a key has been pressed this offset has to be added to set/get the right key state (see the 
example code at the bottom).<br>
As with mouse buttons, constants for keyboard keys are available in the `GLFW` class. Here's a schematic of the default mapping:

*coming soon!*

You can get the scancode of a key by using `glfwGetKeyScancode( key )` for example to save this value in your control scheme settings. Furthermore, 
you can get the platform specific name of a key as `String` using `glfwGetKeyName( key )`.


#### 2. Text Input
If you plan on implementing a graphical user interface that allows the user to input text, for example in a chat, you cannot rely on a regular key 
event. GLFW provides us with a `GLFWCharCallback` that gets invoked when a key gets pressed allowing us to identify this key by its exact scancode, 
meaning we don't miss modifiers like `SHIFT+A` which would give us `A` instead of `a` with a regular key callback.<br>
I like to keep all text the user has input in a `String`, only resetting it when its value has been retrieved:
```java
public String getTextInput() {
    String s = textInput;
    textInput = "";
    return s;
}
```
Before that of course the codepoint needs to be converted to a readable letter and added to `textInput`:
```java
GLFW.glfwSetCharCallback( windowHandle,( window,codepoint ) -> {
    textInput += Character.toChars( codepoint );
} );
```

---

This is a shortened version of how [my class](https://github.com/DesertCookie/OpenGL-LWJGL-Tutorial/blob/master/src/glfw/Keyboard.java) looks now:

```java
private boolean[] keyStates;
private String textInput;
```
```java
public Keyboard( long windowHandle ) {
    keyStates = new boolean[ GLFW.GLFW_KEY_LAST - 32 ];
    textInput = "";
    
    GLFW.glfwSetKeyCallback( windowHandle,( window,key,scancode,action,mods ) -> {
        keyStates[ key - 32 ] = action != GLFW.GLFW_RELEASE
    } );
    GLFW.glfwSetCharCallback( windowHandle,( window,codepoint ) -> {
        textInput += Character.toChars( codepoint );
    } );
}
```
```java
public boolean isKeyPressed( int key ) {
    return keyStates[ key ];
}
public String getTextInput() {
    String s = textInput;
    textInput = "";
    return s;
}
```
