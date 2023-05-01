Public, private and protected are access specifiers in a class. Anything that is in private is not accessible outside of the class. Anything that is in public is accessible outside of the class. Protected members/data cannot be accessed outside the class, but they can be accessed by derived classes.

```
class Shapes
{
private:
    int length;	
    int width;
    int height;

public: // Method prototype.
int calc_area(int length; int width);



};