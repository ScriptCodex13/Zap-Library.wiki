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
window.Maxemize();
window.Minimize();
```

## Window size and position

To set the window size you can call

```c++
window.SetSize(600, 600);
```

You can also change its position on the screen:

```c++
window.SetPosition(200, 200);
```