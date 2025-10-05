# Structural Patterns: Adapter Deep Dive (The Translator!) 🔌

Arey Mawa! Welcome to Structural Patterns. Ikkada manam objects and classes ni kalipi, pedda and useful structures ga ela form cheyalo nerchukuntam.

First and foremost, the **Adapter Pattern**. Idi chala simple, kani extremely useful.

**Core Idea:** "Mawa, naa daggara Indian plug undi, kani ikkada US socket undi. Ela connect cheyali?" Simple, oka travel **adapter** vaadutam. Software lo kuda anthe. Rendu match avvani interfaces ni kalipi pani cheyinchadaniki vaade "translator" or "middleman" ye ee Adapter pattern.

Let's dive into the real-world scenarios where this translator saves our life.

---

### Example 1: The Classic 🎓 (XML to JSON Adapter)

**The Scenario:** "Mawa, mana team lo, oka legacy service undi. Adi data ni `XML` format lo istundi. Kani mana kottha React frontend ki `JSON` matrame ardham avutundi. Ee legacy service code ni manam touch cheyalemu. How do we make them talk?"

**The Solution:** An `XmlToJsonAdapter` to the rescue!

```java
// The Adaptee: The old service we can't change
public class LegacyXmlService {
    public String getXmlData() {
        return "<stock><name>JULES</name><price>100</price></stock>";
    }
}

// The Target Interface: What our new client expects
public interface JsonDataService {
    String getJsonData();
}

// The Adapter: The magic translator
public class XmlToJsonAdapter implements JsonDataService {
    private final LegacyXmlService legacyService; // It wraps the old service

    public XmlToJsonAdapter(LegacyXmlService legacyService) {
        this.legacyService = legacyService;
    }

    @Override
    public String getJsonData() {
        String xml = legacyService.getXmlData();
        System.out.println("Adapter: Got XML, now converting to JSON...");
        // In a real app, you'd use a library like Jackson or Gson here.
        String json = "{ \"stock\": { \"name\": \"JULES\", \"price\": 100 } }"; // Simulated conversion
        return json;
    }
}

// The Client
// JsonDataService service = new XmlToJsonAdapter(new LegacyXmlService());
// String jsonData = service.getJsonData(); // The client gets JSON, it's happy!
```

**Interview Power Move 💪:**
> "In a microservices architecture I worked on, we had to integrate a legacy service that produced XML with our modern services that consumed JSON. I implemented an **Adapter** class that wrapped the legacy service. It implemented our standard `JsonProvider` interface, but internally it called the legacy service, retrieved the XML, and converted it to JSON before returning it. This allowed us to integrate the legacy system without changing any of the modern services."

---

### Example 2: The Framework View 🛠️ (`Arrays.asList()`)

**The Scenario:** "Mawa, Java lo `Arrays.asList(myArray)` vaadinappudu em jarugutundi? Oka simple `Array` anedi `List` interface ni implement cheyadu kada. Kani manam daani mida `get()`, `size()` lanti List methods call cheyagalugutunnam. How?"

**The Solution:** `Arrays.asList()` returns an **Adapter**! It returns a private inner class `java.util.Arrays.ArrayList` (not the public `java.util.ArrayList`!) which wraps the original array and exposes it as a `List`.

**Conceptual Code (How `Arrays.asList` works):**

```java
// This is a simplified view of the adapter class returned by Arrays.asList()
class ArrayAsListAdapter<T> extends AbstractList<T> {
    private final T[] array; // It wraps the original array

    ArrayAsListAdapter(T[] array) {
        this.array = array;
    }

    @Override
    public int size() {
        return array.length; // Translates the call
    }

    @Override
    public T get(int index) {
        return array[index]; // Translates the call
    }

    // IMPORTANT: This is why you get UnsupportedOperationException
    @Override
    public void add(int index, T element) {
        throw new UnsupportedOperationException(); // The adapter doesn't support adding elements
    }
}
```

**Interview Power Move 💪:**
> "A classic example of the Adapter pattern in the JDK is `Arrays.asList()`. It adapts an array, which doesn't have the `List` interface, into a `List` object. The returned object is a wrapper around the original array. This is why if you try to call `add()` or `remove()` on the resulting list, you get an `UnsupportedOperationException`, because the underlying data structure (the array) cannot be resized. It perfectly demonstrates adapting one API to another."

---

### Example 3: The Backend Scenario 🏭 (Multiple Loggers, One Interface)

**The Scenario:** "Mawa, mana project lo konni old modules `LegacyFileLogger` ni vaadutunnayi, daani method `logMessage(String)`. Kothavi `NewSplunkLogger` ni vaadutunnayi, daani method `sendEvent(EventObject)`. Ippudu app antha oka common `Logger` interface ni vaadali, daani method `log(String level, String message)`."

