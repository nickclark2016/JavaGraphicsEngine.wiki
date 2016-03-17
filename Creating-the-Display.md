Luminos uses the GLFW display default to LWJGL.  In order to initialize the window, call:

    GLFWwindow display = new GLFWwindow("Luminos", 1080, 768, false, true, false, true, true);

The first parameter sets the title of the GLFWwindow.  The next two are the width and the height respectfully.  The first of the Booleans determines whether of not to be in full screen mode.  The second Boolean sets the usage of Vertical Sync (see 1).  The third Boolean determines whether the GLFWwindow is allowed to resize.  The fourth Boolean determines if the mouse is visible.  The final Boolean determines if the GLFWwindow is visible.

When in the main update loop of your program, the GLFWwindow needs to be refreshed at the end of every render cycle.  This is done by calling:

    while(true) {
        //some rendering calls here
        display.update()
    }

This switches the framebuffers and shows the new image.

Finally, the display needs to be cleaned up on shutdown.  This is done by calling:

    display.dispose()

1. Read about VSync here <http://gaming.stackexchange.com/questions/198184/what-is-v-sync-and-when-should-i-enable-it>