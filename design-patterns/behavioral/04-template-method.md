# Behavioral Patterns: Template Method - The Algorithm Skeleton! 🏗️

Welcome back! Command pattern tho manam actions ni encapsulate cheyadam chusam. Ippudu manam inheritance ni clever ga use chese oka pattern ni chuddam: **The Template Method Pattern**.

### The Problem: An Algorithm with Interchangeable Steps

Imagine you are a contractor building different types of houses. The overall process (the "algorithm") for building any house is the same:
1.  Build the foundation.
2.  Build the pillars.
3.  Build the walls.
4.  Install windows and doors.
5.  Paint the house.

Ee **skeleton** of the algorithm fix ga untundi. Kani, konni specific **steps** marutayi.
-   A `WoodenHouse` will have wooden walls and pillars.
-   A `BrickHouse` will have brick walls and concrete pillars.

Ee logic ni ela implement chestam? Manam prathi house type ki separate `build()` method rayakudadu, endukante chala code (foundation, windows logic) repeat avutundi.

Manaki oka solution kavali: oka algorithm skeleton ni oka base class lo define chesi, daani loni konni specific steps ni matrame subclasses tho override cheyinchali, without changing the algorithm's overall structure. Ee solution ye **The Template Method Pattern**.

> The Template Method Pattern defines the skeleton of an algorithm in an operation, deferring some steps to subclasses. Template Method lets subclasses redefine certain steps of an algorithm without changing the algorithm's structure.

---

## The Core Idea: An Abstract Recipe

Ee pattern lo, manam oka abstract base class create chestam. Daani lo, `final` ga mark chesina oka "template method" untundi. Ee method, algorithm loni anni steps ni correct order lo call chestundi. Ee steps lo konni concrete (base class lone implemented), konni abstract (subclasses must implement).

```mermaid
classDiagram
    class AbstractClass {
        +templateMethod()
        #primitiveOperation1()
        #primitiveOperation2()
        #hook()
    }
    class ConcreteClass {
        #primitiveOperation1()
        #primitiveOperation2()
    }
    AbstractClass <|-- ConcreteClass

    <<Abstract>> AbstractClass
```
-   **`templateMethod()`**: The final method that defines the skeleton.
-   **`primitiveOperation()`**: Abstract methods that subclasses must implement.
-   **`hook()`**: Optional methods with a default implementation in the base class. Subclasses can override them if they want to "hook into" the algorithm.

### Let's Code our House Building Process!

**Step 1: The Abstract Class with the Template Method**

```java
// HouseBuilder.java (Abstract Class)
public abstract class HouseBuilder {

    // This is the "Template Method". It's final so subclasses can't override it.
    public final void buildHouse() {
        buildFoundation();
        buildPillars(); // This will be different for each house type
        buildWalls();   // This will also be different
        buildWindows();
        if (customerWantsGarden()) { // This is a "hook"
            buildGarden();
        }
        System.out.println("House is built successfully!");
    }

    // Common methods, implemented in the base class
    private void buildFoundation() {
        System.out.println("Building a strong concrete foundation.");
    }

    private void buildWindows() {
        System.out.println("Installing glass windows.");
    }

    private void buildGarden() {
        System.out.println("Building a beautiful garden.");
    }

    // Abstract methods to be implemented by subclasses
    protected abstract void buildPillars();
    protected abstract void buildWalls();

    // A "hook" method. Subclasses can override it, but don't have to.
    protected boolean customerWantsGarden() {
        return false; // Default is no garden
    }
}
```

**Step 2: The Concrete Classes**

```java
// WoodenHouseBuilder.java (Concrete Class A)
public class WoodenHouseBuilder extends HouseBuilder {
    @Override
    protected void buildPillars() {
        System.out.println("Building pillars with wood beams.");
    }

    @Override
    protected void buildWalls() {
        System.out.println("Building walls with wooden panels.");
    }
}

// BrickHouseBuilder.java (Concrete Class B)
public class BrickHouseBuilder extends HouseBuilder {
    @Override
    protected void buildPillars() {
        System.out.println("Building pillars with concrete and steel.");
    }

    @Override
    protected void buildWalls() {
        System.out.println("Building walls with red bricks.");
    }

    // This subclass chooses to use the hook!
    @Override
    protected boolean customerWantsGarden() {
        return true;
    }
}
```

**Step 3: The Client Code**

```java
// ConstructionSite.java (Client)
public class ConstructionSite {
    public static void main(String[] args) {
        System.out.println("--- Building a Wooden House ---");
        HouseBuilder woodenHouse = new WoodenHouseBuilder();
        woodenHouse.buildHouse();

        System.out.println("\n--- Building a Brick House ---");
        HouseBuilder brickHouse = new BrickHouseBuilder();
        brickHouse.buildHouse();
    }
}
```

### Interview Focus: Template Method vs. Strategy

Ee rendu patterns kuda behavior ni change cheyadaniki use chestaru, kani approach veru. Idi chala common interview question.

| Feature            | Template Method                                | Strategy                                       |
| ------------------ | ---------------------------------------------- | ---------------------------------------------- |
| **Granularity**    | Changes **parts** of a single algorithm.       | Replaces the **entire** algorithm.             |
| **Mechanism**      | Uses **Inheritance**.                          | Uses **Composition** (or "delegation").        |
| **Coupling**       | Tighter coupling (subclass is tied to parent). | Looser coupling (context and strategy are independent). |
| **When to use?**   | When you have a fixed algorithm skeleton with minor variations in steps. | When you have multiple, completely different algorithms for a task. |

**The Hollywood Principle:** "Don't call us, we'll call you." Template Method ee principle ni follow avutundi. Base class (`HouseBuilder`) subclasses (`WoodenHouseBuilder`) ni call chestundi, vice versa kaadu.

---

**Cliffhanger:** Template Method lo, algorithm structure fixed ga untundi. Kani, oka vela oka object యొక్క behavior, daani internal **state** batti completely maaripotu unte? For example, oka `Order` object `NEW` state lo unnapudu `ship()` cheyalem, kani `CONFIRMED` state lo unnapudu cheyochu. Ee state-based behavior ni chala `if/else` or `switch` statements lekunda ela manage cheyali? 🤔 Ee state machine problem ki elegant solution ye **The State Pattern**. Ready to manage states like a pro? 🔄✨