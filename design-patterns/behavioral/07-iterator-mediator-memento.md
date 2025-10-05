# Behavioral Patterns: The "Other" Important Trio 🧑‍🤝‍🧑

Hello folks! Manam ippativaraku chala high-frequency behavioral patterns chusam. Ippudu, Day 7 lo unnaట్టుగా, konni less common kani chala important patterns ni quick ga cover cheddam: **Iterator, Mediator, and Memento**.

---

## 1. Iterator Pattern - The Traverser 🚶‍♂️

Ee pattern manam andaram teliyakundane roju vaadutuntam!

### The Problem
Oka collection of objects (like a `List` or a custom data structure) undi anukondi. Client code aa collection loni prathi element ni access cheyali (`traverse`). Kani, manam client code ki aa collection యొక్క internal structure (adi `ArrayList` aa, `LinkedList` aa, or a custom tree aa) ni expose cheyakudadu.

> The Iterator Pattern provides a way to access the elements of an aggregate object sequentially without exposing its underlying representation.

### The Core Idea
Collection object (`Aggregate`) oka `Iterator` object ni create chese responsibility teeskuntundi. Ee `Iterator` object, `hasNext()` and `next()` lanti methods ni expose chestundi, collection loni elements ni traverse cheyadaniki.

Java lo `for-each` loop vaadinappudalla, behind the scenes, compiler `Iterator` pattern ne vaadutundi.
`for (String name : namesList) { ... }`

```mermaid
classDiagram
    Aggregate <|-- ConcreteAggregate
    Iterator <|.. ConcreteIterator
    Aggregate ..> Iterator : creates
    Client --> Aggregate
    Client --> Iterator

    class Aggregate {
        <<interface>>
        +createIterator(): Iterator
    }
    class ConcreteAggregate {
        +createIterator(): Iterator
    }
    class Iterator {
        <<interface>>
        +hasNext(): boolean
        +next(): Object
    }
    class ConcreteIterator {
        -collection
        -position
        +hasNext(): boolean
        +next(): Object
    }
    class Client
```

Since it's so common in Java's standard library, manam deeni mida ekkuva time spend cheyakkarledu. Just remember: its main goal is to **decouple the traversal algorithm from the collection's data structure**.

---

## 2. Mediator Pattern - The Traffic Controller 🚦

### The Problem
Oka system lo chala objects unnayi, and avi okarito okaru direct ga matladukuntunnayi (`many-to-many` communication). For example, oka GUI lo, oka `Button` click cheste, `TextBox` update avvali, `ListBox` clear avvali, `Label` marali. Ee `Button` object ki migatha anni objects gurinchi teliyali. Idi "spaghetti code" ki daari teestundi, chala tight coupling create chestundi.

> The Mediator Pattern defines an object that encapsulates how a set of objects interact. Mediator promotes loose coupling by keeping objects from referring to each other explicitly, and it lets you vary their interaction independently.

### The Core Idea
Objects okarito okaru direct ga matladukovadam బదులుగా, anni communications oka central **Mediator** object dwara jarugutayi. The objects (called **Colleagues**) ki kevalam Mediator gurinchi matrame telusu.

```mermaid
classDiagram
    Mediator <|.. ConcreteMediator
    Colleague <|-- ConcreteColleague
    Mediator o-- "many" Colleague

    class Mediator{
        <<interface>>
        +sendMessage(message, colleague)
    }
    class ConcreteMediator{
        -colleagues: List~Colleague~
        +sendMessage(message, colleague)
    }
    class Colleague{
        #mediator: Mediator
        +send(message)
        +receive(message)
    }
    class ConcreteColleague{
        +send(message)
        +receive(message)
    }
```

**Example: Chat Room**
-   **Mediator**: `ChatRoom`
-   **Colleagues**: `User` objects
-   A `User` sends a message to the `ChatRoom`. The `ChatRoom` then broadcasts that message to all other `User`s. The users don't know about each other.

### When to Use?
-   A set of objects communicate in complex but well-defined ways.
-   Reusing an object is difficult because it refers to and communicates with many other objects.
-   You want to centralize complex communication logic.

---

## 3. Memento Pattern - The Time Machine ⏰

### The Problem
Oka object (`Editor`) యొక్క internal state ni save chesi, tarvata restore cheyali anukuntunnam (like a game save or editor undo). Kani, ee process lo, manam aa object యొక్క encapsulation ni break cheyakudadu. Ante, vere objects (`History`) ki `Editor` యొక్క private fields ni direct ga access ivvakudadu.

> The Memento Pattern, without violating encapsulation, captures and externalizes an object's internal state so that the object can be restored to this state later.

### The Core Idea
Ee pattern lo 3 actors untayi:
1.  **Originator:** The object whose state we want to save (`Editor`). Idi oka `Memento` object ni create chesi, restore chesukogaladu.
2.  **Memento:** A simple object that stores the state of the Originator. It has a very restricted interface to prevent other objects from messing with the state.
3.  **Caretaker:** The object that holds onto the Memento (`History`). It doesn't know what's inside the Memento; it just keeps it safe.

```mermaid
classDiagram
    Originator o-- Memento
    Caretaker o-- Memento

    class Originator {
        -state
        +setState(state)
        +saveStateToMemento(): Memento
        +getStateFromMemento(memento: Memento)
    }
    class Memento {
        -state
        +Memento(state)
        +getState()
    }
    class Caretaker {
        -mementoList: List~Memento~
        +add(memento: Memento)
        +get(index: int): Memento
    }
```
**Example: Text Editor Undo**
1.  The `Editor` (Originator) has some text.
2.  When the user types something, the `Editor` creates a `Memento` object containing the current text.
3.  The `Editor` gives this `Memento` to the `History` (Caretaker).
4.  When the user hits "Undo", the `History` gives the last `Memento` back to the `Editor`.
5.  The `Editor` uses the state from the `Memento` to restore its previous text.

### When to Use?
-   You need to provide an undo/redo or snapshot/rollback feature.
-   You must save an object's state without exposing its implementation details.

---

**Cliffhanger:** Phew! That's a lot of patterns. We've covered the most important ones. There are a couple more, like **Visitor** and **Interpreter**, which are quite rare in interviews but good to know they exist. Visitor helps add new operations to existing class structures without modifying them, and Interpreter is used for building language parsers.

But now, the real test begins! How do we apply all this knowledge in an interview? How do we recognize which pattern to use? Get ready for **Day 8: Interview-Focused Practice**! We'll tackle common questions and implementation challenges. 🔥💼✨