## Welcome to the Java-GLEngine wiki!

This library intents to be an easy to use library for OpenGL 3.0 and higher, with functions and objects for Java. Actually it only supports LWJGL as backend, but this library is prepared to be used with other backends libraries. Java-GLEngine provides with a little Math library, Buffer utilities, Camera, Collada scene & model loader (under construction), and more.

### First steps with the library
To create a window, you only need to create the `Window` instance and you are done:
```java
public class Demo extends Game {

    private EspacioEuclideo() {
        super(new LWJGLWindow(), new LWJGLAudio()); //Or Another implementation, Audio is optional
        window.setResizable(false);
        window.setVisible(false);
        window.setContextProfileAndVersion(Window.OpenGLContextVersion.GL_33);
        width = 1280;
        height = 720;
        title = "GL Demo";
    }

    @Override
    public void init() {
         //Initialization code goes here
    }

    @Override
    public void render() {
        //Rendering code goes here
    }

    @Override
    public void closing() {
        //Called when the game is closing, but window nor gl context are closed
    }
}
```

For rendering a plane, you can use the classes `org.melchor629.engine.gl.BufferObject` and `org.melchor629.engine.gl.VertexArrayObject` for creating needed VBO and VAO. You need also a `org.melchor629.engine.gl.ShaderProgram` (Shader) for you game to work. With this, you can now render a plane. Some examples can be found on [Tests folder](https://github.com/melchor629/Java-GLEngine/tree/master/src/main/demo/)