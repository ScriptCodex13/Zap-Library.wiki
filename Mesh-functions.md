# Mesh functions

Here's a list of all the functions from the zap::Mesh class avaiable for the user.

---------------------------------------
```c++
void SetVertexShaderSource   (const std::string& source)
```
Provides the vertex shader source for the mesh. (only usable before .Finish())

---------------------------------------
```c++
void SetFragmentShaderSource   (const std::string& source)
```
Provides the fragment shader source for the mesh. (only usable before .Finish())
