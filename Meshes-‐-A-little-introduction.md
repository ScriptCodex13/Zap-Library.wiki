# Meshes - A little introduction

So we got a window now but how do we draw something ? Like a triangle ! 

## Let's create a simple triangle 

So i will give you the whole code for a triangle and then explain step by step how it works. This way you have a example and get the Ah-moments while reading.

```c++
#include <Zap.h>
#include <Graphics.h>

std::vector<float> vertices =
{
	-0.4f, -0.5f, 0.0f,
	0.0f, 0.5f, 0.0f,
	0.4f, -0.5f, 0.0f
};

std::vector<unsigned int> indices =
{

};

int main()
{
	zap::Init();

	zap::Window window(1920, 1080, "Hello triangle");

	zap::InitGlad();

    //Mesh setup
	zap::Mesh mesh(vertices, indices);

	mesh.SetAttribPointer(0, 3, 3, 0);

	mesh.Finish();
    //

	window.UpdateViewport(true);

	while (window.Open())
	{
        glClear(GL_COLOR_BUFFER_BIT);

		mesh.UseProgram(); // Important for using multiple meshes
		mesh.Bind();
		mesh.Draw(3); // Set the number of strides we want to draw because we don't use indices

		window.Update();
		window.Draw();
	}


	zap::Delete();
}
```

So If you are looking carefully and read the README.md you will spot something wierd: The mesh didn't need any shader source ? But You were told you have to write the shaders yourself ? It's simple: If you don't provide a shader source of a specific type the mesh uses it's default vertex shader and/or fragment shader source. For more understanding here are the default shader sources from the API:

```c++
inline const char* defaultVertexShaderSource = R"glsl(
										#version 330 core
										layout (location = 0) in vec3 aPos;

										void main()
										{
											gl_Position = vec4(aPos.x, aPos.y, aPos.z, 1.0);
										}
								)glsl";
```

```c++
inline const char* defaultFragmentShaderSource = R"glsl(
										#version 330 core
										out vec4 FragColor;

										void main()
										{
											FragColor = vec4(1.0f, 0.5f, 0.2f, 1.0f);
										}
								)glsl";
```

But I would say we use our own shaders so we can control them later on.

```c++
#include <Zap.h>
#include <Graphics.h>

const char* VertexShaderSource = R"glsl(
										#version 330 core
										layout (location = 0) in vec3 aPos;

										void main()
										{
											gl_Position = vec4(aPos.x, aPos.y, aPos.z, 1.0);
										}
								)glsl";

const char* FragmentShaderSource = R"glsl(
										#version 330 core
										out vec4 FragColor;

										void main()
										{
											FragColor = vec4(1.0f, 0.5f, 0.2f, 1.0f);
										}
								)glsl";

std::vector<float> vertices =
{
	-0.4f, -0.5f, 0.0f,
	0.0f, 0.5f, 0.0f,
	0.4f, -0.5f, 0.0f
};

std::vector<unsigned int> indices =
{

};

int main()
{
	zap::Init();

	zap::Window window(1920, 1080, "Hello triangle");

	zap::InitGlad();


	//Mesh

	zap::Mesh mesh(vertices, indices);

	mesh.SetAttribPointer(0, 3, 3, 0);

	mesh.SetVertexShaderSource(VertexShaderSource);
	mesh.SetFragmentShaderSource(FragmentShaderSource);

	mesh.Finish();

	//


	window.UpdateViewport(true);

	while (window.Open())
	{
        glClear(GL_COLOR_BUFFER_BIT);

		mesh.UseProgram(); // Important for multiple meshes
		mesh.Bind();
		mesh.Draw(3);

		window.Update();
		window.Draw();
	}


	zap::Delete();
}
```

## Let's take a look at the code

### Creating a mesh

```c++
zap::Mesh mesh(...);

// Init here

mesh.Finish();
```

As you can see we crate a instance of the mesh class which takes vertices and indices as parameters. Every function that changes the creation process of the mesh must be called before the .Finish() function. Finish function creates the mesh and can't be changed later on, only modified.

