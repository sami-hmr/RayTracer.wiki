## How to write your own shape

to create your how shape, you need to create a class that inherit from [AShape](https://github.com/EpitechPromo2028/B-OOP-400-PAR-4-1-raytracer-boris.cheng/wiki/ashape)

you need to overwrite all the following methods:

```cpp
void move(const Math::Vector3D &offset);
void rotate(const Math::Vector3D &angles);
void scale(size_t scale);
void setPosition(const Math::Vector3D &newPos);
HitRecord hits(const Ray &ray, Interval ray_t) const;
Math::Vector3D getPointColor(const Math::Vector3D &point) const;
void setMaterial(std::unique_ptr<Material> &);
std::unique_ptr<Material> &getMaterial();
void save(libconfig::Setting &parent) const;
```

[here](https://github.com/EpitechPromo2028/B-OOP-400-PAR-4-1-raytracer-boris.cheng/wiki/methods_details) is the specifications of all the methods

you also need to have a constructor with the following syntax:
```cpp
YourCustomShape(const libconfig::Setting &);
```
it means that it is your job to parse the elements inside the 'data' object

finally, you need a function in c called "entry_point" like this:
```cpp
extern "C" {
void *entry_point(const libconfig::Setting &config) {
  return new YourCustomShape(config);
}
}
```

## How to write your own material

to create your how shape, you need to create a class that inherit from [Materials](https://github.com/EpitechPromo2028/B-OOP-400-PAR-4-1-raytracer-boris.cheng/wiki/materials)

you need to overwrite all the following methods:
```cpp
bool scatter(const Ray &r_in, const HitRecord &rec, Math::Vector3D &attenuation, Ray &scattered) const;
std::unique_ptr<Material> duplicate(void);
void setColor(const Math::Vector3D &newColor);
void save(libconfig::Setting &parent) const;
Math::Vector3D emitted(const Ray &, const HitRecord &);
```
[here](https://github.com/EpitechPromo2028/B-OOP-400-PAR-4-1-raytracer-boris.cheng/wiki/material-methods) is the specifications of all the methods

you also need to have a constructor with the following syntax:
```cpp
YourCustomMaterial(const libconfig::Setting &);
```
it means that it is your job to parse the elements inside the 'data' object

finally, you need a function in c called "entry_point" like this:
```cpp
extern "C" {
void *entry_point(const libconfig::Setting &config) {
  return new YourCustomMaterial(config);
}
}
```