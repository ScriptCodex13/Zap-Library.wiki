# A few more functions

Here is a list of functions the window class provides to play around with. 

## Apearance

The default window Icon looks boring and unprofessional, so let's change that.

```c++
window.SetIcon(/*Path to your Icon here*/);
```
If you want your title changed later on, you can use the SetTitle function:

```c++
window.SetTitle("New Title");
```

You can also maximize and minimize the window:

```c++
window.Maximize();
window.Minimize();
```

For setting it to fullscreen you type

```c++
window.SetFullscreen(true); // true = enable, false = disable
```
If you want to provide a custom GLFWmonitor you can specify it in the second parameter.

## Window size and position

To set the window size you can call

```c++
window.SetSize(600, 600);
```

You can also change its position on the screen:

```c++
window.SetPosition(200, 200); // In pixels
```

## Mouse functions

```c++
window.HideCursor(true) // Hide or unhide the cursor in the window
```

```c++
window.SetCursorinCameraMode
```
