# HOPEful
HOPEful is the library that allows you to display 3D graphics using OpenGL.

The architecture is based on two graphs:
* A scene graph to create a scene with different objects. These objects can have parent link to be easily transformed (translation, rotation, scale) together when needed.
* A frame graph to structure the rendering steps. You can use, for example, the framegraph for setting up deferred rendering with post-render effects (bloom, ...), having a HUD above your 3D render, etc.

## Scene graph
The scene graph uses an Entity-Component structure.
* An Entity is a node that can bear several Component objects. It also contains the transformation matrix for putting the node in a 3D space.
* A Component adds a specific element to an Entity. Each Component is independent of the others and it does not care about position in the 3D space or the hierarchy in the scene graph. Some components are used as: meshes, materials, camera, lights, etc...

The scene graph is "executed" through a [Visitor](https://en.wikipedia.org/wiki/Visitor_pattern). So, the way the Components are parsed is completely independent of the Components themselves and the same scene graph can be executed using different graphics API (DirectX, OpenGL/ES, Vulkan, Metal...).

Most of the components are parsed one after another. You just attach them to the wanted Entity and that's it! Yet, some Component types can require a "global view" to be processed all together. For example, lights are all sent together to a shader program. To optimize the software and avoid the research of lights in the complete scene graph, such components as lights are registered in the scene. That's why you have to register/deregister these Components. If the lights are not registered, they cannot be taken into account for the shaders processing. This point should be improved in a later version of the HOPEful library though.

In the following lines, an example to attach a Mesh and a PhongMaterial components to an Entity.

```c++
Hope::Entity* parent = ... ;
...
// Attach a mesh.
Hope::Entity* cubeEntity = new Hope::Entity(parent) ;
Hope::MeshComponent* meshComponent = new Hope::MeshComponent("path/to/my/cube/file.obj") ;
cubeEntity -> addComponent(meshComponent) ;

// Attach the material to display the mesh with.
Hope::PhongMaterialComponent* phongMaterial = new Hope::PhongMaterialComponent() ;
Hope::Color ambientColor(1.f, 0.f, 0.f, 1.f) ;
phongMaterial -> setAmbient(ambientColor) ;
cubeEntity -> addComponent(phongMaterial) ;

// That's all, folks!
```

We will see later how the frame graph works and how to set up a new project.  :sweat_smile: