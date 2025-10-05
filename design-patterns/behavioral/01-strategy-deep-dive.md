# Behavioral Patterns: Strategy Deep Dive (The Algorithm Switcher!) 🚀

Arey Mawa! Welcome to Behavioral Patterns. Ikkada manam objects okarito okaru ela matladukuntayo, responsibilities ela panchukuntayo nerchukuntam.

Andulo, the most important for interviews, the king of behavioral patterns: **The Strategy Pattern**. Idi lekunda mid-level interview undadu. So, jagrathaga vinandee! 😉

**Core Idea:** Chala simple mawa. Oka pani cheyadaniki manaki multiple ways (algorithms) unte, prathi way ni oka separate class (a "strategy") lo petti, aa strategies ni runtime lo easy ga switch cheyadam. The main class (Context) ki "ela" pani jarugutundo teliyakkarledu, just "ee strategy vaadu" ani chepte chalu.

Let's see how we can switch algorithms on the fly.

---

### Example 1: The Classic 🎓 (File Compression Utility)

**The Scenario:** "Mawa, manam oka file archiving tool (like WinZip) chestunnam. User oka folder ni select chesi, daanini `ZIP` format lo or `RAR` format lo compress cheyochu. User istam vachina compression algorithm ni select chesukovali."

**The Solution:** Use different compression strategies.

```java
// The Strategy Interface
public interface CompressionStrategy {
    void compress(String folderPath);
}

// Concrete Strategies
public class ZipCompressionStrategy implements CompressionStrategy {
    public void compress(String folderPath) {
        System.out.println("Compressing folder " + folderPath + " using ZIP algorithm.");
    }
}
public class RarCompressionStrategy implements CompressionStrategy {
    public void compress(String folderPath) {
        System.out.println("Compressing folder " + folderPath + " using RAR algorithm.");
    }
}

// The Context
public class CompressionContext {
    private CompressionStrategy strategy;

    // The client sets the strategy
    public void setStrategy(CompressionStrategy strategy) {
        this.strategy = strategy;
    }

    public void createArchive(String folderPath) {
        // The context delegates the work to the strategy
        strategy.compress(folderPath);
    }
}

// Client Code
// CompressionContext ctx = new CompressionContext();
// ctx.setStrategy(new ZipCompressionStrategy()); // User chose ZIP
// ctx.createArchive("MyPhotos");
```

**Interview Power Move 💪:**
> "When a task can be performed in multiple ways, I would use the Strategy pattern to encapsulate each algorithm. For a file compression tool, I would define a `CompressionStrategy` interface. Then, I'd have `ZipCompressionStrategy` and `RarCompressionStrategy` as concrete implementations. The main `CompressionContext` would be configured with one of these strategies at runtime, allowing the user to choose their preferred compression method without the context class knowing the details of the compression logic."

---

### Example 2: The Framework View 🛠️ (Spring Security `PasswordEncoder`)

**The Scenario:** "Mawa, Spring Security lo passwords ni database lo save chese mundu hash chestaru. Konni projects lo `BCrypt` vaadutaru, konni `SCrypt` vaadutaru. Spring idi ela handle chestundi?"

**The Solution:** Spring Security's `PasswordEncoder` is a perfect example of the Strategy pattern.
-   **Strategy Interface:** `org.springframework.security.crypto.password.PasswordEncoder`
-   **Concrete Strategies:** `BCryptPasswordEncoder`, `SCryptPasswordEncoder`, `Pbkdf2PasswordEncoder`, etc.
-   **Context:** The `SecurityConfiguration` where you define which strategy bean to use.

**Conceptual Code (How you configure it in Spring):**

```java
// In your @Configuration class
@Bean
public PasswordEncoder passwordEncoder() {
    // You are choosing the BCrypt strategy here.
    // If you want to switch to SCrypt, you just change this one line.
    return new BCryptPasswordEncoder();
}

// In your UserService
@Autowired
private PasswordEncoder passwordEncoder; // The context (your service) gets the strategy injected.

public void registerUser(String rawPassword) {
    String encodedPassword = passwordEncoder.encode(rawPassword); // Delegate to the strategy
    // ... save user ...
}
```

**Interview Power Move 💪:**
> "Spring Security's `PasswordEncoder` is a fantastic real-world example of the Strategy pattern. The `PasswordEncoder` interface defines the contract for encoding passwords, and Spring provides multiple concrete strategies like `BCryptPasswordEncoder` and `SCryptPasswordEncoder`. As a developer, I can easily switch the password hashing algorithm for the entire application just by changing the bean definition in my configuration, without touching any of the business logic in my services. This demonstrates the power of decoupling the algorithm from the client."

