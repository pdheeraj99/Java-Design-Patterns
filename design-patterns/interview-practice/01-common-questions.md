# Day 8: Interview-Focused Practice 💼🔥

Welcome to Day 8! Ippativaraku manam theory and individual implementations chusam. Ippudu, asaluaina test modalu. Interviews lo design patterns ni ela adugutaro, manam ela answer cheyalo practice cheddam.

Ee session ni 3 parts ga divide cheddam, just like the roadmap.

---

## Part 1: Comparison Questions 🤔 vs. 🤔

Ee questions mee conceptual clarity ni test chestayi.

### Q1: Factory vs. Abstract Factory - When to use which?
-   **Answer:** "Rendu kuda object creation gurinchi matladutayi, kani scale veru.
    -   **Factory Method** ni manam **oka single object** create cheyadaniki vaadutam, creation logic ni subclasses ki delegate chesi. Idi inheritance mida base ayyi untundi. For example, `PaymentProcessor` ane abstract class lo `createPaymentGateway()` ane factory method undochu.
    -   **Abstract Factory** ni manam **oka family of related objects** create cheyadaniki vaadutam, client ki concrete classes teliyakunda. Idi composition mida base ayyi untundi. For example, `GUIFactory` ane interface `createButton()` and `createCheckbox()` lanti methods ni expose chestundi. `WindowsFactory` and `MacFactory` ee family ni create chestayi."

### Q2: Strategy vs. State - What's the difference?
-   **Answer:** "Ee rendu patterns similar structure ni (Context, Interface, Concrete classes) share chesina, vaati **intent** completely different.
    -   **Strategy Pattern** is about encapsulating a family of **algorithms** and making them interchangeable. The **client** usually decides which algorithm (Strategy) to use. For example, choosing between `CarStrategy` or `WalkingStrategy`. It answers the question of **'how'** a task is done.
    -   **State Pattern** is about allowing an object to change its **behavior** when its internal state changes. The change is driven internally, either by the **context** or the **state objects** themselves. For example, a `Document` object behaves differently in `DraftState` vs. `PublishedState`. It answers the question of **'what'** state an object is in."

### Q3: Decorator vs. Proxy - Explain with examples.
-   **Answer:** "Rendu kuda 'wrapper' patterns, kani purpose veru.
    -   **Decorator** focus chesedi **adding new responsibilities** or behaviors to an object dynamically. The client is usually aware that it's decorating an object. Classic example: `new BufferedReader(new FileReader("file.txt"))`. Ikkada, `BufferedReader` anedi `FileReader` ki buffering functionality ni 'add' chestondi.
    -   **Proxy** focus chesedi **controlling access** to an object. The client often doesn't know it's talking to a proxy. Example: A **Virtual Proxy** for lazy loading a large image. The client just calls `image.display()`, kani lopalina proxy asalu image ni avasaram ayinappude load chestundi."

### Q4: Adapter vs. Facade - How do they differ?
-   **Answer:** "Renditini chala mandi confuse avtaru, kani vaati intent chala clear.
    -   **Adapter** యొక్క main goal **translation**. You have two existing interfaces that are incompatible, and you want to make them work together. It's like a power plug adapter that connects an Indian plug to a US socket. Its purpose is to **make things work together**.
    -   **Facade** యొక్క main goal **simplification**. You have a complex subsystem with many moving parts, and you want to provide a simple, unified entry point for the client. It's like the 'Start' button on a microwave, which hides all the internal complexity. Its purpose is to **make things easier to use**."

---

## Part 2: Pattern Recognition Questions 🕵️‍♂️

Ee questions mee practical knowledge ni test chestayi.

### Q1: "Identify the pattern used in `java.io` streams like `new BufferedInputStream(new FileInputStream(...))`."
-   **Answer:** "This is a classic example of the **Decorator Pattern**. The core object is the `FileInputStream` (the Concrete Component), which reads bytes from a file. The `BufferedInputStream` (the Decorator) 'wraps' the `FileInputStream` and adds new functionality—buffering—without changing the core reading behavior. Both classes share the common `InputStream` (Component) interface, so they can be used interchangeably."

### Q2: "What pattern does Spring's `BeanFactory` or `ApplicationContext` represent?"
-   **Answer:** "Spring's `BeanFactory` is a prime example of the **Factory Pattern**, specifically a highly advanced version of it. It's responsible for creating and managing the lifecycle of beans (objects) in a Spring application. You ask the factory for a bean (`context.getBean("myService")`), and it gives you back the object, hiding all the complex creation and configuration logic. It also often incorporates the **Singleton** pattern, as beans are singletons by default."

### Q3: "Explain the pattern in `Collections.unmodifiableList()`."
-   **Answer:** "This uses a combination of the **Decorator** and **Proxy** patterns.
    -   It's like a **Decorator** because it wraps an existing `List` and adds a new behavior: immutability.
    -   It's also like a **Protection Proxy** because it controls access to the list's modification methods (like `add()`, `remove()`). If you try to call them, it throws an `UnsupportedOperationException`, effectively protecting the underlying list from changes."

---

## Part 3: Implementation Questions ✍️

Ee questions lo, meeru high-level design chesi, ఏ patterns vaadutaro cheppali.

### Q1: "Design a parking lot system."
-   **Answer:** "Sure. I would use a combination of patterns:
    -   **Singleton:** For the `ParkingLot` class itself, because there should be only one instance of the parking lot in the system.
    -   **Factory:** To create different types of `Vehicle` objects (`Car`, `Truck`, `Motorcycle`). A `VehicleFactory` can handle the instantiation.
    -   **Strategy:** To handle different parking fee calculation strategies. We could have an `HourlyPricingStrategy`, `DailyPricingStrategy`, etc. The `Ticket` object would have a reference to a pricing strategy.
    -   **State:** The `ParkingSpot` can have different states like `Available`, `Occupied`, `Reserved`, managed by the State pattern."

### Q2: "Design a document editor with undo/redo."
-   **Answer:** "This is a perfect use case for the **Command** and **Memento** patterns.
    -   **Command Pattern:** Every user action (typing, deleting, formatting) would be encapsulated as a `Command` object (e.g., `TypeCommand`, `DeleteCommand`). These commands would be executed through an `Invoker`.
    -   To support undo, each command would have an `undo()` method. I'd use two stacks in my editor: an `undoStack` and a `redoStack`. When a command is executed, it's pushed onto the `undoStack`. When the user clicks 'Undo', we pop from the `undoStack`, call its `undo()` method, and push it onto the `redoStack`.
    -   **Memento Pattern:** For more complex operations like saving the entire document state, I'd use the Memento pattern. The `Editor` (Originator) can create a `EditorState` (Memento) object, which the `History` (Caretaker) can store. This is useful for 'Save' or 'Version History' features."

---

**Next Up:** Manam ee individual questions ni దాటి, complete system design problems ni chuddam. How do we combine multiple patterns to design a full-fledged application like an E-commerce checkout system? Let's find out! 🚀