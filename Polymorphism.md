This is when the same function or object is able to behave differently in different scenarios. This example shows the addition operator being used in diffrent ways. The first code block shows addition on integers, and the second code block shows addition on strings which results in concatenation.

```
int a = 5;
int b = 5;
int sum = a + b;  // sum =10

string firstName = "Brayden ";
string lastName = "Lawson";

// name = "Brayden Lawson "
string name = firstName + lastName;