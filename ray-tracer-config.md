## RayTracer config file

for this page, we will assume you are aware of the libconfig format, if not
I invite you to read the page dedicated to [libconfig syntax](https://github.com/PouletHalal/RayTracer//wiki/cfg-file-syntax)

### Camera

to init the camera, you can write an object at the root of the config file
```
camera = {
    pos = {
       x = 0
       y = 0
       z = 0
    };
};
```

### Scenes

to init the scenes, you have to create a list of list that contain objects named **objects**, each list will be a scene, containing objects
```
objects = (
    (
        {
            first object...
        },
        {
            second object...
        }
    );
);
```

### Objects

inside the scenes, you can initialize objects like this
```
{
   type = "typename"
   name = "plugin name"
   data = {
       ...
   }
}
```

#### Shapes

an object can be a shape
```
{
   type = "shape"
   name = "sphere"
   data = {
       ...
   }
}
```

### here a list of all the available shapes

- [Sphere](https://github.com/PouletHalal/RayTracer//wiki/sphere)
- [Triangle](https://github.com/PouletHalal/RayTracer//wiki/triangle)
- [Plane](https://github.com/PouletHalal/RayTracer//wiki/plane)
- [Cylinder](https://github.com/PouletHalal/RayTracer//wiki/cylinder)
- [Custom shapes](https://github.com/PouletHalal/RayTracer//wiki/custom-shapes)
