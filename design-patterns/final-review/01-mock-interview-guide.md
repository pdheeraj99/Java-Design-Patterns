# Day 10: Mock Interviews & Final Review 🎓

Congratulations on making it to the final day! Ee roju manam ippativaraku nerchukunna daanini test chesi, interview ki fully confident ga prepare avudam.

---

## Morning: Speed Recognition Drill (2 hours) ⚡

**Goal:** Look at a code snippet and identify the pattern within 30 seconds. Explain "why" in 1 minute.

**How to Practice:**
1.  Go to websites like Refactoring.Guru or SourceMaking.
2.  Find their code examples for different patterns.
3.  Cover the name of the pattern. Read the code and the problem it's solving.
4.  Time yourself. Can you name the pattern? Can you explain the key components (e.g., "This is the Context, this is the Strategy interface, and these are the Concrete Strategies")?

**Example Drill Snippets:**

-   **Snippet 1:** A class with a private constructor and a static `getInstance()` method.
    -   **Answer:** Singleton. Why? It ensures only one instance can be created.
-   **Snippet 2:** An abstract `Report` class with a `generate()` method that calls other abstract methods like `gatherData()` and `formatReport()`.
    -   **Answer:** Template Method. Why? It defines a fixed algorithm skeleton (`generate`) and lets subclasses fill in the specific steps.
-   **Snippet 3:** A `NotificationService` that takes a `MessageSender` in its constructor and calls `sender.send()`. You have `EmailSender` and `SMSSender` classes.
    -   **Answer:** Strategy. Why? It's encapsulating different sending algorithms (`Email`, `SMS`) and the `NotificationService` (Context) is configured with one of them.
-   **Snippet 4:** A `User` class that takes a `UserBuilder` in its constructor. The `UserBuilder` has methods like `withAddress()` and `withPhone()` that return `this`.
    -   **Answer:** Builder. Why? It's constructing a complex object step-by-step, solving the telescoping constructor problem.

---

## Afternoon: Mock Interview (4 hours) 🎙️

Find a friend or a colleague to act as your interviewer. If not, you can practice by yourself, speaking your answers out loud. Structure it like a real interview.

### Round 1: Pattern Knowledge (1 hour)

Interviewer should ask rapid-fire questions.
-   "Define the Proxy pattern."
-   "Explain the main difference between Adapter and Bridge."
-   "Give me a real-world example of the Observer pattern, other than stocks." (e.g., UI event listeners, spreadsheet cell updates)
-   "When would you NOT use a Singleton? What are its disadvantages?" (Answer: Hard to test, violates SRP, can be an anti-pattern in multi-threaded apps if not implemented carefully).
-   "Compare and contrast Template Method and Strategy."

### Round 2: Live Coding (1.5 hours)

Interviewer gives a problem that requires implementing a pattern from scratch.

**Example Task 1: "Implement a Caching Layer"**
-   **Problem:** You have an expensive `DatabaseFetcher` class with a `fetch(id)` method. Implement a caching layer for it.
-   **Pattern:** **Proxy Pattern** (Caching Proxy).
-   **Steps:**
    1.  Create a common `DataFetcher` interface.
    2.  Make `DatabaseFetcher` implement it (Real Subject).
    3.  Create a `CachingFetcherProxy` that also implements the interface. It should have a `Map` for the cache.
    4.  In the proxy's `fetch()` method, first check the map. If the data is there, return it. If not, call the real fetcher, store the result in the map, and then return it.

**Example Task 2: "Build a Notification System"**
-   **Problem:** Create a system that can send a notification via different channels (Email, SMS). The user should be able to choose the channel at runtime.
-   **Pattern:** **Strategy Pattern**.
-   **Steps:**
    1.  Create a `NotificationSender` interface (Strategy).
    2.  Create `EmailSender` and `SMSSender` concrete strategies.
    3.  Create a `NotificationService` class (Context) that has a `setSender()` method and a `sendNotification()` method which delegates the work to the current strategy.

### Round 3: System Design (1.5 hours)

Interviewer gives a high-level design problem.

**Problem:** "Design a workflow engine for a travel booking website. The workflow involves processing payment, booking a flight, booking a hotel, and sending a confirmation email. If any step fails, the entire transaction should be rolled back."

**Patterns to use:**
-   **Facade:** To provide a simple `bookTravel()` interface to the client, hiding the complexity of the flight, hotel, and payment subsystems.
-   **Chain of Responsibility:** The booking process can be a chain. `PaymentHandler` -> `FlightHandler` -> `HotelHandler` -> `NotificationHandler`. Each handler processes its part and passes the request to the next.
-   **Command:** Each step (`BookFlightCommand`, `ProcessPaymentCommand`) can be a command object. This is especially useful for the rollback requirement. Each command would have an `execute()` and `undo()` method. If a step fails, you can go back through the executed commands and call `undo()` on each one to implement a transaction-like rollback.
-   **Observer:** After the final confirmation, an `OrderPlaced` event can be fired, and `AnalyticsService` or `LoyaltyPointsService` can observe it and react accordingly.

---

Good luck! Remember, the goal is not just to know the patterns, but to communicate your design choices clearly and explain the trade-offs. 🚀