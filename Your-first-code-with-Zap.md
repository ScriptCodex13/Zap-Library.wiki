## Your first code with Zap

[This is also used in the Readme.]

**Let's start with a simple code:**

```c++

#include "Zap.h"

int main()
{
	zap::Init();

	zap::Window window(1290, 720, "Hello Window");

	zap::InitGlad();
        
        window.UpdateViewport(true);

	while (window.Open())
	{
	    window.ClearBackground(zap::BackgroundColors::ORANGE);

		if (window.GetInput(zap::Key::ESC, zap::State::EZ_PRESSED))
		{
			window.Close();
		}

		window.Update();
		window.Draw();

	}

	zap::Delete();
}


```

```c++
zap::Init();
zap::Delete();
```
You use these functions to manage the APIs OpenGL resources. Every call from EasyGL must be called between these two functions.

```c++
zap::Window window(1290, 720, "Hello Window");
```
We create a new Window class here. We specify the width and height and the Title of the window. If you also provide a GLFWmonitor the window starts in Fullscreen. 

You can also create a a GLFWwindow Instance manually and then give it to the Windowclass. (Managing it is then handled by the API) :

```c++

// OpenGL includes here...
#include "Zap.h"

int main()
{
        zap::Init();
        
        GLFWwindow* native_window = glfwCreateWindow(600, 600, "Native Window", NULL, NULL);

        glfwMakeContextCurrent(native_window); // You need to call that yourself !

        zap::InitGlad();

        zap::Window window(native_window);

        //Loop...
}

```

**Multiple windows:**

In OpenGL Only one window can exist per thread, so if you want to create more than one, you have to create and handle them in different threads. But it's important to also call the other functions in the same thread as their window. 

```c++
zap::InitGlad();
```
Glad is a library that handles the OpenGL function locations. All you need to know is that this function must be called AFTER you create a window class instance.

```c++
while (window.Open())
	{
		window.ClearBackground(zap::BackgroundColors::ORANGE);

		if (window.GetInput(zap::Key::ESC, zap::State::EZ_PRESSED))
		{
			window.Close();
		}

		window.UpdateViewport();
		window.Update();
		window.Draw();

	}
```
Now a while loop is created which checks if the window is open. In this loop the window is painted orange with the ClearBackground function. 

```c++
window.UpdateViewport();
```
In quite a few cases your window gets resized. So we call UpdateViewport to match the new window size. 

```c++
window.Update();
window.Draw();
```

These functions are one of the most important. Update() manages all the window events like Key Inputs. window.Draw() draws everything on the window. So every write operation from meshes etc. need to be called before. Otherwise these wont work.
***