**The Solution:** Create adapters for both legacy and new loggers.

```java
// The Target interface our application wants to use
public interface Logger {
    void log(String level, String message);
}

// Adaptees (The old and new loggers we can't change)
public class LegacyFileLogger {
    public void logMessage(String msg) { /* ... */ }
}
public class NewSplunkLogger {
    public void sendEvent(String jsonEvent) { /* ... */ }
}

// Adapters
public class LegacyLoggerAdapter implements Logger {
    private final LegacyFileLogger legacyLogger = new LegacyFileLogger();
    public void log(String level, String message) {
        legacyLogger.logMessage(level + ": " + message);
    }
}

public class SplunkLoggerAdapter implements Logger {
    private final NewSplunkLogger splunkLogger = new NewSplunkLogger();
    public void log(String level, String message) {
        String jsonEvent = "{ \"level\": \"" + level + "\", \"message\": \"" + message + "\" }";
        splunkLogger.sendEvent(jsonEvent);
    }
}
```

**Interview Power Move 💪:**
> "Adapter is extremely useful for unifying multiple, disparate systems behind a single interface. For example, to create a consistent logging abstraction, I would create a common `Logger` interface. Then, I'd implement adapters like `FileLoggerAdapter` and `SplunkLoggerAdapter` that wrap the specific logging libraries. The rest of the application can then depend only on the `Logger` interface, making it easy to swap out the underlying logging engine without any code changes."

---

### Example 4: The Unconventional Use-Case 🎮 (Adapting Input Devices)

**The Scenario:** "Mawa, mana game PC lo keyboard tho pani cheyali, console lo joystick tho pani cheyali. Game logic (`Player` class) ki 'input device' gurinchi teliyakudadu. Just `moveUp()`, `jump()` lanti commands teliyali."

**The Solution:** Adapt different input hardware to a common `InputController` interface.

```java
// Target interface
public interface InputController {
    boolean isMoveUp();
    boolean isJumpPressed();
}

// Adaptees (The raw device APIs)
public class KeyboardAPI { public boolean isKeyPressed(char key) { /* ... */ } }
public class JoystickAPI { public int getVerticalAxis() { /* ... */ } }

// Adapters
public class KeyboardAdapter implements InputController {
    private final KeyboardAPI keyboard = new KeyboardAPI();
    public boolean isMoveUp() { return keyboard.isKeyPressed('W'); }
    public boolean isJumpPressed() { return keyboard.isKeyPressed(' '); }
}
public class JoystickAdapter implements InputController {
    private final JoystickAPI joystick = new JoystickAPI();
    public boolean isMoveUp() { return joystick.getVerticalAxis() > 0.8; }
    public boolean isJumpPressed() { /* ... */ }
}

// The Player class only uses the InputController
// Player player = new Player(new KeyboardAdapter());
```

**Interview Power Move 💪:**
> "The Adapter pattern is not just for software libraries; it can also be used to abstract hardware differences. In a cross-platform game, you could adapt different input devices like a keyboard and a joystick to a common `InputController` interface. The game engine would only interact with this interface, making it completely decoupled from the specific hardware it's running on."

---

### Example 5: The Anti-Pattern / Pro-Move 🚨 (Adapter vs. Complete Rewrite)

**The Scenario:** "Mawa, mana `LegacyXmlService` chala slow ga undi, and bugs ekkuva. Manam daaniki adapter raasi vaadukuntunnama, leka daanini kompleet ga teesi, kottha JSON service rayala?"

**The Problem:** Adapter anedi oka temporary solution or a bridge avvochu. Sometimes, it's just a "band-aid" on a bigger problem.

**The Pro-Move:** Know when to adapt and when to replace.

**Interview Power Move 💪:**
> "While the Adapter pattern is a powerful tool for integrating legacy systems, it's important to recognize when it's just a temporary fix. I would use an Adapter as a **strategic short-term solution** to get two systems working together quickly. This is part of the **Strangler Fig Pattern**, where you wrap a legacy system to slowly migrate functionality out of it. However, for the long term, if the legacy system is buggy or unmaintainable, the goal should be to phase it out and replace it completely. The Adapter serves as the crucial bridge during that migration period."

Mawa, ee 5 examples tho, Adapter pattern mida neeku full command vachindani anukuntunna. It's all about making things work together.

Next, unna object ni modify cheyakunda, daaniki kottha powers (functionality) ela add cheyalo chuddam. Get ready for the **Decorator Pattern**! 🎨✨