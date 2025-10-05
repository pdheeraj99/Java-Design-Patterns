# Behavioral Patterns: Chain of Responsibility - The Assembly Line! 🔗

Hey there! State pattern tho manam object behavior ni daani internal state batti ela marchalo chusam. Ippudu manam inko interesting problem ni chuddam: oka request ni evaru handle chestaro teliyakapovadam.

### The Problem: Who Should Handle This?

Imagine an expense approval system in a company.
-   An employee submits an expense report.
-   If the amount is <= $500, their direct `Manager` can approve it.
-   If the amount is > $500 and <= $5000, a `Director` must approve it.
-   If the amount is > $5000, a `VicePresident` must approve it.

The employee (the client) just submits the report. They shouldn't have to know: "Oh, this is a $6000 report, so I need to send it to the VP." The system should figure that out automatically.

Manam ee logic ni oka single class lo `if/else` tho rayakudadu. It would be tightly coupled and hard to maintain.

Manaki oka solution kavali: oka request ni oka **chain of potential handlers** ki pampali. Prathi handler, daaniki a request ni handle chese capacity unte chestundi, lekapote, adi aa request ni chain lo unna **next handler** ki pass chestundi. Ee solution ye **The Chain of Responsibility Pattern**.

> The Chain of Responsibility Pattern avoids coupling the sender of a request to its receiver by giving more than one object a chance to handle the request. Chain the receiving objects and pass the request along the chain until an object handles it.

---

## The Core Idea: Pass It On!

Ee pattern lo, manam handler objects ni oka chain laaga link chestam.
-   **Handler:** An interface or abstract class that defines the method to process the request (`handleRequest()`) and holds a reference to the next handler in the chain.
-   **Concrete Handler:** Implements the handler interface. It decides if it can handle the request. If yes, it does, and the chain stops. If not, it passes the request to the `next` handler.
-   **Client:** Creates the chain of handlers and sends the request to the **first handler** in the chain.

```mermaid
classDiagram
    class Client
    class Request
    class Handler {
        <<abstract>>
        #nextHandler: Handler
        +setNext(handler: Handler)
        +handleRequest(request: Request)
    }
    class ConcreteHandlerA {
        +handleRequest(request: Request)
    }
    class ConcreteHandlerB {
        +handleRequest(request: Request)
    }

    Client --> Handler
    Handler <|-- ConcreteHandlerA
    Handler <|-- ConcreteHandlerB
    Handler o-- Handler : nextHandler
```

### Let's Code our Expense Approval Workflow!

**Step 1: The Request Class**

```java
// ExpenseReport.java
public class ExpenseReport {
    private final double amount;
    public ExpenseReport(double amount) { this.amount = amount; }
    public double getAmount() { return amount; }
}
```

**Step 2: The Handler (Abstract Class)**

```java
// Approver.java (Handler)
public abstract class Approver {
    protected Approver nextApprover;

    public void setNext(Approver nextApprover) {
        this.nextApprover = nextApprover;
    }

    // The method to be implemented by concrete handlers
    public abstract void processRequest(ExpenseReport report);
}
```

**Step 3: Concrete Handlers**

```java
// Manager.java (Concrete Handler A)
public class Manager extends Approver {
    private static final double APPROVAL_LIMIT = 500.0;

    @Override
    public void processRequest(ExpenseReport report) {
        if (report.getAmount() <= APPROVAL_LIMIT) {
            System.out.println("Manager: Approved expense report of $" + report.getAmount());
        } else if (nextApprover != null) {
            System.out.println("Manager: Cannot approve. Passing to next approver...");
            nextApprover.processRequest(report);
        }
    }
}

// Director.java (Concrete Handler B)
public class Director extends Approver {
    private static final double APPROVAL_LIMIT = 5000.0;

    @Override
    public void processRequest(ExpenseReport report) {
        if (report.getAmount() <= APPROVAL_LIMIT) {
            System.out.println("Director: Approved expense report of $" + report.getAmount());
        } else if (nextApprover != null) {
            System.out.println("Director: Cannot approve. Passing to next approver...");
            nextApprover.processRequest(report);
        }
    }
}

// VicePresident.java (Concrete Handler C)
public class VicePresident extends Approver {
    @Override
    public void processRequest(ExpenseReport report) {
        // The VP can approve any amount
        System.out.println("Vice President: Approved expense report of $" + report.getAmount());
    }
}
```

**Step 4: The Client Code**

```java
// ExpenseClient.java
public class ExpenseClient {
    public static void main(String[] args) {
        // 1. Create the handlers
        Approver manager = new Manager();
        Approver director = new Director();
        Approver vp = new VicePresident();

        // 2. Build the chain of responsibility
        manager.setNext(director);
        director.setNext(vp);

        // 3. Client sends requests to the START of the chain
        System.out.println("Submitting expense for $300...");
        manager.processRequest(new ExpenseReport(300)); // Handled by Manager

        System.out.println("\nSubmitting expense for $2500...");
        manager.processRequest(new ExpenseReport(2500)); // Passed to Director

        System.out.println("\nSubmitting expense for $10000...");
        manager.processRequest(new ExpenseReport(10000)); // Passed to VP
    }
}
```

### Real-world Example: Servlet Filters

Java web applications lo `javax.servlet.Filter` anedi a perfect example. Oka HTTP request server ki velle mundu, adi oka chain of filters dwara veltundi.
-   `AuthenticationFilter`: User login ayyara leda check chestundi.
-   `LoggingFilter`: Request details ni log chestundi.
-   `CompressionFilter`: Response ni compress chestundi.
Prathi filter tana pani chesi, `chain.doFilter(request, response)` call chesi, request ni next filter ki pass chestundi.

---

**Cliffhanger:** Chain of Responsibility lo, request oka linear path lo travel chestundi. Kani, oka vela manam chala objects ni okarito okaru communicate cheyinchali anukondi? For example, oka chat room lo `User1` `User2` ki message pampali, `User3` andhariki message pampali. Prathi `User` object ki migatha anni `User` objects gurinchi teliste, adi "spaghetti code" laaga aipotundi. How can we introduce a central **middleman** to manage this complex, many-to-many communication? 🤔 Ee problem ki solution ye **The Mediator Pattern**. Ready to meet the traffic controller? 🚦✨