**So what does .Finish() ?**

In OpenGL terms it creates all shaders, compiles them into a shader program, sets the vertex attribute(s) and creates the Buffer Objects. 
  
**vertices/indices in Zap**

The coordinates of each axis in the model matrix reaches from -1 to 1 the point 0,0 is in the middle of the screen. Don't worry about the z axis for now it will be used for the depth of a mesh.

So why does mesh.Draw(3) need a parameter? I will explain. We provided some indices there and they are used to use a point for multiple triangles, in for example, a rectangle. Because these points are overlapping, you don't need every single one. That means can save performance. 
Draw uses the size of the indices vector to know how much points it has to draw, but if the indices are empty it requires the amount of vertices that should be drawn.

**Reading the vertices and indices with shaders**

The vertex attribute pointer behaves the same as in OpenGL: You set a layout, then read the vertex data in the shader. We abstracted the process of creating one a little bit.

```c++
mesh.SetAttribPointer(0, 3, 3, 0);

//Call .Finish() afterwards !
```

The parameters work as following 
1. specify the location you are reading in the shader for example: layout(location = 0) vec3 aPos from your shader -> the location you need to specify is 0
2. specify how many indexes you jump until the next point of three (or more/less) coordinates.
3. specify how many indexes belong to your point
4. specify your start index for reading

## Now what's in the Update loop ?

You can see three mesh calls in the loop:

```c++
mesh.UseProgram();
mesh.Bind();
mesh.Draw(3);
```

The .Bind() call will tell OpenGL to use the in .Finish() compiled shader program and bind the VAO (vertex array object). Mesh .Draw(...) writes the pixels to the framebuffer (draws the mesh on the window). And what's the purpose of .UseProgram() ? It is already called in .Bind(). But if you are handling multiple meshes you need to call uniform changes or loop calls from the mesh or OpenGL between .UseProgram() and .Bind().

## Indices

You know now how to create a simple triangle with Zap. Let's make two of them!

Just replace your vertices vector with 

```c++
std::vector<float> vertices =
{
	-0.4f, -0.5f, 0.0f,
	-0.4f, 0.5f, 0.0f,
	 0.4f, -0.5f, 0.0f,
    -0.4f, 0.5f, 0.0f,
     0.4f, 0.5f, 0.0f,
     0.4f, -0.5f, 0.0f,
};
```

and put a 6 as a parameter in mesh.Draw

```c++
mesh.Draw(6);
```

If you look at your vertices you can see that two points are identical. That means that we're sending the same data to our GPU which in this case doesn't look like a big of a problem, but just imagine you've got millions of triangles in your scene. We could save a lot of performance if we just use the data again instead of sending more. Luckily we can do exactly that! 

In OpenGL you have to create a EBO. Zap automatically creates a buffer in a zap::Mesh instance. The indices will be used if the indices array is not empty.

So let us replace the vertices again:

```c++
std::vector<float> vertices =
{
	-0.4f, -0.5f, 0.0f,
	-0.4f, 0.5f, 0.0f,
	 0.4f, -0.5f, 0.0f,
     0.4f, 0.5f, 0.0f,
};
```
And here are the indices: 

```c++
std::vector<unsigned int> indices =
{
    0, 1, 2,
    1, 3, 2
};
```

Lastly we delete the parameter in mesh.Draw()

```c++
mesh.Draw();
```

The result should be the same. But you've improved the rendering !

### How do the indices work ?

You specify all points of your shape in the vertices. But how do you make triangles out of it ? Because there aren't six points anymore you specify which points your triangle uses from the vertices with indices. So for example in our first triangle we use the points 0, 1 and 2. In the second we need 1, 3 and 2. A point consists of three numbers, the x, y, z coords. You can imagine the vertices as an array now which stores three points in index. We then say which of these indexes we need to create a triangle. 

### Some exercises to practice and learn:

1. Try to draw two triangles one is blue and one red. You can use the same mesh class instance for both or just use two seperate instances of zap::Mesh.
2. Try to draw a rectangle with two triangles again. You can play around with the vertices and indices.