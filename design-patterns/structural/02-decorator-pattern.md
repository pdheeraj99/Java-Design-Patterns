# Structural Patterns: Decorator - The Object Wrapper! 🎨

Welcome back, fellow architect! Adapter pattern tho manam incompatible interfaces ni kalipam. Ippudu, inko powerful "wrapping" pattern chuddam: **The Decorator Pattern**.

### The Problem: Adding Behavior Dynamically

Imagine you're running a coffee shop. You have a basic `Coffee` object. Customers can ask for add-ons like `Milk`, `Sugar`, `Caramel`, etc.

How would you model this?
-   **Inheritance?** `CoffeeWithMilk`, `CoffeeWithSugar`, `CoffeeWithMilkAndSugar`, `CoffeeWithMilkAndCaramel`... 🤯 Ee approach tho classes perigipoyi, "class explosion" ane problem vastundi. It's not flexible at all. Kothaga `WhippedCream` add cheyalante, మళ్ళీ anni combinations create cheyali.

Manaki oka solution kavali, adi unna `Coffee` object ki, daani code ni modify cheyakunda, dynamically (at runtime) kotta features (add-ons) ni add cheyagalagali.

Ee problem ki samadhaname **The Decorator Pattern**.

> The Decorator Pattern attaches additional responsibilities to an object dynamically. Decorators provide a flexible alternative to subclassing for extending functionality.

Simple ga cheppalante, manam oka object ni gift laaga wrap chestu veltam. Prathi wrapper, oka kotta feature ni add chestundi.

---

## The Core Idea: Wrap, Delegate, and Add

Decorator pattern lo, manam original object (`Coffee`) ni, same type (`Coffee`) unna wrapper objects (`MilkDecorator`, `SugarDecorator`) tho wrap chestam.

1.  The client code works with the common `Coffee` interface.
2.  The wrapper (Decorator) holds a reference to the object it's wrapping.
3.  When a method is called on the wrapper, it first **delegates** the call to the wrapped object, and then **adds its own behavior** before or after.

```mermaid
classDiagram
    direction BT
    Component <|-- ConcreteComponent
    Component <|-- Decorator
    Decorator <|-- ConcreteDecoratorA
    Decorator <|-- ConcreteDecoratorB
    Decorator o-- Component

    class Component {
        <<interface>>
        +operation()
    }
    class ConcreteComponent {
        +operation()
    }
    class Decorator {
        <<abstract>>
        #wrapped: Component
        +operation()
    }
    class ConcreteDecoratorA {
        +operation()
        +addedBehavior()
    }
    class ConcreteDecoratorB {
        +operation()
    }
```

### Let's Code our Coffee Shop!

**Step 1: The Component Interface**

```java
// Coffee.java (Component)
public interface Coffee {
    double getCost();
    String getDescription();
}
```

**Step 2: The Concrete Component (The base object)**

```java
// SimpleCoffee.java (Concrete Component)
public class SimpleCoffee implements Coffee {
    @Override
    public double getCost() {
        return 5.0; // Base price
    }

    @Override
    public String getDescription() {
        return "Simple Coffee";
    }
}
```

**Step 3: The Abstract Decorator**

Ee abstract class kuda `Coffee` interface ni implement chestundi and oka `Coffee` object ni hold chestundi.

```java
// CoffeeDecorator.java (Abstract Decorator)
public abstract class CoffeeDecorator implements Coffee {
    // The decorator HAS-A component it is wrapping
    protected final Coffee wrappedCoffee;

    public CoffeeDecorator(Coffee coffee) {
        this.wrappedCoffee = coffee;
    }

    // Delegate the calls to the wrapped object
    @Override
    public double getCost() {
        return wrappedCoffee.getCost();
    }

    @Override
    public String getDescription() {
        return wrappedCoffee.getDescription();
    }
}
```

**Step 4: Concrete Decorators**

Prathi add-on ki oka concrete decorator create chestam.