---

### Example 3: The Backend Scenario 🏭 (E-commerce Shipping Calculator)

**The Scenario:** "Mawa, mana e-commerce checkout lo, shipping cost calculate cheyali. User `Standard Shipping` (cheap, slow), `Express Shipping` (costly, fast), or `Next-Day Delivery` (very costly) select chesukovachu. Ee calculation logic ni ela design cheddam?"

**The Solution:** Use different shipping cost calculation strategies.

```java
public interface ShippingStrategy {
    double calculate(double weight);
}

public class StandardShipping implements ShippingStrategy {
    public double calculate(double weight) { return weight * 1.5; }
}
public class ExpressShipping implements ShippingStrategy {
    public double calculate(double weight) { return weight * 3.0; }
}

// The Context
public class ShoppingCart {
    private ShippingStrategy shippingStrategy;

    public void setShippingMethod(ShippingStrategy strategy) {
        this.shippingStrategy = strategy;
    }

    public double getShippingCost(double totalWeight) {
        return shippingStrategy.calculate(totalWeight);
    }
}
```

**Interview Power Move 💪:**
> "In an e-commerce application I designed, I used the Strategy pattern to handle different shipping cost calculations. I created a `ShippingStrategy` interface with `StandardShipping` and `ExpressShipping` as concrete implementations. The `ShoppingCart` object acted as the context, and the client could set the desired shipping strategy at runtime. This made it very easy to add new shipping options, like 'International Shipping', in the future without modifying the cart's logic."

---

### Example 4: The Unconventional Use-Case 🎮 (AI Bot Behavior)

**The Scenario:** "Mawa, mana game lo oka AI bot undi. Adi `Normal` mode lo unnapudu defensive ga aadali. `Rage` mode lo unnapudu aggressive ga attack cheyali. `Panic` mode lo unnapudu, run away avvali."

**The Solution:** Use a strategy for the bot's current behavior.

```java
public interface AiBehaviorStrategy {
    void executeMove(BotContext bot);
}

public class DefensiveStrategy implements AiBehaviorStrategy {
    public void executeMove(BotContext bot) { /* find cover, use shield */ }
}
public class AggressiveStrategy implements AiBehaviorStrategy {
    public void executeMove(BotContext bot) { /* charge at player, use special attack */ }
}

// The Context
public class BotContext {
    private AiBehaviorStrategy currentBehavior;
    public void setBehavior(AiBehaviorStrategy behavior) { this.currentBehavior = behavior; }
    public void takeTurn() {
        // Delegate the turn logic to the current behavior strategy
        currentBehavior.executeMove(this);
    }
}
```

**Interview Power Move 💪:**
> "Strategy is not just for business logic; it's great for game development too. For an AI bot, I would use the Strategy pattern to define its behavior. The bot could have `AggressiveStrategy`, `DefensiveStrategy`, and `EvasiveStrategy`. The game engine could then change the bot's strategy dynamically based on its health or the game situation, making the AI appear much more intelligent and unpredictable."

---

### Example 5: The Anti-Pattern / Pro-Move 🚨 (Strategy vs. Simple `if-else`)

**The Scenario:** "Mawa, mana app lo, manaki `Admin` and `User` ane rendu roles matrame unnayi. Admin ki full access, User ki limited access. Ee simple case ki, manam antha pedda Strategy pattern (interface, 2 classes) vaadadam avasarama? Oka simple `if (user.getRole() == 'ADMIN')` pettesukovachu kada?"

**The Problem:** Yes, you are right! For a very small, fixed number of simple variations, the Strategy pattern can be overkill.

**The Pro-Move:** Know the trade-offs and when to keep it simple.

**Interview Power Move 💪:**
> "While the Strategy pattern is my go-to for encapsulating algorithms, I'm also pragmatic. If there are only two or three simple, fixed strategies that are not likely to change, introducing an interface and multiple classes might be over-engineering. In such a limited case, a simple conditional statement or a `switch` could be a more readable and straightforward solution. I would choose the Strategy pattern specifically when I anticipate that the algorithms are complex, or that new strategies will be added in the future, to leverage the full power of the Open/Closed Principle."

Mawa, ee 5 examples tho, Strategy pattern mida neeku full command vachindani anukuntunna. This is a super important one, so make sure you understand it inside out.

Next, manam "publish-subscribe" model loki veldam. Oka object state marithe, daani mida depend ayyi unna chala objects ki automatically notification ela vellalo chuddam. Get ready for the **Observer Pattern**! 📡✨