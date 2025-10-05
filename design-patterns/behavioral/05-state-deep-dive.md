# Behavioral Patterns: State Deep Dive (The Behavior Changer!) 🔄

Arey Mawa! Command pattern tho manam actions ni object laaga wrap chesam. Super! Ippudu manam inko interesting situation chuddam. Oka object యొక్క behavior, daani internal **state** batti completely maaripotu unte em cheyali?

For example, oka fan remote lo okate button undi.
-   Fan `OFF` state lo unnapudu, aa button press cheste, fan `ON` (speed 1) avutundi.
-   Fan `Speed 1` lo unnapudu, aa button press cheste, `Speed 2` ki veltundi.
-   `Speed 3` lo unnapudu press cheste, malli `OFF` avutundi.

Chusava? Okate button, kani daani behavior fan unna state batti maaripotondi. Ee "state-based behavior" ni chala `if/else` or `switch` statements lekunda handle cheyadanike **The State Pattern** vachindi.

**Core Idea:** Chala simple. Prati state ki సంబంధించిన behavior ni, daani own separate class lo petteddam. The main object (the "Context") tana current state object ki pani ni delegate chestundi. Crucially, a state object can decide to **transition the context to another state**.

Let's see how to manage states like a pro.

---

### Example 1: The Classic 🎓 (Document Workflow)

#### The Story (The Noob's Problem)
"Mawa, nenu oka blog platform chestunna. Oka `Article` post cheyali ante, first adi `Draft` state lo untundi. Tarvata `publish()` cheste, `Moderation` ki veltundi. Admin `approve()` cheste, appudu `Published` avutundi. Ee logic antha nenu `Article` class lone `switch(this.state)` petti rastunna. Kothaga `Archived` state add cheyalante, ee switch antha modify cheyali. Chala headache ga undi."

#### The Code (The Pro's Solution)
Prati state ki oka class create cheddam.

```java
// Step 1: State interface
public interface ArticleState {
    void publish(Article article);
    void approve(Article article);
}

// Step 2: The Context (The object that has a state)
public class Article {
    private ArticleState currentState;
    public Article() {
        this.currentState = new DraftState(); // Initial state
    }
    // The context allows state objects to change its state.
    void transitionTo(ArticleState state) {
        this.currentState = state;
    }
    // The context delegates the work to the current state object.
    public void publish() { this.currentState.publish(this); }
    public void approve() { this.currentState.approve(this); }
}

// Step 3: Concrete State classes
public class DraftState implements ArticleState {
    public void publish(Article article) {
        System.out.println("✍️ Moving from Draft to Moderation...");
        article.transitionTo(new ModerationState()); // State transition!
    }
    public void approve(Article article) {
        System.out.println("❌ Cannot approve a Draft.");
    }
}

public class ModerationState implements ArticleState {
    public void publish(Article article) {
        System.out.println("⚠️ Already in Moderation. Needs approval.");
    }
    public void approve(Article article) {
        System.out.println("👍 Approving the article. It is now Published!");
        article.transitionTo(new PublishedState()); // State transition!
    }
}

public class PublishedState implements ArticleState {
    public void publish(Article article) { System.out.println("❌ Already Published."); }
    public void approve(Article article) { System.out.println("❌ Already Published, cannot approve again."); }
}
```

#### Interview lo Ela Cheppali?
> "To manage an object's behavior across different states, I would use the State pattern. For a document workflow, instead of a large `switch` statement in the `Article` class, I would create separate classes for each state like `DraftState`, `ModerationState`, and `PublishedState`. The `Article` (the Context) would delegate its `publish()` or `approve()` calls to its current state object. The state objects themselves would be responsible for handling the logic and transitioning the Article to the next state. This follows the Open/Closed Principle, as adding a new state just means adding a new class, not modifying existing ones."

#### Office lo Ela Vaadali? (The Blueprint)
1.  **Identify States:** Mee object ki unna states (e.g., `Order` ki `PENDING`, `PAID`, `SHIPPED`) ni list cheyandi.
2.  **Create State Interface:** Ee object mida chese actions (`ship()`, `cancel()`) tho oka State interface rayandi.
3.  **Create Context:** Mee main object (`Order`) ni Context ga marchandi. Daaniki current state ki oka reference, and state ni marchadaniki `transitionTo()` lanti method pettandi.
4.  **Implement Concrete States:** Prati state ki oka class rayandi. Lopalina, action logic and state transition logic pettandi.
5.  **Delegate:** Context loni methods (`ship()`) lo, logic antha `currentState.ship(this)` ki delegate cheyandi.

---

### Example 2: The Framework View 🛠️ (TCP Connection States)

