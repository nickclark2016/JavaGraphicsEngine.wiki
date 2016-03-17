In Luminos, the three major input listeners are initialized in the GLFWwindow class, so using them has been streamlined.
### The Keyboard
There are three listeners for the keyboard.  The first checks to see if a key is down:

    Keyboard.isDown(Keycode);

The second method checks if the key is pressed:

    Keyboard.isPressed(Keycode);

The final method checks to see if the key is released:

    Keyboard.isReleased(Keycode)

Each of the key codes can be found by calling `Keyboard.KEY_"id"`.

### The Mouse
Just like the keyboard, there are three listeners.  The firist checks to see if the mouse button is down:

    Mouse.isDown(Buttoncode)

The second method checks if the button is pressed:

    Mouse.isPressed(Buttoncode)

The finial method checks to see if the key is released:

    Mouse.isReleased(Buttoncode)

Each of the button codes can be found by calling `Mouse.KEY_"id"`.

### The Mouse Position

The mouse position listener is slightly more complex, as it is split into two locations.  In order to get the mouse's position alone, the functions are:

    MousePosition.getX(); //Returns a double of the X coordinate
    MousePosition.getY(); //Returns a double of the Y coordinate

While the mouse position alone can be effective, knowing the change in the mouse coordinates is also useful.  With the removal of these features from LWJGL3, Luminos created methods in the GLFWwindow class to imitate the functionality.  In order to access these, the GLFWwindow must be created.

    display.getDX(); //Returns a float of the change in the X coordinate
    display.getDY(); //Returns a float of the change in the Y coordinate