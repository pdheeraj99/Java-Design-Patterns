# Creational Patterns: Abstract Factory - The Factory of Factories! 🏭🏭

Hello again! Factory Method tho manam object creation ni subclasses ki delegate cheyadam nerchukunnam. Adi okka type of object ni create cheyadaniki perfect.

But what if we need to create a **family of related objects**?

Imagine you are building a UI toolkit that needs to run on both Windows and macOS.
- On Windows, you need a `WindowsButton` and a `WindowsCheckbox`.
- On macOS, you need a `MacButton` and a `MacCheckbox`.

Ee `WindowsButton` and `WindowsCheckbox` anevi oka family. `MacButton` and `MacCheckbox` anevi inko family. Client code ki Windows lo unnamo Mac lo unnamo teliyakudadu, kani correct family of UI elements create avvali.

Ee situation lo manaki kavalsina pattern ye **Abstract Factory**.

> Abstract Factory provides an interface for creating families of related or dependent objects without specifying their concrete classes.

Simple ga cheppalante, idi **factoryలకే factory** (a factory of factories).

---

## The Core Idea: Create Families of Objects

Abstract Factory pattern lo, manam oka "super-factory" (`GUIFactory`) create chestam. Ee super-factory, vere factories ni create cheyadu, kani oka family of objects ni create cheyadaniki methods ni define chestundi.

### The Structure

```mermaid
classDiagram
    direction RL

    AbstractFactory <|-- ConcreteFactory1
    AbstractFactory <|-- ConcreteFactory2

    AbstractProductA <|.. ConcreteProductA1
    AbstractProductA <|.. ConcreteProductA2

    AbstractProductB <|.. ConcreteProductB1
    AbstractProductB <|.. ConcreteProductB2

    Client --> AbstractFactory
    Client --> AbstractProductA
    Client --> AbstractProductB

    AbstractFactory ..> AbstractProductA
    AbstractFactory ..> AbstractProductB

    ConcreteFactory1 ..> ConcreteProductA1
    ConcreteFactory1 ..> ConcreteProductB1

    ConcreteFactory2 ..> ConcreteProductA2
    ConcreteFactory2 ..> ConcreteProductB2

    class AbstractFactory {
        <<interface>>
        +createProductA(): AbstractProductA
        +createProductB(): AbstractProductB
    }
    class ConcreteFactory1 {
        +createProductA(): AbstractProductA
        +createProductB(): AbstractProductB
    }
    class ConcreteFactory2 {
        +createProductA(): AbstractProductA
        +createProductB(): AbstractProductB
    }

    class AbstractProductA {
        <<interface>>
        +usefulFunctionA()
    }
    class ConcreteProductA1 {
        +usefulFunctionA()
    }
    class ConcreteProductA2 {
        +usefulFunctionA()
    }

    class AbstractProductB {
        <<interface>>
        +usefulFunctionB()
    }
    class ConcreteProductB1 {
        +usefulFunctionB()
    }
    class ConcreteProductB2 {
        +usefulFunctionB()
    }

    class Client {
        -factory: AbstractFactory
    }
```

Ee structure ni mana UI example ki map cheddam:
-   **AbstractFactory**: `GUIFactory`
-   **ConcreteFactory**: `WindowsFactory`, `MacFactory`
-   **AbstractProductA**: `Button`
-   **AbstractProductB**: `Checkbox`
-   **ConcreteProduct**: `WindowsButton`, `MacButton`, `WindowsCheckbox`, `MacCheckbox`

### Let's Code it!

**Step 1: Define Abstract Products (Interfaces)**

```java
// Button.java (Abstract Product A)
public interface Button {
    void paint();
}

// Checkbox.java (Abstract Product B)
public interface Checkbox {
    void paint();
}
```

**Step 2: Create Concrete Products**

