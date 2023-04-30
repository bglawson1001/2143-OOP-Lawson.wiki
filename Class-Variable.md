Class variables are variables declared within the class, and are shared by all instances of the class. 

```
public class Employee {

public static int id;

public static double salary;

}

public class Test {

public static void main(string[] args){

Employee e1= new Employee();

Employee e2= new Employee();

}

}