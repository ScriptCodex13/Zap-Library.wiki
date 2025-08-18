We saw in the previous chapter that the window class provides a lot of functions to manage the window. Next we will talk about some more.

## Managing and controlling the framerate

### The FPS

In the first example we set up an init and an update part of our application. Next we will talk about the window update. Everything inside the window is drawn by the Draw() function. But it only draws when a specific amount of frametime is passed. You can limit the updates with the SetFPSLimit function:

```c++
window.SetFPSLimit(60); //sets the max FPS to 60
```

If you want to get the current FPS you can call the GetFPS() function. This returns a float of the current FPS.

```c++
float FPS = window.GetFPS();
```

**At all Developers**

The update loop runs much faster than the given framerate. Only the draw calls of the window are limited. So if you want to do FPS limiting alone please make shure to not limit the framerate with the API if you use the Draw function.

### Delta

Lets say we have limited our FPS to 60. And now our triangle moves with x += 0.1 every frame. But what if we set our FPS to 120 ? It runs twice as fast. But Developers found a way around that by using delta. In most cases it is just the frametime in seconds. It is then multiplied by the velocity (and a base speed) of in this example, your moving triangle. Zap does provide a function to get it. The function returns a float.

```c++
float delta = window.GetDelta();
```