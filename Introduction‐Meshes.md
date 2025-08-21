# Introduction-Meshes

So we got a window now but how do we draw something ? Like a triangle ! 

## Let's create a simple triangle 

So i will give you the whole code for a triangle and then explain step by step how it works. This way you have a example and get the Ah-moments while reading.

```c++
#include <Zap.h>

int main()
{
    zap::Init();
    
    zap::Window(800, 600, "Hello Triangle !");

    zap::InitGlad();

    zap::Mesh2D mesh()    

    while(window.Open())
    {
         
         window.Update();
         window.Draw();
    } 
     
    zap::Delete();
}
```