#### The Story (The Noob's Problem)
"Mawa, manam network programming chestunnam. Oka `TCPConnection` object undi. Adi `LISTEN` state lo unnapudu `open()` call cheste, `ESTABLISHED` state ki veltundi. `ESTABLISHED` state lo unnapudu `close()` call cheste, `CLOSED` state ki veltundi. Kani `CLOSED` state lo unnapudu `send()` call cheste, error ravali. Ee logic antha ela handle chestaru?"

#### The Code (The Pro's Solution)
This is a classic state machine problem, perfectly solved by the State pattern.

```java
public interface ConnectionState {
    void open(TCPConnection connection);
    void close(TCPConnection connection);
    void send(TCPConnection connection, String data);
}

// The Context
public class TCPConnection {
    private ConnectionState currentState;
    public TCPConnection() { this.currentState = new ClosedState(); } // Start as closed
    void transitionTo(ConnectionState state) { this.currentState = state; }
    public void open() { currentState.open(this); }
    public void close() { currentState.close(this); }
    public void send(String data) { currentState.send(this, data); }
}

// Concrete States
public class ClosedState implements ConnectionState {
    public void open(TCPConnection c) {
        System.out.println("Opening connection...");
        c.transitionTo(new ListenState());
    }
    public void close(TCPConnection c) { System.out.println("Already closed."); }
    public void send(TCPConnection c, String d) { System.out.println("❌ Cannot send, connection is closed."); }
}

public class ListenState implements ConnectionState { /* ... logic ... */ }
public class EstablishedState implements ConnectionState { /* ... logic ... */ }
```

#### Interview lo Ela Cheppali?
> "The State pattern is ideal for implementing finite state machines. A classic example is modeling a `TCPConnection`. I would define a `ConnectionState` interface and concrete classes like `ListenState`, `EstablishedState`, and `ClosedState`. The `TCPConnection` object would be the context. When the `open()` method is called, it delegates to the current state object. For instance, the `ClosedState` object would handle the `open` call by transitioning the connection to the `ListenState`. This keeps the `TCPConnection` class clean from all the state-specific transition logic."

#### Office lo Ela Vaadali? (The Blueprint)
1.  **State Machine Libraries:** Real world lo, complex state machines kosam, manam ee pattern ni manually rayakkarledu. **Spring Statemachine** or **jBPM** lanti libraries vaadutam.
2.  **Configuration:** Ee libraries lo, manam states, events (actions), and transitions ni configuration (Java config or XML) lo define chestam.
3.  **Execution:** Library, venakala ee State pattern (or a more advanced version) ni use chesi, state machine ni run chestundi.

---

### Example 3: The Backend Scenario 🏭 (E-commerce Order Status)

#### The Story (The Noob's Problem)
"Mawa, mana e-commerce app lo, `Order` object undi. `NEW` state lo unnapudu `cancel()` cheyochu, kani `ship()` cheyalem. `PAID` state lo unnapudu `ship()` cheyochu. `SHIPPED` state lo unnapudu `cancel()` or `ship()` cheyalem. Ee rules anni `OrderService` lo `if/else` tho nimpi pettanu. Chala confusing ga undi."

#### The Code (The Pro's Solution)
Prati order status ki oka State class.

```java
public interface OrderState {
    void cancel(Order order);
    void ship(Order order);
    void markPaid(Order order);
}

public class Order { // Context
    private OrderState currentState = new NewOrderState();
    void transitionTo(OrderState state) { this.currentState = state; }
    public void cancel() { currentState.cancel(this); }
    // ... other delegate methods
}

public class NewOrderState implements OrderState {
    public void cancel(Order order) {
        System.out.println("✅ Order cancelled.");
        order.transitionTo(new CancelledState());
    }
    public void ship(Order order) {
        System.out.println("❌ Cannot ship a new order. Must be paid first.");
    }
    public void markPaid(Order order) {
        System.out.println("💰 Order marked as paid.");
        order.transitionTo(new PaidOrderState());
    }
}
// ... other states like PaidOrderState, ShippedOrderState, CancelledState
```

#### Interview lo Ela Cheppali?
> "In an e-commerce backend, I would model the order lifecycle using the State pattern. An `Order` object would act as the context. Its behavior for actions like `ship()` or `cancel()` would be determined by its current state object (e.g., `NewOrderState`, `PaidOrderState`, `ShippedOrderState`). For instance, calling `ship()` on an order in the `NewOrderState` would do nothing, but in the `PaidOrderState`, it would proceed with the shipping logic and transition the order to the `ShippedOrderState`. This makes the order processing logic clean and robust."

#### Office lo Ela Vaadali? (The Blueprint)
Ee scenario ki, office lo **Spring Statemachine** vaadadam anedi chala common practice. It's perfect for modeling such business process flows.

---

