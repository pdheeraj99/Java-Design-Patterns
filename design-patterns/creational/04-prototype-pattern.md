# Creational Patterns: Prototype - The Cloner! 🐑🐑

Hello, creative coders! Manam ippativaraku objects ni scratch nunchi ela create cheyalo chusam (Factory, Builder). Kani, oka vela manaku unna object laage, kotta object kavali anukondi?

### The Problem: Expensive Object Creation

Imagine you have an object that represents a complex configuration loaded from a database.
`GameConfiguration config = loadConfigFromDB();`
Ee `loadConfigFromDB()` method chala time teesukuntundi anukondi. Ippudu manaku `config` object laage, konni chinna changes tho inko object kavali. Malli database nunchi load cheyadam anedi chala inefficient.

Inko example, Builder pattern tho manam `User` object create chesam. Aa `User` object ki 15 fields unnayi. Ippudu manaku same `User` object laage, just `username` matrame different ga unna inko object kavali. Malli Builder tho 14 fields set cheyadam tedious process.

Ee situation lo manaki help chese pattern ye **The Prototype Pattern**.

> The Prototype Pattern specifies the kinds of objects to create using a prototypical instance, and creates new objects by copying (cloning) this prototype.

Simple ga cheppalante, manam kotta object ni create cheyakunda, unna object ni **clone** chesi, kotta object ni tayaru chestam.

---

## The Core Idea: Clone and Modify

The idea is simple:
1.  Have a "prototype" object.
2.  When you need a new object, ask the prototype to make a copy of itself.
3.  Modify the copied object as needed.

```mermaid
classDiagram
    class PrototypeRegistry {
        -prototypes: Map~String, Shape~
        +addPrototype(key, proto)
        +getByKey(key): Shape
    }
    class Shape {
        <<interface>>
        +clone(): Shape
    }
    class Circle {
        -radius: int
        +clone(): Shape
    }
    class Rectangle {
        -width: int
        -height: int
        +clone(): Shape
    }
    PrototypeRegistry o-- Shape
    Circle --|> Shape
    Rectangle --|> Shape
```

---

## Interview Hot Topic: Shallow Copy vs. Deep Copy 🔥

Idi Prototype pattern lo atyantamu ముఖ్యమైన topic. Interviews lo definite ga adugutaru.

### Shallow Copy (పై పైన కాపీ)

-   Shallow copy lo, kevalam top-level fields matrame copy avtayi.
-   If a field is a primitive type (int, double), its value is copied.
-   **But**, if a field is an object reference (e.g., an `Address` object inside an `Employee` object), **only the reference is copied**, not the actual object.
-   **Result:** Both the original object and the cloned object will point to the **same** nested object. Okkarini mariste, rendo vaadu kuda maripotadu!

### Deep Copy (లోతుగా కాపీ)

-   Deep copy lo, anni fields recursively copy avtayi.
-   Nested objects kuda clone cheyadam jarugutundi.
-   **Result:** The original object and the cloned object are **completely independent**. Okati mariste, rendo daaniki sambandam undadu.

Let's see this in action.

### Let's Code it!

Java lo cloning `Cloneable` interface and `Object.clone()` method use chesi chestam.

**Step 1: The Prototype with Shallow Copy**

```java
// Address.java (A nested object)
public class Address {
    public String street;
    public Address(String street) { this.street = street; }
}

// Employee.java (Prototype with Shallow Copy)
public class Employee implements Cloneable {
    public String name;
    public Address address;

    public Employee(String name, Address address) {
        this.name = name;
        this.address = address;
    }

    @Override
    public Object clone() throws CloneNotSupportedException {
        // This is a SHALLOW COPY provided by Object.clone()
        return super.clone();
    }
}
```

**Testing Shallow Copy:**

```java
public class Main {
    public static void main(String[] args) throws CloneNotSupportedException {
        Address originalAddress = new Address("123 Main St");
        Employee originalEmployee = new Employee("Jules", originalAddress);

        // Clone the employee
        Employee clonedEmployee = (Employee) originalEmployee.clone();

        System.out.println("Original: " + originalEmployee.name + " @ " + originalEmployee.address.street);
        System.out.println("Cloned:   " + clonedEmployee.name + " @ " + clonedEmployee.address.street);

        // Now, let's change the street in the CLONED employee's address
        clonedEmployee.address.street = "456 New Ave";

        System.out.println("\n--- After changing cloned employee's address ---");
        System.out.println("Original: " + originalEmployee.name + " @ " + originalEmployee.address.street); // This also changed!
        System.out.println("Cloned:   " + clonedEmployee.name + " @ " + clonedEmployee.address.street);
    }
}
```
**Output:**
```
Original: Jules @ 123 Main St
Cloned:   Jules @ 123 Main St

--- After changing cloned employee's address ---
Original: Jules @ 456 New Ave
Cloned:   Jules @ 456 New Ave
```
Chusara? Cloned object address mariste, original object address kuda marindi. This is the danger of shallow copy.

**Step 2: Implementing Deep Copy**

Deep copy cheyadaniki, manam `clone()` method ni override chesi, nested objects ni kuda manually clone cheyali.

```java
// Address.java needs to be cloneable too!
public class Address implements Cloneable {
    public String street;
    public Address(String street) { this.street = street; }

    @Override
    public Object clone() throws CloneNotSupportedException {
        return super.clone();
    }
}

// Employee.java (Prototype with DEEP Copy)
public class Employee implements Cloneable {
    public String name;
    public Address address;

    public Employee(String name, Address address) {
        this.name = name;
        this.address = address;
    }

    @Override
    public Object clone() throws CloneNotSupportedException {
        // 1. Start with a shallow copy
        Employee clonedEmployee = (Employee) super.clone();

        // 2. Manually clone the nested objects
        clonedEmployee.address = (Address) this.address.clone();

        return clonedEmployee;
    }
}
```
Ippudu same `Main` class run cheste, output different ga untundi. Cloned object change cheste original object change avadu.

### When to Use Prototype?

-   Object creation anedi time-consuming or resource-intensive operation ainappudu.
-   Unna object nunchi chinna variations tho kotta objects create cheyali anukunnappudu.
-   Frameworks lo, client ki concrete classes teliyakunda objects ni copy cheyadaniki.

---

## Exercise Time! 🏋️‍♂️

As per our roadmap, it's time to handle collections.

**Task:** Create a `Document` class that has a `title` (String) and a list of `authors` (`List<String>`).
1.  Implement the `Cloneable` interface.
2.  Implement **deep copy** for this class. Remember, `super.clone()` does a shallow copy of collections too (it copies the reference to the list, not the list itself). You'll need to manually create a new list and copy the elements.
3.  Write a `Main` class to prove that your deep copy works: clone a document, add an author to the cloned document's list, and show that the original document's author list is unchanged.

---

**Cliffhanger:** Awesome! Manam ippudu creational patterns (Singleton, Factory, Builder, Prototype) anni cover chesam. We are now masters of object creation. Kani, manam create chesina ee classes and objects ni pedda, useful structures ga ela organize cheyali? Rendu sambandam leni interfaces ni kalipi pani cheyinchadam ela? Unna code ni modify cheyakunda kotta functionality add cheyadam ela? 🤔 Ee prashnalaki samadhaname **Structural Patterns**. Get ready to architect your code! Next up: **The Adapter Pattern**! 🔌✨