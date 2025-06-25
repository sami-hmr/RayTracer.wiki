```
{
    type = "shape"
    name = "customShape"
    data = {
    file = "3dmodels/yourFile.obj"
        scale = 0.5
        pos = {
            x = -2
            y = -0.9
            z = 1.3
        }
        rotation = {
            x = 0
            y = 3
            z = 0
        }
    }
    material = {
        type = "dielectric"
        data = {
            refraction_index = 0.5
            red = 224
            green = 224
            blue = 224
        }
    }
}
```