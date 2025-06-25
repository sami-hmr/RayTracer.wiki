## Hit Record
```cpp
class HitRecord {
    public:
    bool missed = true;
    double t = 0;
    bool frontFace = false;
    Math::Vector3D normal;
    Math::Vector3D p;
    const IShape *shapeHit;
    const Material *mat;

    HitRecord() = default;
    HitRecord(
        const double t,
        const Ray &ray,
        const IShape &shape, const Math::Vector3D &normal,
        const std::unique_ptr<Material> &mat
    );
};
```