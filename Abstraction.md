Abstraction can be defined as hiding the implementation, and unnecessary data from the user. This is done because most of the time the user does not need to know the implementation of a function, formula, etc. Most of the time they just need to see the result of the program. 

#include <iostream>
using namespace std;

// Abstract base class
class Shape {
  protected:
    float width, height;
  public:
    // Setter functions
    void setWidth(float w) {
        width = w;
    }
    void setHeight(float h) {
        height = h;
    }
    // Getter functions
    float getWidth() {
        return width;
    }
    float getHeight() {
        return height;
    }
};

// Derived class
class Rectangle : public Shape {
  public:
    float getArea() {
        return width * height;
    }
};

int main() {
  Rectangle rect;
  rect.setWidth(5);
  rect.setHeight(6);

  cout << "Width: " << rect.getWidth() << endl;
  cout << "Height: " << rect.getHeight() << endl;
  cout << "Area: " << rect.getArea() << endl;

  return 0;
}
