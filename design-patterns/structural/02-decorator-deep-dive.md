# Structural Patterns: Decorator Deep Dive (The Object Wrapper!) 🎨

Arey mawa! Adapter pattern tho manam rendu match avvani interfaces ni kalipam. Super! Ippudu, manam inko "wrapping" pattern chuddam, kani deeni purpose veru. Unna object ni modify cheyakunda, daaniki runtime lo **kottha powers (functionality)** add cheyadam ela?

Ee problem ki solution ye **The Decorator Pattern**.

**Core Idea:** Chala simple mawa. Oka gift undi anukondi. Manam daaniki first oka color paper wrap chestam. Tarvata, daani paina oka ribbon wrap chestam. Tarvata, daani mida oka sticker pedatam. Prathi wrapper, aa gift ki kottha look (functionality) add chestondi. Decorator pattern kuda anthe! Manam oka base object ni, kottha functionality unna "wrapper" objects tho wrap chestu veltam. The best part? Ee wrappers anni base object laage kanipistayi.

Let's see how we can "decorate" our objects with new powers.

---

### Example 1: The Classic 🎓 (The Coffee Shop)

**The Scenario:** "Mawa, manam oka coffee shop app chestunnam. User ki basic ga `SimpleCoffee` istam. Kani, vaallu `Milk`, `Sugar`, `Caramel` lanti extras add chesukovachu. Prati extra ki cost and description maarali. Ee combinations ni manam `CoffeeWithMilk`, `CoffeeWithMilkAndSugar` lanti classes tho create cheste, adi 'class explosion' aipotundi. How do we solve this?"

**The Solution:** Decorators to the rescue!

```java
// The Component Interface
public interface Coffee {
    double getCost();
    String getDescription();
}

// The Concrete Component (the base object)
public class SimpleCoffee implements Coffee {
    public double getCost() { return 10.0; }
    public String getDescription() { return "Simple Coffee"; }
}

// The Abstract Decorator (implements the same interface)
public abstract class CoffeeDecorator implements Coffee {
    protected final Coffee wrappedCoffee; // It HAS-A coffee to wrap

    public CoffeeDecorator(Coffee coffee) { this.wrappedCoffee = coffee; }

    // Delegate the calls to the wrapped object
    public double getCost() { return wrappedCoffee.getCost(); }
    public String getDescription() { return wrappedCoffee.getDescription(); }
}

// Concrete Decorators that add new "powers" (responsibilities)
public class WithMilk extends CoffeeDecorator {
    public WithMilk(Coffee coffee) { super(coffee); }

    @Override
    public double getCost() {
        return super.getCost() + 3.0; // Add its own cost
    }
    @Override
    public String getDescription() {
        return super.getDescription() + ", with Milk"; // Add its own description
    }
}
public class WithSugar extends CoffeeDecorator {
    public WithSugar(Coffee coffee) { super(coffee); }
    @Override
    public double getCost() { return super.getCost() + 1.0; }
    @Override
    public String getDescription() { return super.getDescription() + ", with Sugar"; }
}

// Client code
// Coffee myCoffee = new WithSugar(new WithMilk(new SimpleCoffee()));
// myCoffee.getCost() will return 14.0
```

**Interview Power Move 💪:**
> "To dynamically add responsibilities to an object, I would use the Decorator pattern. For a coffee shop example, instead of creating subclasses for every possible combination of ingredients, I'd create `Milk` and `Sugar` decorators that wrap a base `Coffee` object. This respects the Open/Closed Principle, as I can add new ingredients like `Caramel` just by creating a new decorator class, without touching any existing code."

---

### Example 2: The Framework View 🛠️ (Java I/O Streams)

**The Scenario:** "Mawa, nuvvu Java lo file read chesetappudu, `new BufferedInputStream(new FileInputStream("..."))` ani chusava? Idi ento ardham ayyinda?"

**The Solution:** This is the most famous, real-world example of the Decorator pattern.
-   **Component:** `InputStream` (abstract class)
-   **Concrete Component:** `FileInputStream` (reads raw bytes from a file, very basic).
-   **Concrete Decorator:** `BufferedInputStream` (wraps an `InputStream` and adds buffering functionality for better performance).
-   **Another Decorator:** `GZIPInputStream` (wraps an `InputStream` and adds GZIP decompression functionality).

```java
// How you can "stack" decorators in Java I/O
// This reads a GZIP compressed file from disk with buffering.
InputStream fileReader =
    new GZIPInputStream(
        new BufferedInputStream(
            new FileInputStream("my-data.txt.gz")
        )
    );
```

**Interview Power Move 💪:**
> "A perfect example of the Decorator pattern in the JDK is the `java.io` package. Classes like `BufferedInputStream` and `GZIPInputStream` are decorators that wrap a core `InputStream` like `FileInputStream`. They add new functionalities like buffering or decompression while still conforming to the `InputStream` interface, making them completely transparent to the client code that just wants to read data."

---

### Example 3: The Backend Scenario 🏭 (Data Encryption & Compression)

