# Object Oriented Programming
## Why Object Oriented Programming?
* To mimic how "**PEOPLE**" act and think in real world.
* People recognize world as a "**Set of Objects**"
    * An **Object** has a **states** and **actions**
    * States: Variables
        * `std::string name;`
    * Actions: Functions
        * `void Speak();`
## Object Oriented Programming
* Basic component that constructs a program is an "Object"
* A program is a set of objects interacting
* But, in the end, all codes run in "Procedural Programming" manner
* OOP is very subjective -> thus need to evaluate every opinions in order to follow the best way to program your application

## Four Characteristics of OOP
1. Encapsulation
2. Inheritance
3. Polymorphism
4. (Data) Abstraction (below is optional characteristics)
5. Association
6. Composition
7. Aggregation

### Encapsulation
* Capsules the **data** and **methods** related to the data
* "Data Hiding"
    * Hides the data from the external world (other classes)

### Inheritance
* More like "evolution"
* Creating a "expanded" class from an existing class
* Practical Reason:
    * prevents code duplications
    * recyclable

### Polymorphism
* **Different Action** of **Different Types of Objects** from a **Single Command**
    * ```cpp
      Marine.Attack();   // attacks both ground and air units with machine gun
      Lurker.Attack();   // attacks only ground units with spikes
      Valkyrie.Attack(); // attacks only air units with missiles
      ```
* Program decides which function to call during run-time -> "Late Binding"
* Normal function calls are "Early Binding" -> decided on compile-time
* Needs to be inherited in order to perform polymorphism
    * Parent class declared the function (`virtual void Unit::Attack();`)
    * Child class overrides the function (`void Marine::Attack() override;`)