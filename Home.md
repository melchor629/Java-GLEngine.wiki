## Welcome to the Java-GLEngine wiki!
***

This library intents to be an easy to use library for OpenGL 3.0 and higher, with functions and objects for Java. Actually it only supports LWJGL as backend, but this library is prepared to be used with other backends libraries. Java-GLEngine provides with a little Math library, Buffer utilities, Camera, Collada scene & model loader (under construction), and more.

### First steps with the library
To create a window, you only need to create the `Window` instance and you are done:
```java

public static void main(String... args) {
    Window window = Game.window = new LWJGLWindow(); //Or other implementation
    window.setResizable(false);
    window.setContextProfileAndVersion(Window.OpenGLContextVersion.GL32);
    GLContext gl = Game.gl = window.createWindow(1280, 720, "Creating a window");
    window.setVsync(true); //For LWJGL implementation, vsync should be called after creating the window
    Game.erasableList = new ArrayList<>(); //All objects that have to be deleted at the end, will be stored here

    while(!window.windowShouldClose) {
        gl.clear(Renderer.COLOR_CLEAR_BIT);
        gl.clearColor(.1f, .1f, .1f, 1);

        gl._game_loop_sync(0); //This method needs a rewrite, but it has to be there
    }

    Game.erasableList.forEach(Erasable::delete); //Deletes all objects that have to be deleted
    window.destroyWindow(); //Destroying the window, will also destroy the context
}
```

For rendering a plane, you can use the classes `org.melchor629.engine.gl.types.BufferObject` and `org.melchor629.engine.gl.types.VAO` for creating needed VBO and VAO. You need also a `org.melchor629.engine.gl.types.ShaderProgram` (Shader) for you game to work. With this, you can now render a plane. Some examples can be found on [Tests folder](https://github.com/melchor629/Java-GLEngine/tree/master/src/test/)