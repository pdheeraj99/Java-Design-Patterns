# Creational Patterns: Builder Deep Dive (The Object Assembler!) 👷‍♂️🛠️

Arey Mawa! Factory pattern tho manam object creation ni subclasses ki delegate chesam. Super! Kani, oka vela manam create chese object chala **complex** ga unte? Ante, daaniki chala parameters unte, andulo konni required, konni optional. Appudu paristhiti enti? 🤔

Ikkade manaki **Builder Pattern** hero laaga enter avutundi.

**Core Idea:** "Telescoping Constructor" ane oka pedda headache undi mawa. Ante, oka object ki 5 optional fields unte, manam chala constructors (`new User(a,b)`, `new User(a,b,c)`, `new User(a,b,c,d)`...) rayalsi vastundi. Code chala ugly ga untundi. Builder pattern ee problem ni solve chestundi. Object ni direct ga create cheyakunda, oka helper object (the **Builder**) dwara, step-by-step ga, manaki kavalsina parts matrame add chesi, final ga object ni build chestam.

Let's see how this makes our life easy.

---

### Example 1: The Classic 🎓 (The Pizza Builder)

**The Scenario:** "Mawa, manam oka Pizza Hut app chestunnam. User ki oka pizza create cheyali. `size` anedi required. Kani `cheese`, `pepperoni`, `mushrooms` lanti toppings anni optional. Ee `Pizza` object ni ela create cheddam?"

**The Solution:** `PizzaBuilder` to the rescue!

```java
// The Product: A complex object
public class Pizza {
    private final String size; // required
    private final boolean cheese; // optional
    private final boolean pepperoni; // optional
    private final boolean mushrooms; // optional

    // The builder is passed to the private constructor
    private Pizza(PizzaBuilder builder) {
        this.size = builder.size;
        this.cheese = builder.cheese;
        this.pepperoni = builder.pepperoni;
        this.mushrooms = builder.mushrooms;
    }

    @Override public String toString() { /*...*/ }

    // The static inner Builder class
    public static class PizzaBuilder {
        private final String size; // required
        private boolean cheese = false; // default values
        private boolean pepperoni = false;
        private boolean mushrooms = false;

        public PizzaBuilder(String size) {
            this.size = size; // Required param in builder's constructor
        }

        // These methods return the builder for a "fluent" API
        public PizzaBuilder withCheese() {
            this.cheese = true;
            return this;
        }

        public PizzaBuilder withPepperoni() {
            this.pepperoni = true;
            return this;
        }

        public PizzaBuilder withMushrooms() {
            this.mushrooms = true;
            return this;
        }

        // The final build method
        public Pizza build() {
            return new Pizza(this);
        }
    }
}
```

**How to Use It (The fun part! 😉):**

```java
// Create a simple pizza
Pizza simplePizza = new Pizza.PizzaBuilder("Medium").build();

// Create a fully loaded pizza!
Pizza loadedPizza = new Pizza.PizzaBuilder("Large")
                        .withCheese()
                        .withPepperoni()
                        .withMushrooms()
                        .build();
```

**Interview Power Move 💪:**
> "To handle the creation of an object with many optional parameters, I would use the Builder pattern. For example, when creating a `Pizza` object, the `size` could be a required parameter in the builder's constructor, while optional toppings like `cheese` or `pepperoni` can be added using fluent methods. This approach avoids the 'Telescoping Constructor' anti-pattern and results in highly readable client code."

---

### Example 2: The Framework View 🛠️ (`StringBuilder`)

**The Scenario:** "Mawa, Java lo manam strings ni kalapadaniki `StringBuilder` vaadutam kada? `sb.append("Hello").append(" World");` ani. Idi chusava? It looks familiar!"

**The Solution:** Yes! `java.lang.StringBuilder` is a perfect, built-in example of the Builder pattern.
-   The **Builder** is the `StringBuilder` class itself.
-   The **Product** is the final `String` object.
-   The `append()` methods are the fluent methods that modify the builder's internal state.
-   The `toString()` method is the final `build()` method that returns the product.

```java
// How StringBuilder works conceptually
public final class StringBuilder {
    private char[] value; // internal state
    private int count;

    public StringBuilder append(String str) {
        // ... logic to append the string ...
        return this; // Returns itself for chaining!
    }

    // This is the "build()" method
    public String toString() {
        return new String(value, 0, count);
    }
}
```

**Interview Power Move 💪:**
> "A great example of the Builder pattern in the JDK is the `StringBuilder` class. It allows for the efficient construction of a string object. Each `append()` call modifies the internal state of the `StringBuilder` and returns a reference to itself, creating a fluent API. The final `toString()` method acts as the `build()` method, returning the immutable `String` product."

---

### Example 3: The Backend Scenario 🏭 (SQL Query Builder)

