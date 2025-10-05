# Structural Patterns: Bridge - The Decoupler! 🌉

Hello and welcome back! Composite pattern tho manam tree structures ni handle chesam. Ippudu manam chudaboye pattern koncham advanced, kani chala powerful: **The Bridge Pattern**. Idi "class explosion" ane oka pedda problem ni solve chestundi.

### The Problem: When Two Dimensions of Variation Exist

Imagine you're building a graphics application. You have different **shapes** (`Circle`, `Square`) and different **drawing APIs** (`WindowsAPI`, `LinuxAPI`, `OpenGL`).

How would you structure this? A naive approach would be to use inheritance:
-   `WindowsCircle`
-   `LinuxCircle`
-   `OpenGLCircle`
-   `WindowsSquare`
-   `LinuxSquare`
-   `OpenGLSquare`

Chusara? Ikkada **class explosion** jarugutondi. Manam kothaga `Triangle` shape add cheyalante, 3 kottha classes create cheyali. Kothaga `MacOSAPI` add cheyalante, unna anni shapes ki kottha classes create cheyali. The number of classes is `(number of shapes) * (number of APIs)`. This is a maintenance nightmare!

Ee problem lo, manaki rendu independent dimensions of variation unnayi:
1.  The **Abstraction** (the `Shape` itself)
2.  The **Implementation** (the `DrawingAPI` used to draw it)

Manaki ee renditini **decouple** chese mechanism kavali, so that we can vary them independently. Ee decoupling mechanism ye **The Bridge Pattern**.

> The Bridge Pattern decouples an abstraction from its implementation so that the two can vary independently.

---

## The Core Idea: Favor Composition over Inheritance

Bridge pattern, inheritance బదులుగా composition ni vaadutundi.
-   Manam `Shape` hierarchy ni (`Circle`, `Square` extending `Shape`) separate ga maintain chestam.
-   Manam `DrawingAPI` hierarchy ni (`WindowsAPI`, `LinuxAPI` implementing `DrawingAPI`) separate ga maintain chestam.
-   The `Shape` (Abstraction) will contain a **reference** to a `DrawingAPI` (Implementation). Ee reference ye mana **bridge**.

```mermaid
classDiagram
    direction LR

    Abstraction <|-- RefinedAbstraction
    Abstraction o-- Implementor

    Implementor <|.. ConcreteImplementorA
    Implementor <|.. ConcreteImplementorB

    class Abstraction {
        # implementor: Implementor
        +operation()
    }
    class RefinedAbstraction {
        +refinedOperation()
    }
    class Implementor {
        <<interface>>
        +operationImpl()
    }
    class ConcreteImplementorA {
        +operationImpl()
    }
    class ConcreteImplementorB {
        +operationImpl()
    }
```
Ee diagram ni mana Shapes example ki map cheddam:
-   **Abstraction**: `Shape`
-   **RefinedAbstraction**: `Circle`, `Square`
-   **Implementor**: `DrawingAPI`
-   **ConcreteImplementor**: `WindowsAPI`, `LinuxAPI`

### Let's Build the Bridge!

**Step 1: The Implementor Interface and Concrete Implementors**

```java
// DrawingAPI.java (Implementor)
public interface DrawingAPI {
    void drawCircle(int x, int y, int radius);
    void drawSquare(int x, int y, int side);
}

// WindowsAPI.java (Concrete Implementor A)
public class WindowsAPI implements DrawingAPI {
    @Override
    public void drawCircle(int x, int y, int radius) {
        System.out.println("WindowsAPI: Drawing a Circle at (" + x + "," + y + ") with radius " + radius);
    }
    @Override
    public void drawSquare(int x, int y, int side) {
        System.out.println("WindowsAPI: Drawing a Square at (" + x + "," + y + ") with side " + side);
    }
}

// LinuxAPI.java (Concrete Implementor B)
public class LinuxAPI implements DrawingAPI {
    @Override
    public void drawCircle(int x, int y, int radius) {
        System.out.println("LinuxAPI: Drawing a Circle at (" + x + "," + y + ") with radius " + radius);
    }
    @Override
    public void drawSquare(int x, int y, int side) {
        System.out.println("LinuxAPI: Drawing a Square at (" + x + "," + y + ") with side " + side);
    }
}
```

**Step 2: The Abstraction**

```java
// Shape.java (Abstraction)
public abstract class Shape {
    // The "Bridge" is this reference to the implementor
    protected final DrawingAPI drawingAPI;

    protected Shape(DrawingAPI drawingAPI) {
        this.drawingAPI = drawingAPI;
    }

    // High-level abstract method
    public abstract void draw();
}
```

**Step 3: The Refined Abstractions**

```java
// Circle.java (Refined Abstraction A)
public class Circle extends Shape {
    private final int x, y, radius;

    public Circle(int x, int y, int radius, DrawingAPI drawingAPI) {
        // Pass the implementor to the super class
        super(drawingAPI);
        this.x = x;
        this.y = y;
        this.radius = radius;
    }

    @Override
    public void draw() {
        // The abstraction delegates the work to the implementation
        drawingAPI.drawCircle(x, y, radius);
    }
}

// Square.java (Refined Abstraction B)
public class Square extends Shape {
    private final int x, y, side;

    public Square(int x, int y, int side, DrawingAPI drawingAPI) {
        super(drawingAPI);
        this.x = x;
        this.y = y;
        this.side = side;
    }

    @Override
    public void draw() {
        drawingAPI.drawSquare(x, y, side);
    }
}
```

**Step 4: The Client Code**

```java
// BridgeClient.java
public class BridgeClient {
    public static void main(String[] args) {
        // Create a circle to be drawn using the Windows API
        Shape windowsCircle = new Circle(10, 20, 5, new WindowsAPI());
        windowsCircle.draw();

        // Create a square to be drawn using the Linux API
        Shape linuxSquare = new Square(30, 40, 8, new LinuxAPI());
        linuxSquare.draw();

        // We can easily switch the implementation!
        Shape linuxCircle = new Circle(10, 20, 5, new LinuxAPI());
        linuxCircle.draw();
    }
}
```
Ippudu chudandi, kothaga `Triangle` add cheyalante, just `Triangle` class okati create cheste chalu. Kothaga `MacOSAPI` add cheyalante, just `MacOSAPI` class okati create cheste chalu. Class explosion anedi ledu!

### Interview Focus: Bridge vs. Adapter

Idi chala tricky question. Rendu kuda indirection ni vaadutayi, kani purpose veru.

| Aspect             | Bridge                                       | Adapter                                          |
| ------------------ | -------------------------------------------- | ------------------------------------------------ |
| **Intent**         | To **decouple** abstraction and implementation. | To **convert** one interface to another.         |
| **Motivation**     | Used **upfront** in the design process to avoid a "class explosion". | Used **later** to make existing, incompatible classes work together. |
| **Relationship**   | The abstraction and implementation don't know about each other. | The adapter knows about both interfaces it's connecting. |

---

**Cliffhanger:** That's a wrap for Structural Patterns! 🥳 Manam classes and objects ni organize cheyadam, simplify cheyadam, and decouple cheyadam lo chala nerchukunnam. Kani, ee objects okarito okaru ela matladukuntayi? How do they communicate? How are responsibilities assigned among them? Ee prashnalaki samadhaname **Behavioral Patterns**. Get ready to choreograph your objects! Next up: The most important behavioral pattern for interviews - **The Strategy Pattern**! 🚀✨