```java
// WindowsButton.java
public class WindowsButton implements Button {
    public void paint() {
        System.out.println("Rendering a button in Windows style.");
    }
}

// MacButton.java
public class MacButton implements Button {
    public void paint() {
        System.out.println("Rendering a button in macOS style.");
    }
}

// WindowsCheckbox.java
public class WindowsCheckbox implements Checkbox {
    public void paint() {
        System.out.println("Rendering a checkbox in Windows style.");
    }
}

// MacCheckbox.java
public class MacCheckbox implements Checkbox {
    public void paint() {
        System.out.println("Rendering a checkbox in macOS style.");
    }
}
```

**Step 3: Define the Abstract Factory Interface**

```java
// GUIFactory.java (Abstract Factory)
public interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}
```

**Step 4: Create Concrete Factories**

Prathi OS ki oka concrete factory create chestam.

```java
// WindowsFactory.java (Concrete Factory 1)
public class WindowsFactory implements GUIFactory {
    @Override
    public Button createButton() {
        return new WindowsButton();
    }

    @Override
    public Checkbox createCheckbox() {
        return new WindowsCheckbox();
    }
}

// MacFactory.java (Concrete Factory 2)
public class MacFactory implements GUIFactory {
    @Override
    public Button createButton() {
        return new MacButton();
    }

    @Override
    public Checkbox createCheckbox() {
        return new MacCheckbox();
    }
}
```

**Step 5: The Client Code**

Client code ki kevalam `GUIFactory` and `Button`/`Checkbox` interfaces gurinchi matrame telusu. Concrete classes gurinchi em teliyadu.

```java
// Application.java (Client)
public class Application {
    private Button button;
    private Checkbox checkbox;

    public Application(GUIFactory factory) {
        // The client doesn't know or care which factory it gets.
        // It just knows that the factory can create a family of products.
        button = factory.createButton();
        checkbox = factory.createCheckbox();
    }

    public void paintUI() {
        button.paint();
        checkbox.paint();
    }

    public static void main(String[] args) {
        // Detect the current OS (for example)
        String os = "windows"; // or "mac"
        GUIFactory factory;

        if (os.equalsIgnoreCase("windows")) {
            factory = new WindowsFactory();
        } else {
            factory = new MacFactory();
        }

        // Create the application with the correct factory
        Application app = new Application(factory);
        app.paintUI();
    }
}
```

Output for `os = "windows"`:
```
Rendering a button in Windows style.
Rendering a checkbox in Windows style.
```

Output for `os = "mac"`:
```
Rendering a button in macOS style.
Rendering a checkbox in macOS style.
```

Chusara? Client code (`Application`) change avvaledu, kani manam different families of objects create cheyagaligam.

---

## Interview Focus: Factory Method vs. Abstract Factory

Idi chala common interview question.

| Feature              | Factory Method                                       | Abstract Factory                                      |
| -------------------- | ---------------------------------------------------- | ----------------------------------------------------- |
| **Purpose**          | Creates a **single product**.                        | Creates a **family of related products**.             |
| **Implementation**   | Relies on **inheritance**. Subclasses implement it.  | Relies on **composition**. Client gets a factory obj. |
| **Hierarchy**        | Involves a class hierarchy of creators.              | Involves class hierarchies for both products & factories. |
| **Analogy**          | A single machine in a factory (e.g., a car chassis maker). | A complete factory that produces all parts for a car. |

---

**Cliffhanger:** Manam ippudu objects ni create cheyadam lo chala control techukunnam. Single objects (Singleton), single type of objects (Factory Method), and families of objects (Abstract Factory). Kani, oka object create cheyadanike chala parameters unte? For example, oka `User` object ki 10 optional fields unte? `new User("name", "email", null, null, "city", null, ...)` lanti constructor chala ugly ga untundi kada? Ee "Telescoping Constructor" problem ni solve cheyadaniki manam next chudaboye pattern ye... **The Builder Pattern**! 👷‍♂️🛠️ Ready to build some complex objects cleanly? Let's go!