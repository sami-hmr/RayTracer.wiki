## RayTracer config file

for this page, we will assume you are aware of the libconfig format, if not
I invite you to read the page dedicated to [libconfig syntax](https://github.com/EpitechPromo2028/B-OOP-400-PAR-4-1-raytracer-boris.cheng/wiki/cfg-file-syntax)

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

- [Sphere](https://github.com/EpitechPromo2028/B-OOP-400-PAR-4-1-raytracer-boris.cheng/wiki/sphere)
- [Sphere](https://github.com/EpitechPromo2028/B-OOP-400-PAR-4-1-raytracer-boris.cheng/wiki/triangle)
- [Sphere](https://github.com/EpitechPromo2028/B-OOP-400-PAR-4-1-raytracer-boris.cheng/wiki/plane)
- [Sphere](https://github.com/EpitechPromo2028/B-OOP-400-PAR-4-1-raytracer-boris.cheng/wiki/cylinder)
- [Sphere](https://github.com/EpitechPromo2028/B-OOP-400-PAR-4-1-raytracer-boris.cheng/wiki/custom-shapes)
