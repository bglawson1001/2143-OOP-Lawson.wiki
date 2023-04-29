A constructor is a unique type of function used to create an object. In this example the constructor created the nodes which will then be used in a linked list.
```
struct Node {
public:
    int data;
    Node* next;

    // default constructor
    Node() {
        data = 0;
        next = nullptr;
    }

    // overloaded constructor
    Node(int x) {
        data = x;
        next = nullptr;
    }
};