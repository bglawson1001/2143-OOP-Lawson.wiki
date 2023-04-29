A class is defined as template/blueprint for an object. It will have the data and methods that the particular object will contain. 

```
class Box {
private: // not necessary since default is private
  double length;
  double width;
  double height;

public:
  Box();
  Box(double, double, double);
  //Box(const Box &);
  double getWidth();
  double getLength();
  double getHeight();
  void setWidth(double);
  void setLength(double);
  void setHeight(double);
  void expand(double);
  void expand(double, double, double);
  void shrink(double);
  void shrink(double, double, double);
  double getVolume();
  friend ostream &operator<<(ostream &os, const Box &other) {
    return os << "["
              << "Length: " << other.length << ", Width: " << other.width
              << ", Height: " << other.height << "]";
  }
  Box operator+(const Box &rhs) {
    return Box(this->length + rhs.length, this->width + rhs.width,
               this->height + rhs.height);
  }
};