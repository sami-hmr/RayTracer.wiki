```cpp
class AShape : public IShape {
    public:
    void setMaterial(std::unique_ptr<Material> &) override;
    protected:
    std::unique_ptr<Material> material_;
};
```