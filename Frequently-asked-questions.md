### What is the Open Toolkit exactly?

The Open Toolkit is a C# library that:
1. allows .Net programs to access OpenGL, OpenAL and OpenCL
2. abstracts away the platform-specific code for window creation, input devices, and
3. provides helper functions (math, fonts, etc)

In the C++ world, it would be a combination of SDL/GLFW + GLEW.

### Is OpenTK limited to games?

No! OpenTK is frequently used for scientific visualizations, VR, modeling/CAD software and other non-game projects.

### Is OpenTK safe to use? How mature is it?

OpenTK is a mature project that is safe for general use. It is being used successfully by both free and commercial projects and the library is under active development, with regular bugfix and feature releases.

### I care about speed. Is OpenTK fast?

Yes. OpenTK uses hand-optimized IL assembly to minimize overhead when calling OpenGL functions. However, keep in mind that the underlying runtimes (.Net/Mono) use garbage collection which introduces some unique performance considerations - refer to our documentation for more information. Performance is always a concern, so please report an issue if you believe something could run faster.

### Which platforms does OpenTK run on?

OpenTK works on Windows, Linux (incl. Steam OS), Mac OS X, Android and iOS. It has also been ported to Solaris, *BSD, Raspberry PI and NaCL.

### What is the difference between OpenTK and OpenGL.NET?

[OpenGL.net](https://github.com/luca-piccioni/OpenGL.Net) is a "raw" binding for OpenGL. The biggest differences are that (a) OpenGL.net is not memory-safe, instead it relies on correct use of unsafe OpenGL apis and arguments; and (b) OpenGL only wraps OpenGL itself, while OpenTK abstracts native mouse/keyboard and a simplified GameWindow.

### What is the difference between OpenTK and the Tao framework?

As of 2015, the Tao framework seems to be no longer maintained. The Tao framework is a low-level collection of bindings to various C libraries. OpenTK is a low-level OpenGL, OpenAL and OpenCL binding. While they both perform similar functions, OpenTK supports newer OpenGL versions and is more comfortable to use due to function overloading, strong-typing and generics. Consider the following code snippet:

```C#
// OpenTK.Graphics code:
GL.Begin(PrimitiveType.Points);
GL.Color3(Color.Yellow);
GL.Vertex3(Vector3.Up);
GL.End();
// Tao.OpenGl code:
Gl.glBegin(Gl.GL_POINTS);
Gl.glColor3ub(255, 255, 0);
Gl.glVertex3f(0, 1, 0);
Gl.glEnd();
```

The code is trivial, but it illustrates the difference nicely: OpenTK removes unnecessary cruft ('gl', 'ub', 'f'), uses strongly-typed enums ('BeginMode') and integrates better with .Net ('Color').

There are other differences not so readily apparent: OpenTK will not allow you to pass invalid data to OpenGL (wrong tokens or non-valuetype data); it plays better with intellisense (inline documentation, overloads, strong-types); it checks for OpenGL errors automatically in debug builds.

All these become more important as a project grows in size.

### Will my Tao project run on OpenTK?

Starting with version 0.9.9-2, OpenTK is compatible with Tao.OpenGl, Tao.OpenAl and Tao.Platform.Windows.SimpleOpenGlControl. Simply replace your Tao.OpenGl, Tao.OpenAl and Tao.Platform.Windows references with OpenTK and OpenTK.Compatibility and your project will function as before, while gaining access to all OpenTK features.

### OpenGL is not object-oriented. Does OpenTK change that?

No, the Open Toolkit mirrors the raw OpenGL API. This was a conscious design decision, to avoid introducing artificial limitations. However, users have contributed object-oriented libraries built on top of OpenTK - check out the project database.


## Windows.Forms & GLControl Questions

### How can I make my Form fullscreen?
Use the following code snippet:
```C#
myForm.TopMost = true;
myForm.FormBorderStyle = FormBorderStyle.None;
myForm.WindowState = FormWindowState.Maximized;
```
### My GLControl.Load event isn't fired.
Please upgrade to OpenTK 0.9.9-4 or newer.

### How do I use stencil, antialiasing or OpenGL 3.x with GLControl?

Create a custom control that inherits from GLControl:

```C#
class CustomGLControl : GLControl {

    // 32bpp color, 24bpp z-depth, 8bpp stencil and 4x antialiasing
    // OpenGL version is major=3, minor=0
    public CustomGLControl()
        : base(new GraphicsMode(32), 24, 8, 4, 3, 0, GraphicsContextFlags.ForwardCompatible) {
    }
}
```
     
## Graphics questions

### How do I save a screenshot?
See [[How to save an OpenGL rendering to disk]]

### Why is my CPU usage pegged at 100%?
Because you are not releasing any CPU time back to the OS. See [[Avoid 100% CPU usage]]