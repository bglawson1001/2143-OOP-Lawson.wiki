Encapsulation involves specificing which data can be accessed from a class. There are three types which include private, public, and protected. 
In this example the vector class includes various data and methods used to modify a linked list. The head and rear are private because they need
to be protected, while the methods used to modify the linked list are public. 

```
class Vector {
private:
    Node* Head;
    Node* Rear;


public:
    Vector();
    Vector(int A[], int size);
    Vector(string Filename);
    Vector(const Vector&);


    // Function Prototypes
    void pushFront(int val);
    void pushRear(int val);
    void pushFront(const Vector&);
    void pushRear(const Vector&);
    void inOrderPush(int val);
    int popAt(int);
    int popFront();
    int popRear();
    int find(int key);
    void pushAt(int loc, int val);
    friend ostream& operator<<(ostream&, const Vector&);
    friend fstream& operator<<(fstream&, const Vector&);
    // IntList operator+(const int);
    void operator+(int);
    Vector operator+=(const int);
    Vector& operator=(const Vector&);
    int& operator[](const int);
};