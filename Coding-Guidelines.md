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
      marine.Attack();   // attacks both ground and air units with machine gun
      lurker.Attack();   // attacks only ground units with spikes
      valkyrie.Attack(); // attacks only air units with missiles
      ```
* Program decides which function to call during run-time -> "Late Binding"
* Normal function calls are "Early Binding" -> decided on compile-time
* Needs to be inherited in order to perform polymorphism
    * Parent class declared the function (`virtual void Unit::Attack();`)
    * Child class overrides the function (`void Marine::Attack() override;`)
* Practical Reason:
    * Save and Deal with different types of classes uniformly
        * ex) call `Attack()` function uniformly using `for` statements
            * ```
              std::vector<Unit*> units;    // {Marine* marine, Lurker* lurker, Valkyrie* valkyrie}
              for (const Unit* unit : units)
              {
                  unit->Attack();
              }
              ```

### (Data) Abstraction
* Abstraction means "Generalization"
* If you are using a class, you need not know the internal details of the class
    * All you have to do is to use the methods given

### Association
* Relation where a class uses the functions given by another class
* Divided into **Aggregation** and **Composition**
    * Often referred as "Composition" as whole

### Composition
* Creating a class out of other classes
    * ex) Person is consisted of:
        * Brain
        * Stomach
        * Bones
        * etc...
* Each subclasses doesn't mean anything when used alone
* Main class' lifecycle is subclasses' lifecycle

### Aggregation
* Each subclasses has there own lifecycle
    * ex) Desktop is consisted of:
        * Monitor
        * CPU
        * Keyboard
        * Mouse
        * etc...

## Class
* Recipe to create a new object
    * Attribute (State)
    * Action
    * etc.

### State
* Also called as:
    * Member Variable
    * Field
    * Attribute
    * etc.

### Action
* Also called as:
     * Member Function
     * Method
     * Message

### Memory Structure
* Stack Allocation
    * ```
      Marine marine();    // allocated into stack
      ```
* Heap Allocation
    * ```
      Marine* marine = new Marine();    // dynamically allocated into heap
      ```

### Instance
* Another word for "object"
* Instantiation: creating an object from a class

### Pass by Pointer / Reference
* Passing by value doesn't change the original variables' states
    * ```
      void ChangeUnitHp(Unit unit, int newHp)
      {
          unit.hp = newHp;
      }

      Marine marine; // hp == 50
      ChangeUnitHp(marine, 10);
      // marine's hp is still 50
      ```
* Passing by Pointer
    * ```
      void ChangeUnitHp(Unit* unit, int newHp)
      {
          unit->hp = newHp;
      }

      Marine* marine = new Marine(); // hp == 50
      ChangeUnitHp(marine, 10);
      // marine's hp is now 10
      ```
* Pass by Reference
    * ```
      void ChangeUnitHp(Unit& unit, int newHp)
      {
          unit.hp = newHp;
      }

      Marine marine; // hp == 50
      ChangeUnitHp(marine, 10);
      // marine's hp is now 50
      ```

### Data Initialization
* C doesn't default initialize the member variables ("trash value")

### `.`, `->` operator
* `.` operator
    * Access object's member variable
* `->` operator
    * Access member variable of the object indirected by the pointer

### Constructor
* An object must be "valid" when made
* Compiler creates default constructor when there is none
    * this is how C++ default initializes unlike C
    * but... if not intended, then do not let compiler decide on its own

#### Why Initialize with Constructors?
1. The term Constructor already containes the meaning to "construct" an object
    * you don't construct something that is empty / invalid
2. Postcondition: State of an object must be valid as soon as constructed
3. UX
    * Might lead Users of the class into mistakes
    * What if new member variable is added to the class? The users must update their own "initialization codes"
    * What state should I initialize, and what value should I use?

### Access Modifier
* Object must be responsible of its own state
* `public`: Anyone can access
* `protected`: Any children can access
* `private`: Off limits, only same classes allowed

#### Why Use "`private` Methods"?
* Prevents code duplications
* Sometimes used to privatize constructors

### Getters / Setters
#### Getters
* Used to let external world read certain states
* Normally create a public method
    * ```
      marine.GetHp();    // 50
      ```

#### Setters
* Used to let external world write certain states
* Normally create a public method
    * ```
      marine.SetHp(30);   // marine's hp is now 30
      ```
* Setters aren't a MUST!! If not needed, then don't implement it!!

#### Advantages of Accessing a State using Methods
1. No need to save member variable, just calculate them in getter
2. setter can perform additional logic
3. can implement polymorphism through inheritance

### Best Practice: Member variables are `private`
* Data Hiding. Information Hiding

### Best Practice: New objects must be valid
* Use Constructors

### Best Practice: Add getters freely
* But don't return them by Reference! CONST REFERENCE!!

### Best Practice: Think before adding setters
* Ideal way to write a state:
    * User of the object directs some action
    * As a result of the action, a state changes
    * Thus, the object has changed the state by itself

## How to Think Object Orientedly?
* Real world objects are passive
* Objects in OO are a bit more active

## Flexible Design is not the Best!!
* Flexibility == Recyclability
* Why recycle?
    * Can use that code to somewhere else
* Why not recycle?
     * There might be no gains to the end-users
* You must balance between "Performance" and "Flexibility"!!

# OOP Study Guideline
1. Be in a Basic Attidue of a Programmer
    * Write readable, clear code
    * Write codes hard to make mistakes
    * Write codes that solves problems
    * Debug when a problem occurs
2. Learn how to recycle when needed

# Static Method
## Problem with OOP
* Even simple operations require an object
* What if I need to perform class-wise, not object-wise?

## Static Member Function
```
static const char* GetName();
```

## Static Class and Constructor
* Available, but normally is deleted or privatized
    * Static classes provide static functions, so why allocate unneeded memory?
```
public:
    StaticClass() = delete;
