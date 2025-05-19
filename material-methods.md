## Material methods

### scatter
```cpp
scatter(const Ray &r_in, const HitRecord &rec, Math::Vector3D &attenuation, Ray &scattered) const;
```
define how your material handle the incomming light

### duplicate
```cpp
std::unique_ptr<Material> duplicate(void);
```

### setColor
```cpp
void setColor(const Math::Vector3D &newColor);`
```
this method set the color of your material, if your material does not handle a color, you can return

### save 
```cpp
void save(libconfig::Setting &parent) const;
```
write the data of the material inside a parent libconfig node. [for more infos about libconfig](https://github.com/EpitechPromo2028/B-OOP-400-PAR-4-1-raytracer-boris.cheng/wiki/cfg-file-syntax)
