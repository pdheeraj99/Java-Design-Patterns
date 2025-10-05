# Behavioral Patterns: State - The Behavior Changer! 🔄

Hello, state-masters! Template Method tho manam oka algorithm skeleton ni fix chesi, steps ni override cheyadam chusam. Ippudu manam chudaboye pattern, oka object యొక్క behavior, daani internal **state** batti completely maaripovadam gurinchi.

This is an **Interview Favorite** for state machine questions.

### The Problem: The Massive `switch` Statement

Imagine you are modeling a document workflow in a Content Management System. A `Document` can be in several states:
-   `Draft`
-   `Moderation`
-- `Published`

Ee `Document` object mida manam `publish()` lanti actions perform cheyali. Ee action behavior, document unna state mida depend avutundi.

```java
// Anti-pattern: Massive switch statement in the context class
public class Document {
    private String state = "Draft"; // can be "Moderation", "Published"

    public void publish() {
        switch (state) {
            case "Draft":
                System.out.println("Moving document to moderation...");
                this.state = "Moderation";
                break;
            case "Moderation":
                System.out.println("Publishing the document...");
                this.state = "Published";
                break;
            case "Published":
                System.out.println("Error: Document is already published.");
                break;
        }
    }
    // ... similar switch statements for other actions like approve(), reject(), etc.
}
```
Ee approach tho problems:
1.  **Violates OCP and SRP:** Kothaga `Archived` state add cheyalante, `Document` class loni anni `switch` statements ni modify cheyali.
2.  **Hard to Maintain:** Anni state logics anni okka chote undadam valla, code chala messy ga aipotundi.

Manaki oka solution kavali: prathi state ki సంబంధించిన behavior ni daani own class lo encapsulate cheyali. The main object (`Document`) tana current state ni batti, ee state classes ki work ni delegate cheyali. Ee solution ye **The State Pattern**.

> The State Pattern allows an object to alter its behavior when its internal state changes. The object will appear to change its class.

---

## The Core Idea: A Class for Every State

Ee pattern, Strategy pattern laage untundi, kani intent chala different. Prathi state ni oka separate class lo encapsulate chestam. Ee state classes anni oka common interface ni implement chestayi.

-   **Context:** The object that has a state (`Document`). It holds a reference to its current `State` object.
-   **State:** An interface that defines the methods representing the actions (`publish()`).
-   **Concrete State:** A class for each state in the system (`DraftState`, `ModerationState`, etc.). It implements the behavior for that state. Crucially, a concrete state is often responsible for **transitioning the Context to the next state**.

```mermaid
classDiagram
    class Context {
        -state: State
        +request()
        +changeState(state: State)
    }
    class State {
        <<interface>>
        +handle()
    }
    class ConcreteStateA {
        +handle()
    }
    class ConcreteStateB {
        +handle()
    }

    Context o-- State
    ConcreteStateA ..|> State
    ConcreteStateB ..|> State
    ConcreteStateA --> Context : can change state
    ConcreteStateB --> Context : can change state
```

### Let's Code our Document Workflow!

**Step 1: The State Interface**

```java
// DocumentState.java (State)
public interface DocumentState {
    void publish(Document document);
    void approve(Document document);
}
```

**Step 2: The Context Class**

```java
// Document.java (Context)
public class Document {
    // The context holds a reference to its current state
    private DocumentState currentState;

    public Document() {
        // The initial state is Draft
        this.currentState = new DraftState();
        System.out.println("Document created. Initial state: Draft");
    }

    // The context can change its own state
    public void changeState(DocumentState newState) {
        this.currentState = newState;
    }

    // The context delegates the actions to its state object
    public void publish() {
        currentState.publish(this);
    }

    public void approve() {
        currentState.approve(this);
    }
}
```

**Step 3: Concrete State Classes**

```java
// DraftState.java
public class DraftState implements DocumentState {
    @Override
    public void publish(Document document) {
        System.out.println("Moving document from Draft to Moderation...");
        document.changeState(new ModerationState()); // Transition to the next state
    }
    @Override
    public void approve(Document document) {
        System.out.println("Cannot approve a document in Draft state.");
    }
}

// ModerationState.java
public class ModerationState implements DocumentState {
    @Override
    public void publish(Document document) {
        System.out.println("Document is already under moderation. Needs approval first.");
    }
    @Override
    public void approve(Document document) {
        System.out.println("Approving the document. Moving to Published state...");
        document.changeState(new PublishedState()); // Transition to the next state
    }
}

// PublishedState.java
public class PublishedState implements DocumentState {
    @Override
    public void publish(Document document) {
        System.out.println("Error: Document is already published.");
    }
    @Override
    public void approve(Document document) {
        System.out.println("Error: A published document cannot be approved again.");
    }
}
```

**Step 4: The Client Code**

```java
// CmsClient.java
public class CmsClient {
    public static void main(String[] args) {
        Document doc = new Document();

        doc.approve(); // Output: Cannot approve in Draft state.

        doc.publish(); // Output: Moving to Moderation...

        doc.publish(); // Output: Already under moderation.

        doc.approve(); // Output: Approving and moving to Published...

        doc.publish(); // Output: Error: Already published.
    }
}
```
Chusara? `Document` object యొక్క behavior, adi unna state ni batti ela marutundo! The client doesn't need to know about the states at all.

### Interview Focus: State vs. Strategy (Crucial!)

| Aspect                  | State                                                               | Strategy                                               |
| ----------------------- | ------------------------------------------------------------------- | ------------------------------------------------------ |
| **Intent**              | To manage an object's behavior as its internal state changes.       | To provide a family of interchangeable algorithms.     |
| **Who Drives Change?**  | The **Context** or **Concrete States** themselves handle transitions. | The **Client** typically decides which strategy to use. |
| **State vs. Behavior**  | States represent the "what" (what state the object is in).          | Strategies represent the "how" (how a task is done). |
| **Object Lifecycle**    | Often manages the entire lifecycle of an object.                    | Usually applied to a specific task within an object. |

---

**Cliffhanger:** State pattern lo, oka object tana behavior ni state batti marchukuntundi. Kani, oka vela oka request ni handle cheyadaniki oka single object kaadu, oka **chain of objects** unte? For example, an employee submits an expense report. It must first be approved by their `Manager`. If the amount is large, it must then be approved by a `Director`. If it's even larger, it must go to a `VP`. How do we pass this request along a chain of potential handlers without the sender knowing who will ultimately handle it? 🤔 Ee problem ki solution ye **The Chain of Responsibility Pattern**. Ready to build a chain? 🔗✨