```
or
```
private:
    StaticClass();
```

## Static Member Variable
```
// Marine.h
class Marine
{
public:
    Marine()
    {
        // ...
        ++msNumCreated;
    }
    // ...
    static size_t GetNumCreated()
    {
        return msNumCreated;
    }
private:
    // ...
    static size_t msNumCreated;    // tracks the number of Marines created
};

// Marine.cpp
size_t Marine::msNumCreated = 0;

// Main.cpp
int main()
{
    Marine marine0;    // msNumCreated = 1
    Marine marine1;    // msNumCreated = 2
    Marine::GetNumCreated();    // 2
}
```

## `static`
1. `static` member variable and member functions belongs to the class (exists uniquely)
2. non-`static`s belongs to the object (there are *n* non-`static`s if there are *n* objects)
3. non-`static` -> `static` : Accessible
4. `static` -> non-`static` : Inaccessible
* Why Global < `static`
    1. can control accessibility through access modifier
    2. name duplication is less possible because `static`s exists in the class

# Design Pattern
* Humans love patterns
* Solutions to common problems in Software Architecturing
* Common, General
* **Not a Complete Solution**

## Advantages (from the Writers of GoF)
1. Already Validated, Tested. Improves development speed
    * Can prevent "unknown" issues
    * but wait, "unknown"? that means we don't know the pattern?
2. Construct a common terminology among programmers

## Disadvantages (from the real world)
1. Wrong answers
    * The book is based on C++. But other languages doesn't need half of their solutions
2. You can call "guidelines" as "patterns"
    * just a guideline
    * very subjective
    * not a solution, so its not a pattern
    * we call something more detailed as "BEST PRACTICE"
3. **Often malused**
    * Makes program complicated
    * Students are subject to this kind of mistakes
4. **Inefficient**
    * Design patterns are very common and abstract
    * can result in duplicate codes, drops performance
5. Not really "innovative"
    * There are already a lot of abstraction methods being used, why bring up some other terminology from another field?

## How to Study Design Pattern?
1. To prevent oneself from poisoned apple
2. There are some patterns frequently used
    * used without knowing that it is some kind of a pattern
* Studying design pattern with a book requires more than two years of professional experience. Just program without knowing it.

## Singleton Pattern
* **Restrict number of instance to ONE**
1. Maximum one instance per run-time
2. Can be access globally

```
// Singleton.h
class Singleton
{
public:
    static Singleton* GetInstance();
private:
    Singleton() = default;
    static Singleton* msInstance;
};

// Singleton.cpp
Singleton* Singleton::msInstance = 0;

static Singleton* Singleton::GetInstance()
{
    if (msInstance == nullptr)
    {
        msInstance = new Singleton();
    }

    return msInstance;
}
```

### Singleton vs `static`
#### What `static` Can't Do
1. Polymorphism
2. Can't switch to Multiton
3. Can't control when to initialize the object

# Inheritance