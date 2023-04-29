A constructor is a unique type of function used to create an object. In this example below nodes are used for a linked list. 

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