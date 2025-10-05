# Behavioral Patterns: Observer - The Broadcaster! 📡

Hello again! Strategy pattern tho manam algorithms ni runtime lo switch cheyadam chusam. Adi client "push" chese model. Ippudu manam inko chala important pattern chuddam, adi "publish-subscribe" model lo pani chestundi: **The Observer Pattern**.

Idi kuda **Tier 1, HIGH INTERVIEW FREQUENCY** pattern.

### The Problem: Keeping Everyone in Sync

Imagine you are building a stock market application.
-   There is a `Stock` object whose price changes frequently.
-   There are multiple `Investor` objects who are interested in this stock.
-   When the stock's price changes, **all interested investors** should be notified immediately.

How would you design this?
-   The `Stock` object could keep a list of `Investor` objects and call their methods directly. Kani, idi `Stock` class ni `Investor` class tho **tightly coupled** ga chestundi. `Stock` ki `Investor` gurinchi teliyakudadu.
-   The `Investor` objects could continuously check the `Stock`'s price (`polling`). Idi chala inefficient and resource-intensive.

Manaki oka solution kavali: oka object (`Stock`) state marithe, daani mida depend ayyi unna anni objects (`Investor`s) ki automatically, loosely coupled ga notification vellali. Ee "one-to-many" dependency problem ki solution ye **The Observer Pattern**.

> The Observer Pattern defines a one-to-many dependency between objects so that when one object changes state, all its dependents are notified and updated automatically.

---

## The Core Idea: Publish and Subscribe

Ee pattern lo rendu main roles untayi:
1.  **Subject (or Observable):** The object that is being watched. Idi tana observers list ni maintain chestundi. State maragane, `notify()` method call chesi, andari observers ki update pampistundi.
2.  **Observer:** The object that is watching the subject. Idi `update()` lanti method ni expose chestundi, subject daani call chesi state changes gurinchi inform chestundi.

```mermaid
classDiagram
    class Subject {
        <<interface>>
        +registerObserver(o: Observer)
        +removeObserver(o: Observer)
        +notifyObservers()
    }
    class Observer {
        <<interface>>
        +update(data)
    }
    class ConcreteSubject {
        -observers: List~Observer~
        -state: Data
        +getState(): Data
        +setState(state: Data)
    }
    class ConcreteObserver {
        -subject: Subject
        -observerState: Data
        +update(data)
    }

    ConcreteSubject --|> Subject
    ConcreteObserver --|> Observer
    ConcreteSubject o-- "many" Observer : maintains
    Client --> ConcreteSubject
    Client --> ConcreteObserver
```

### Let's Code our Stock Market!

**Step 1: The Subject Interface**

```java
// Subject.java
public interface Subject {
    void registerObserver(Observer observer);
    void removeObserver(Observer observer);
    void notifyObservers();
}
```

**Step 2: The Observer Interface**

```java
// Observer.java
public interface Observer {
    void update(String stockName, double newPrice);
}
```

**Step 3: The Concrete Subject**

```java
import java.util.ArrayList;
import java.util.List;

// StockMarket.java (Concrete Subject)
public class StockMarket implements Subject {
    private final List<Observer> observers = new ArrayList<>();
    private final String stockName;
    private double price;

    public StockMarket(String stockName, double initialPrice) {
        this.stockName = stockName;
        this.price = initialPrice;
    }

    @Override
    public void registerObserver(Observer observer) {
        observers.add(observer);
    }

    @Override
    public void removeObserver(Observer observer) {
        observers.remove(observer);
    }

    @Override
    public void notifyObservers() {
        System.out.println("Notifying all " + observers.size() + " observers about the price change...");
        for (Observer observer : observers) {
            observer.update(stockName, this.price);
        }
    }

    // This is the method that triggers the notification
    public void setPrice(double newPrice) {
        this.price = newPrice;
        System.out.println("\nStock '" + stockName + "' price changed to: " + newPrice);
        notifyObservers();
    }
}
```

**Step 4: The Concrete Observer**

```java
// Investor.java (Concrete Observer)
public class Investor implements Observer {
    private final String name;

    public Investor(String name) {
        this.name = name;
    }

    @Override
    public void update(String stockName, double newPrice) {
        System.out.println("Hey " + name + "! >> Notification: Stock '" + stockName + "' is now $" + newPrice);
    }
}
```

**Step 5: The Client Code**

```java
// TradingApp.java (Client)
public class TradingApp {
    public static void main(String[] args) {
        // Create the subject (the stock)
        StockMarket googleStock = new StockMarket("GOOGL", 2800.00);

        // Create observers (investors)
        Observer investor1 = new Investor("Jules");
        Observer investor2 = new Investor("Agent Smith");
        Observer investor3 = new Investor("Neo");

        // Register observers to the subject
        googleStock.registerObserver(investor1);
        googleStock.registerObserver(investor2);
        googleStock.registerObserver(investor3);

        // Now, the stock price changes. This should notify all registered investors.
        googleStock.setPrice(2850.50);

        // One investor decides to unsubscribe
        System.out.println("\n'Agent Smith' is selling his stock and unsubscribing...");
        googleStock.removeObserver(investor2);

        // The price changes again. Only the remaining investors should be notified.
        googleStock.setPrice(2790.75);
    }
}
```

### Interview Focus: `java.util.Observer`

Java lo `java.util.Observer` (interface) and `java.util.Observable` (class) anevi built-in ga undevi. Kani, avi ippudu **deprecated**. Enduku?
-   `Observable` anedi **class**, not an interface. So, manam `StockMarket` class ni `Observable` nunchi extend cheyali. Idi manaki vere class nunchi extend chese flexibility ni teesestundi.
-   `setChanged()` method anedi `protected`. So, composition use cheyadam kastam.
-   Modern libraries (like RxJava, Project Reactor) and simple custom implementations (like manam chesindi) chala more flexible and powerful.

---

**Cliffhanger:** Observer pattern lo, subject state maragane observers "react" avtunnaru. It's an event-based communication. Kani, oka vela manam oka **action** or **request** ni oka object laaga wrap cheyali anukondi? Ala wrap cheste, manam aa action ni client nunchi receiver ki decouple cheyochu, daanni queue lo pettachu, log cheyochu, and even **undo** cheyochu! Ee powerful idea venaka unna pattern ye **The Command Pattern**. Ready to command your objects? 🎖️✨