### Example 4: The Unconventional Use-Case 🎮 (Video Player UI)

#### The Story (The Noob's Problem)
"Mawa, nenu oka video player UI chestunna. Daani lo okate 'Play/Pause' button undi. Video `Playing` state lo unnapudu, aa button mida `Pause` icon ⏸️ chupinchali. Video `Paused` state lo unnapudu, `Play` icon ▶️ chupinchali. Ee button text/icon ni `if (player.isPlaying())` ani prati frame ki check cheyala? Inefficient ga undi."

#### The Code (The Pro's Solution)
Let the state handle the button's behavior.

```java
public interface PlayerState {
    void onPlayPause(VideoPlayer player); // What happens when button is pressed
    String getButtonIcon(); // What icon to show
}

public class VideoPlayer { // Context
    private PlayerState currentState;
    public VideoPlayer() { this.currentState = new PausedState(); } // Starts paused
    void transitionTo(PlayerState state) { this.currentState = state; }
    public void pressPlayPauseButton() { currentState.onPlayPause(this); }
    public void drawUI() {
        System.out.println("Drawing UI. Button Icon: " + currentState.getButtonIcon());
    }
}

public class PausedState implements PlayerState {
    public void onPlayPause(VideoPlayer p) {
        System.out.println("▶️ Button pressed, starting playback...");
        p.transitionTo(new PlayingState());
    }
    public String getButtonIcon() { return "▶️ (Play)"; }
}

public class PlayingState implements PlayerState {
    public void onPlayPause(VideoPlayer p) {
        System.out.println("⏸️ Button pressed, pausing playback...");
        p.transitionTo(new PausedState());
    }
    public String getButtonIcon() { return "⏸️ (Pause)"; }
}
```

#### Interview lo Ela Cheppali?
> "The State pattern is great for managing UI behavior. For a video player's play/pause button, I would use a `PlayerState` with `PlayingState` and `PausedState` implementations. The `VideoPlayer` context would delegate button clicks to the current state. The `PlayingState` would handle a click by pausing the video and transitioning the context to `PausedState`, and vice-versa. This also cleanly separates the logic for what icon the button should display."

#### Office lo Ela Vaadali? (The Blueprint)
Ee pattern ni frontend frameworks (like React, Vue, Angular) lo state management libraries (Redux, Vuex, NgRx) tho achieve chestaru. The core idea is the same: UI component behavior is a function of its current state. State maaragane, UI automatically update avutundi.

---

### Example 5: The Anti-Pattern / Pro-Move 🚨 (State vs. Strategy - The Ultimate Showdown)

#### The Story (The Noob's Problem)
"Mawa, AI Bot behavior ki manam Strategy pattern vaadam. Ippudu TCP Connection ki State pattern vaadutunnam. Rendi diagrams chudataniki same to same unnayi. Rendi lo Context undi, interface undi, concrete classes unnayi. Naaku full confusion ga undi. What is the real difference?"

#### The Problem: This is the most confusing comparison in design patterns. But the difference is in the **INTENT**.

| Feature                 | State Pattern (`TCPConnection`)                                       | Strategy Pattern (`CompressionContext`)                                |
| ----------------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| **Purpose / Intent**    | To change an object's **entire behavior** as its internal state changes. | To provide a family of **interchangeable algorithms** for a specific task. |
| **Who Drives Change?**  | The **Context or the State objects themselves** decide the transitions. | The **Client** usually decides which algorithm/strategy to use.        |
| **Coupling**            | Concrete states are aware of each other and cause transitions.        | Concrete strategies know nothing about each other. They are independent. |
| **Analogy**             | A person's mood (Happy, Sad, Angry). Mood changes behavior.           | A person's mode of transport (Car, Bus, Train). You choose one.        |

**The Pro-Move:** Explain this with a clear example.

#### Interview lo Ela Cheppali?
> "While State and Strategy have a similar structure, their intent is fundamentally different. I use **State** when an object goes through a well-defined lifecycle, and its behavior needs to change based on *where it is in that lifecycle*. The transitions are usually fixed and managed internally. For example, a `TCPConnection` transitions from `Listen` to `Established`.
>
> On the other hand, I use **Strategy** when I need to perform a single task in several different ways, and I want the *client to be able to choose* which algorithm to use. For example, the client chooses between `ZipCompression` or `RarCompression`. The strategies themselves are independent and don't cause transitions to other strategies."

Mawa, ee 5 examples tho, State pattern mida neeku full clarity vachindani anukuntunna. It's all about making your objects behave differently based on their internal state.

Next, manam oka algorithm skeleton ni define chesi, daani loni konni specific steps ni matrame subclasses tho ela fill cheyinchalo chuddam. Get ready for the **Template Method Pattern**! 🏗️✨