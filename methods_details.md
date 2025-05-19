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
for more information about hitRecord: [click here]()

Math::Vector3D getPointColor(const Math::Vector3D &point) const;
void setMaterial(std::unique_ptr<Material> &);
std::unique_ptr<Material> &getMaterial();
void save(libconfig::Setting &parent) const;