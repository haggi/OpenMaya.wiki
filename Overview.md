This is how a rendering works from the click on the render button until the final image:

All the interface elements are created as python scripts, as well as the complete renderer setup in maya what includes creation of a new renderer element and all its callbacks. The renderer is defined here: [Renderer Definition](https://github.com/haggi/OpenMaya/blob/master/src/common/python/Renderer/__init__.py#L402)

So if you click the render button the script assoziated with "Render procedure" is called.

