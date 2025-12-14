# Shaders

## So how do OpenGL shaders work ? 

This is an introduction to shaders in OpenGL which Zap uses. If you have experience writing shaders in GLSL you can skip this chapter. 

Zap uses OpenGL shaders to draw something on the screen. OpenGL shaders are written in GLSL a programming language similar to C. I will first explain what a shader is doing and then explain some basic concepts of GLSL. 

With Zap we are communicating with the graphics card or device of your computer (via OpenGL). It is specialzed on rendering and calculating pixels on the screen. The way how it's built allows developers to make much more complex graphics applications because it offers more rendering power. Your normal C++ code you write is called and executed from you CPU of your computer, which is fast in calculating but is bad calculating everything at once unlike your graphics card.

Graphics cards calculate the pixel values on your screen. The way we draw things such as objects is by using triangles. But converting a list of coordinates in some raster image takes multipe steps. These steps have got their own programs called shaders. With these shaders you can modify the final result on your screen. I wont go over them in detail but if you are interested, take a look at this [link](https://learnopengl.com/Getting-started/Hello-Triangle) to LearnOpenGL.com. 

We are only looking at two shaders for now: The vertex shader and the fragment shader. With the vertex shader you decide how the coordinates(vertices) you provide should be interpreted it is often used to apply transformations to your shape. The fragment shader tells your device how to color the pixels which your shape should have.

## Ok - let's start

Vertex and fragment shaders are similar in their structure. Here is a minimal vertex shader and its fragment shader.

Vertex shader:

```
#version 330 core

layout(location = 0) in vec3 Pos;

void main()
{
    gl_Position = vec4(Pos, 1.0);
}

```



Fragment shader

```
#version 330 core 

out vec4 color;

void main()
{
    color = vec4(1.0, 0.0, 0.0, 1.0);
}

```


What we can see are two sections. The first one is before void main. and in void main. So a shader is executed multiple times. Your 


 

