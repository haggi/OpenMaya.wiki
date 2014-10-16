Welcome to the OpenMaya wiki!

Here you will find an overview over the system, how it works and why I created it this way.

I like rendering and I really appreciate the work of smart peope who are able to write renderers. But very often I was annoyed by the fact that I first have to build my scene in maya, export is as obj, load it into the renderer, maybe write some scripts, try to create lights, assing renderes own shaders and render over commandline or in the renderers own interface. So my idea was to create a frameworks which is able to do a lot of the basic work which is needed to implement a renderer. 

And indeed after some years, I now have an framework wich can create a the structure of a new renderer plugins with one script. All the basic elements are copied from a template repository and it can be compiled and loaded into maya. Of course it does not do anything if you hit render, but hey, it works ;)

With this basic plugin a working version can be implemented quite fast. Of course it depends a bit from the renderers API. But if it is well designed, meshes, lights and cameras can be created and a renderer can be started within one or two days.


[Overview](https://github.com/haggi/OpenMaya/wiki/Overview)<br>



Plese see at the renderer specific pages for compile details.

[mayaToAppleseed](https://github.com/haggi/OpenMaya/wiki/mayaToAppleseed)<br>
[mayaToMantra](https://github.com/haggi/OpenMaya/wiki/mayaToMantra)<br>


[How to add a new renderer?](https://github.com/haggi/OpenMaya/wiki/How-to-add-a-new-renderer)<br>

