Parsing the scene takes place here: [Parse scene](https://github.com/haggi/OpenMaya/blob/master/src/common/cpp/mayaScene.cpp#L362)

The whole maya scene is parsed in a top down manner. The topmost node is the world node, then all children are searched. I do it this way to be able to easily use hierarchical inheritance.