```java
// WithMilk.java (Concrete Decorator A)
public class WithMilk extends CoffeeDecorator {
    public WithMilk(Coffee coffee) {
        super(coffee);
    }

    @Override
    public double getCost() {
        // Delegate to wrapped object, then add its own cost
        return super.getCost() + 1.5;
    }

    @Override
    public String getDescription() {
        // Delegate to wrapped object, then add its own description
        return super.getDescription() + ", with Milk";
    }
}

// WithSugar.java (Concrete Decorator B)
public class WithSugar extends CoffeeDecorator {
    public WithSugar(Coffee coffee) {
        super(coffee);
    }

    @Override
    public double getCost() {
        return super.getCost() + 0.5;
    }

    @Override
    public String getDescription() {
        return super.getDescription() + ", with Sugar";
    }
}
```

**Step 5: The Client Code (Ordering Coffee)**

Ippudu manam కావలసినట్టు coffee ni decorate cheyochu.

```java
// CoffeeShop.java (Client)
public class CoffeeShop {
    public static void main(String[] args) {
        // Order a simple coffee
        Coffee myCoffee = new SimpleCoffee();
        System.out.println("Order 1: " + myCoffee.getDescription() + " | Cost: " + myCoffee.getCost());

        // Now, let's decorate it!
        // I want a coffee with milk.
        myCoffee = new WithMilk(myCoffee);
        System.out.println("Order 2: " + myCoffee.getDescription() + " | Cost: " + myCoffee.getCost());

        // Let's add sugar to the same coffee.
        myCoffee = new WithSugar(myCoffee);
        System.out.println("Order 3: " + myCoffee.getDescription() + " | Cost: " + myCoffee.getCost());

        System.out.println("\n--- New Order ---");

        // A complex order: Coffee with Sugar, then Milk
        Coffee anotherCoffee = new SimpleCoffee();
        anotherCoffee = new WithSugar(anotherCoffee);
        anotherCoffee = new WithMilk(anotherCoffee);
        System.out.println("Order 4: " + anotherCoffee.getDescription() + " | Cost: " + anotherCoffee.getCost());
    }
}
```
**Output:**
```
Order 1: Simple Coffee | Cost: 5.0
Order 2: Simple Coffee, with Milk | Cost: 6.5
Order 3: Simple Coffee, with Milk, with Sugar | Cost: 7.0

--- New Order ---
Order 4: Simple Coffee, with Sugar, with Milk | Cost: 7.0
```

### Advantages of Decorator Pattern

1.  **Open/Closed Principle:** Unna `SimpleCoffee` or `WithMilk` classes ni modify cheyakunda, manam kothaga `WithCaramel` lanti decorators ni add cheyochu.
2.  **Flexibility:** Runtime lo objects ki responsibilities add cheyochu or remove cheyochu.
3.  **Avoids Subclass Explosion:** Inheritance tho vache complexity ni avoid chestundi.

### Real-world Example: Java I/O Streams

Idi Decorator pattern ki classic example.
`new BufferedReader(new FileReader("my-file.txt"));`
-   `FileReader` (Concrete Component) file ni read chestundi.
-   `BufferedReader` (Concrete Decorator) buffering functionality ni add chestundi.
-   Rendu kuda `Reader` (Component) type ye.

---

**Cliffhanger:** Decorator pattern tho manam object ki behavior ni add chesam. Kani oka vela manam object ki **access** ni control cheyali anukondi? For example, oka pedda image object undi, adi memory loki load cheyadaniki chala time padutundi. App open avvagane load cheyakunda, aa image kanipinchinappudu matrame load cheyali (**Lazy Loading**). Leda, oka user ki konni actions cheyadaniki permission undo ledo check cheyali (**Access Control**). Ee "controlling access" problem ni solve chese pattern ye **The Proxy Pattern**. Ready to meet the gatekeeper? 🕵️‍♂️✨