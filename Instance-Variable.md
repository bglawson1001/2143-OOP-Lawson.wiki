An instance variable does not contain the static keyword, and each object will have it's own instance variable. 

```

public class Employee {

public int id;

public double salary;

}

public class Test{

public static void main(string[] args){

Employee e1= new Employee();

e1.id=1;

e1.salary= 20000;

Employee e2= new Employee();

e2.id =2;

e2. salary = 25000;

}

};