**The Scenario:** "Mawa, mana service lo, manam sensitive user data ni disk ki save cheyali. Security kosam, daanini first **compress** chesi, tarvata **encrypt** cheyali. Ee operations ni manam flexibly combine cheyali."

**The Solution:** Decorate a data source.

```java
// Component
public interface DataSource {
    void writeData(String data);
    String readData();
}

// Concrete Component
public class FileDataSource implements DataSource {
    private String filename;
    public FileDataSource(String filename) { this.filename = filename; }
    public void writeData(String data) { /* writes to file */ }
    public String readData() { /* reads from file */ return "raw data"; }
}

// Abstract Decorator
public class DataSourceDecorator implements DataSource {
    protected DataSource wrappedSource;
    public DataSourceDecorator(DataSource source) { this.wrappedSource = source; }
    public void writeData(String data) { wrappedSource.writeData(data); }
    public String readData() { return wrappedSource.readData(); }
}

// Concrete Decorators
public class EncryptionDecorator extends DataSourceDecorator {
    public EncryptionDecorator(DataSource source) { super(source); }
    @Override
    public void writeData(String data) {
        String encryptedData = "encrypted(" + data + ")"; // Encrypt
        super.writeData(encryptedData);
    }
    @Override
    public String readData() {
        String encryptedData = super.readData();
        return "decrypted(" + encryptedData + ")"; // Decrypt
    }
}
// CompressionDecorator would be similar
```

**Interview Power Move 💪:**
> "In a project where we handled sensitive data, I used the Decorator pattern to create a data processing pipeline. I had a base `FileDataSource` which was decorated by a `CompressionDecorator` and then an `EncryptionDecorator`. The beauty of this approach is its flexibility; we could easily change the order of operations or add a new `LoggingDecorator` to the stack without altering any of the existing decorator classes."

---

### Example 4: The Unconventional Use-Case 🎮 (RPG Character with Buffs)

**The Scenario:** "Mawa, manam oka RPG game chestunnam. Mana `Player` unnadu. Vadu oka 'Sword of Strength' teeskunte, vaadi attack power +10 avvali. Oka 'Shield of Iron' teeskunte, defense +20 avvali. Ee effects anni stack avvali."

**The Solution:** Decorate the player character with equipment.

```java
// Component
public interface Character {
    int getAttackPower();
    int getDefense();
}

// Concrete Component
public class BasicPlayer implements Character {
    public int getAttackPower() { return 10; }
    public int getDefense() { return 5; }
}

// Decorators for equipment
public class SwordOfStrength extends CharacterDecorator {
    public SwordOfStrength(Character c) { super(c); }
    @Override public int getAttackPower() { return super.getAttackPower() + 10; }
}
public class ShieldOfIron extends CharacterDecorator {
    public ShieldOfIron(Character c) { super(c); }
    @Override public int getDefense() { return super.getDefense() + 20; }
}

// Client Code
// Character myPlayer = new BasicPlayer();
// myPlayer = new SwordOfStrength(myPlayer);
// myPlayer = new ShieldOfIron(myPlayer);
// myPlayer.getAttackPower() // returns 20
// myPlayer.getDefense() // returns 25
```

**Interview Power Move 💪:**
> "Decorator is a fantastic pattern for implementing dynamic status effects or equipment buffs in games. Instead of having a complex `Player` class with lots of boolean flags for each item, you can wrap the base character object with decorators for each piece of equipment they pick up. The final stats are then calculated by the chain of decorators, making the system incredibly flexible and easy to extend with new items."

---

### Example 5: The Anti-Pattern / Pro-Move 🚨 (Decorator vs. Simple Subclassing)

**The Scenario:** "Mawa, mana coffee shop ki `SimpleCoffee` and `CoffeeWithMilk` ane rendu options matrame unnayi. Future lo kotha options add chese plan ledu. Ee simple case ki, manam antha pedda Decorator pattern (abstract class, wrappers) vaadadam avasarama? Overkill la leda?"

**The Problem:** Yes, it is overkill. Decorator pattern, with its multiple small objects, adds a level of complexity. If the number of variations is small and fixed, it might not be the best choice.

**The Pro-Move:** Know when to keep it simple.

**Interview Power Move 💪:**
> "While Decorator is powerful, I'm also conscious of not over-engineering a solution. If the number of additional responsibilities is small and, more importantly, fixed, then simple subclassing might be a more straightforward and readable solution. For example, if I only ever need `CoffeeWithMilk`, creating a subclass is simpler than setting up the full decorator structure. I would choose the Decorator pattern specifically when I anticipate a large number of combinations or the need to add new responsibilities dynamically at runtime."

Mawa, ee 5 examples tho, Decorator pattern mida neeku full grip vachindani anukuntunna. It's all about adding powers without changing the original object.

Super! Manam Tier 1 Structural patterns ni kuda complete chesesam. Next, manam Behavioral patterns loki veldam, starting with the most important one for interviews: **The Strategy Pattern**! Ready aa? 🔥🚀✨