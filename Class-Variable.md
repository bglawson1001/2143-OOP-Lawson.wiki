Class variables are variables declared within the class, and are shared by all instances of the class. 

```
class Shark:
    animal_type = "fish"

new_shark = Shark()
print(new_shark.animal_type)