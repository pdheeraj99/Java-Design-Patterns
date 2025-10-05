# Behavioral Patterns: Strategy - The Algorithm Switcher! 🚀

Namaste, and welcome to the world of **Behavioral Patterns**! Ippativaraku manam objects ni create cheyadam (Creational) and organize cheyadam (Structural) chusam. Ippudu, ee objects madhya communication and responsibilities ni ela manage cheyalo nerchukundam.

As per our roadmap, this is a **Tier 1, HIGH INTERVIEW FREQUENCY** pattern. So, pay close attention!

### The Problem: When You Have Multiple Ways to Do One Thing

Imagine you're building a navigation app like Google Maps. User ki oka destination reach avvadaniki multiple routes undochu:
-   Route by **Car** (fastest)
-   Route by **Walking** (shortest)
-   Route by **Public Transport** (cheapest)

Ee routing logic ni `Navigator` class lo ela implement chestam? A naive approach would be using `if-else` statements.

```java
// Anti-pattern: Using if-else for algorithms
public class Navigator {
    public void calculateRoute(String destination, String mode) {
        if (mode.equals("car")) {
            System.out.println("Calculating fastest route for Car...");
            // ... complex logic for car route
        } else if (mode.equals("walking")) {
            System.out.println("Calculating shortest route for Walking...");
            // ... complex logic for walking route
        } else if (mode.equals("public_transport")) {
            System.out.println("Calculating cheapest route for Public Transport...");
            // ... complex logic for public transport
        }
    }
}
```
Ee approach lo problems:
1.  **Violates Open/Closed Principle:** Kothaga `Bicycle` mode add cheyalante, `Navigator` class ni modify cheyali.
2.  **Hard to Maintain:** The `Navigator` class becomes bloated with all the different algorithms.
3.  **Hard to Test:** Anni routing logics ni okesari test cheyadam kastam.

Manaki oka solution kavali, adi ee different algorithms (**strategies**) ni separate chesi, runtime lo easy ga switch cheyagalagali. Ee solution ye **The Strategy Pattern**.

> The Strategy Pattern defines a family of algorithms, encapsulates each one, and makes them interchangeable. Strategy lets the algorithm vary independently from clients that use it.

---

## The Core Idea: Encapsulate and Delegate

Strategy pattern lo, manam prathi algorithm ni oka separate class (a "strategy") lo encapsulate chestam. Ee strategy classes anni oka common interface ni implement chestayi.

The main class (the "Context", e.g., `Navigator`) will hold a reference to a strategy object. When the task needs to be performed, the context **delegates** the work to the strategy object it currently holds.

```mermaid
classDiagram
    class Context {
        -strategy: Strategy
        +setStrategy(strategy: Strategy)
        +executeStrategy()
    }
    class Strategy {
        <<interface>>
        +executeAlgorithm()
    }
    class ConcreteStrategyA {
        +executeAlgorithm()
    }
    class ConcreteStrategyB {
        +executeAlgorithm()
    }

    Context o-- Strategy
    ConcreteStrategyA ..|> Strategy
    ConcreteStrategyB ..|> Strategy
```

### Let's Code our Navigation App!

**Step 1: The Strategy Interface**

```java
// RouteStrategy.java (Strategy)
public interface RouteStrategy {
    void calculateRoute(String from, String to);
}
```

**Step 2: Concrete Strategy Classes**

```java
// CarStrategy.java (Concrete Strategy A)
public class CarStrategy implements RouteStrategy {
    @Override
    public void calculateRoute(String from, String to) {
        System.out.println("Calculating the FASTEST route for a Car from " + from + " to " + to);
    }
}

// WalkingStrategy.java (Concrete Strategy B)
public class WalkingStrategy implements RouteStrategy {
    @Override
    public void calculateRoute(String from, String to) {
        System.out.println("Calculating the SHORTEST route for Walking from " + from + " to " + to);
    }
}

// PublicTransportStrategy.java (Concrete Strategy C)
public class PublicTransportStrategy implements RouteStrategy {
    @Override
    public void calculateRoute(String from, String to) {
        System.out.println("Calculating the CHEAPEST route via Public Transport from " + from + " to " + to);
    }
}
```

**Step 3: The Context Class**

```java
// Navigator.java (Context)
public class Navigator {
    // The context HAS-A strategy
    private RouteStrategy strategy;

    // We can set the strategy at runtime
    public void setStrategy(RouteStrategy strategy) {
        this.strategy = strategy;
    }

    public void buildRoute(String from, String to) {
        if (strategy == null) {
            System.out.println("Please set a routing strategy first.");
            return;
        }
        // The context delegates the work to the current strategy object
        strategy.calculateRoute(from, to);
    }
}
```

**Step 4: The Client Code**

```java
// MapApp.java (Client)
public class MapApp {
    public static void main(String[] args) {
        Navigator navigator = new Navigator();

        // User wants to go by car
        System.out.println("User selects 'Car' mode...");
        navigator.setStrategy(new CarStrategy());
        navigator.buildRoute("Home", "Work");

        System.out.println("\n----------------------------------\n");

        // Now, user changes their mind and wants to walk
        System.out.println("User selects 'Walking' mode...");
        navigator.setStrategy(new WalkingStrategy());
        navigator.buildRoute("Home", "Work");
    }
}
```
Chusara? `Navigator` class ni modify cheyakunda, manam different behaviors ni runtime lo switch cheyagaligam. Kothaga `BicycleStrategy` add cheyalante, just oka kottha class create cheste chalu!

### Interview Focus: Strategy vs. State

Idi chala important question. Rendu patterns similar structure ni share chestayi, kani **intent** veru.

| Aspect             | Strategy                                     | State                                               |
| ------------------ | -------------------------------------------- | --------------------------------------------------- |
| **Intent**         | To make a family of **algorithms** interchangeable. | To allow an object to change its **behavior** when its internal state changes. |
| **Who drives the change?** | The **Client** decides which strategy to use. | The **Context** or the **State** object itself decides the next state. |
| **Analogy**        | Choosing a weapon in a game (sword, axe, bow). | A character's state (walking, running, swimming). |

---

**Cliffhanger:** Strategy pattern lo, client context ki "ee algorithm use chey" ani cheptundi. It's a "push" model. Kani, oka vela oka object (`StockPrice`) state marithe, daani mida depend ayyi unna chala objects (`Investor`s) ki automatically notification vellali anukondi? Ee "one-to-many" dependency and notification problem ni a pattern solve chestundi? 🤔 Get ready for another Tier 1 pattern: **The Observer Pattern**! 📡✨