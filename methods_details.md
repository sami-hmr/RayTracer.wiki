## Shapes methods

### move
```cpp
void move(const Math::Vector3D &offset);
```
this method move your shape by an offset.

### rotate
```cpp
void rotate(const Math::Vector3D &angles);
```
this method rotate your shape by an offset.

### scale
```cpp
void scale(size_t scale);
```
this method is to scale your shape by a number.
***note***: scaling by 1 wont make any difference and scaling by 2 will double the size

### set position
```cpp
void setPosition(const Math::Vector3D &newPos);
```
this method, unlike the move method, set the position of your shape

```cpp
HitRecord hits(const Ray &ray, Interval ray_t) const;
```
this method, return a hit record instance with the information of the possible hit of the ray on your shape
for more information about hitRecord: [click here](https://github.com/EpitechPromo2028/B-OOP-400-PAR-4-1-raytracer-boris.cheng/wiki/hit-record)

### get point color
```cpp
Math::Vector3D getPointColor(const Math::Vector3D &point) const;
```
this method return the color of the pixel associated with the point on your texture.
if the shape has no textures, it will automaticly not use it, you do not have to worry about it

### set material
```cpp
void setMaterial(std::unique_ptr<Material> &);
```
this is a very optional method, that let you do things with the material instance inside the AShape,
by default, it only set the material, you do not need to override it.

### get material
```cpp
std::unique_ptr<Material> &getMaterial();
```
get the material of the shape, just as the method above, you dont have to override it

### save
```cpp
void save(libconfig::Setting &parent) const;
```
write the data of the shape inside a parent libconfig node. [for more infos about libconfig](https://github.com/EpitechPromo2028/B-OOP-400-PAR-4-1-raytracer-boris.cheng/wiki/cfg-file-syntax)