**The Scenario:** "Mawa, mana reporting service lo, users dynamic filters tho reports generate chestaru. Ee filters ni batti manam oka complex SQL query ni build cheyali. `SELECT ... FROM ... WHERE ... GROUP BY ... ORDER BY ...`. String concatenation tho `+` cheste, adi chala messy ga and SQL injection ki vulnerable ga untundi."

**The Solution:** Oka `SqlQueryBuilder` create cheddam.

```java
public class SqlQueryBuilder {
    private String select = "*";
    private String from;
    private String where;
    private String orderBy;

    public SqlQueryBuilder(String fromTable) {
        this.from = fromTable;
    }

    public SqlQueryBuilder select(String fields) {
        this.select = fields;
        return this;
    }

    public SqlQueryBuilder where(String condition) {
        this.where = condition;
        return this;
    }

    public SqlQueryBuilder orderBy(String field) {
        this.orderBy = field;
        return this;
    }

    public String build() {
        StringBuilder query = new StringBuilder("SELECT " + select + " FROM " + from);
        if (where != null) {
            query.append(" WHERE " + where);
        }
        if (orderBy != null) {
            query.append(" ORDER BY " + orderBy);
        }
        return query.toString() + ";";
    }
}
```

**Interview Power Move 💪:**
> "In a reporting module I worked on, we needed to dynamically construct SQL queries based on user-selected filters. I implemented an `SqlQueryBuilder` using the Builder pattern. This allowed us to construct complex queries step-by-step in a readable way, and it also helped in preventing SQL injection vulnerabilities by centralizing the query construction logic, where we could later add parameterization."

---

### Example 4: The Unconventional Use-Case 🎮 (Test Data Builder)

**The Scenario:** "Mawa, manam unit tests rastunnam. Prati test ki, manam `User` object ni create cheyali. `User user = new User(); user.setName("test"); user.setRole("admin"); ...` ila prati sari set cheyadam chala repetitive ga undi."

**The Solution:** Create a dedicated Builder for test data. This is a very common practice in modern testing.

```java
// TestDataBuilder for User class
public class UserTestDataBuilder {
    private String name = "Default Test User";
    private String role = "USER";
    private boolean isActive = true;

    public UserTestDataBuilder withAdminRole() {
        this.role = "ADMIN";
        return this;
    }

    public UserTestDataBuilder withInactiveStatus() {
        this.isActive = false;
        return this;
    }

    public User build() {
        User user = new User();
        user.setName(this.name);
        user.setRole(this.role);
        user.setActive(this.isActive);
        return user;
    }
}

// In a JUnit Test
// @Test
// public void testAdminFeature() {
//     User adminUser = new UserTestDataBuilder().withAdminRole().build();
//     // ... now use this adminUser in your test
// }
```

**Interview Power Move 💪:**
> "The Builder pattern is not just for production code; it's incredibly powerful for writing clean and maintainable tests. I often use the **Test Data Builder** pattern, which is a specific application of the Builder. It allows you to create complex test objects with specific states in a very readable way, hiding the default boilerplate setup. For example, `new UserTestDataBuilder().withAdminRole().build()` is much clearer than setting 10 fields manually."

---

### Example 5: The Anti-Pattern / Pro-Move 🚨 (Builder vs. Setters & Immutability)

**The Scenario:** "Mawa, manam Builder బదులుగా, oka default constructor petti, setters use cheyochu kada? `User user = new User(); user.setName("Jules");` Ee approach tho problem enti?"

**The Problem:** The JavaBeans approach (constructor + setters) creates **mutable** objects. Ante, object create ayyaka kuda daani state ni change cheyochu. Idi multi-threaded applications lo chala problems create chestundi.

**The Pro-Move:** Use Builder to create **immutable** objects.

```java
// An IMMUTABLE User class
public final class User { // final class
    private final String name; // final fields
    private final int age;

    private User(UserBuilder builder) {
        this.name = builder.name;
        this.age = builder.age;
    }

    // NO SETTERS!
    public String getName() { return name; }
    public int getAge() { return age; }

    public static class UserBuilder {
        // ... builder implementation ...
        public User build() {
            // Can add validation here before creating the object
            if (age < 18) throw new IllegalStateException("User must be 18 or older");
            return new User(this);
        }
    }
}
```

**Interview Power Move 💪:**
> "A key advantage of the Builder pattern over the JavaBeans approach with setters is its ability to create **immutable objects**. By making the product class's fields `final` and providing no public setters, we can ensure that once an object is built, its state can never be changed. This makes the object inherently thread-safe and the overall system more predictable and reliable. The `build()` method also provides a perfect place to enforce validation logic before the object is even created."

Mawa, ee 5 examples tho, nuvvu ippudu Builder pattern lo pro. Complex objects ni build cheyadam ippudu neeku chala easy! 😎

Next, unna object laage, kottha object ni create cheyadam (cloning) elaano chuddam. Get ready for the **Prototype Pattern**! 🐑🐑✨