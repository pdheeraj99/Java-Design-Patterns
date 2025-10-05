# Creational Patterns: Builder - The Complex Object Constructor! 👷‍♂️🛠️

Hey there! Manam object creation ni chala విధాలుగా chusam. Kani, oka object create cheyadaniki chala parameters unte paristhiti enti?

### The Problem: The "Telescoping Constructor" Anti-Pattern

Imagine manam oka `User` object create chestunnam. Daani lo chala fields unnayi, andulo konni required, konni optional.

-   **Required:** `username`, `email`
-   **Optional:** `firstName`, `lastName`, `phoneNumber`, `address`, `bio`

Ee object ni create cheyadaniki manam constructors ela raastam?

```java
// Anti-Pattern: Telescoping Constructors
public class User {
    private String username;    // required
    private String email;       // required
    private String firstName;   // optional
    private String lastName;    // optional
    private String phoneNumber; // optional
    private String address;     // optional

    public User(String username, String email) {
        this(username, email, null, null, null, null);
    }

    public User(String username, String email, String firstName) {
        this(username, email, firstName, null, null, null);
    }

    public User(String username, String email, String firstName, String lastName) {
        this(username, email, firstName, lastName, null, null);
    }

    // ...and so on for every combination...

    public User(String username, String email, String firstName, String lastName, String phoneNumber, String address) {
        this.username = username;
        this.email = email;
        this.firstName = firstName;
        this.lastName = lastName;
        this.phoneNumber = phoneNumber;
        this.address = address;
    }
}
```

Client code lo object create cheyadam chala confusing ga untundi:
`User user = new User("jules", "j.dev@example.com", "Jules", null, "1234567890", null);`

Ee code chala `null` values tho nindi poyi, readability debba tintundi. Ee problem ni "Telescoping Constructor" anti-pattern antaru.

Inko approach JavaBeans style, ante default constructor petti, setters use cheyadam.
`User user = new User(); user.setUsername("jules"); user.setEmail("j.dev@example.com");`
Kani deenitho object creation multiple steps lo jarugutundi, and object state inconsistent ga undochu (required fields set cheyakapovachu).

Ee rendu problems ki solution ye **The Builder Pattern**.

> The Builder Pattern separates the construction of a complex object from its representation so that the same construction process can create different representations.

Simple ga cheppalante, manam object ni direct ga కాకుండా, oka **helper object (the Builder)** dwara step-by-step ga build chestam.

---

## The Core Idea: Use a Helper to Build

Builder pattern lo 4 main components untayi:
1.  **Product:** The complex object we want to build (e.g., `User`).
2.  **Builder Interface:** Step-by-step construction methods ni define chestundi.
3.  **Concrete Builder:** Builder interface ni implement chesi, asalu object ni create chesi, track chestundi.
4.  **Director (Optional):** A class that knows how to build an object using a builder.

Modern Java lo, manam director ni skip chesi, **fluent interfaces** tho builder ni direct ga use chestam.

```mermaid
classDiagram
    class User {
        -username: String
        -email: String
        -firstName: String
        -lastName: String
        +User(builder: UserBuilder)
    }
    class UserBuilder {
        +username: String
        +email: String
        +firstName: String
        +lastName: String
        +UserBuilder(username, email)
        +withFirstName(name): UserBuilder
        +withLastName(name): UserBuilder
        +build(): User
    }
    User "1" *-- "1" UserBuilder : built by
```

### Let's Code it!

**Step 1: The Product Class (`User`)**

`User` class constructor ni `private` chesi, kevalam `UserBuilder` matrame access chesela pedatam.

```java
// User.java (Product)
public class User {
    private final String username;    // required
    private final String email;       // required
    private final String firstName;   // optional
    private final String lastName;    // optional
    private final String phoneNumber; // optional
    private final String address;     // optional

    // Constructor takes a builder
    private User(UserBuilder builder) {
        this.username = builder.username;
        this.email = builder.email;
        this.firstName = builder.firstName;
        this.lastName = builder.lastName;
        this.phoneNumber = builder.phoneNumber;
        this.address = builder.address;
    }

    @Override
    public String toString() {
        return "User{" + "username='" + username + '\'' + ", email='" + email + '\'' + ", firstName='" + firstName + '\'' + ", lastName='" + lastName + '\'' + ", phoneNumber='" + phoneNumber + '\'' + ", address='" + address + '\'' + '}';
    }

    // Static inner Builder class
    public static class UserBuilder {
        private final String username;
        private final String email;
        private String firstName;
        private String lastName;
        private String phoneNumber;
        private String address;

        // Builder constructor for required fields
        public UserBuilder(String username, String email) {
            this.username = username;
            this.email = email;
        }

        // Setter-like methods that return the builder itself (fluent interface)
        public UserBuilder withFirstName(String firstName) {
            this.firstName = firstName;
            return this;
        }

        public UserBuilder withLastName(String lastName) {
            this.lastName = lastName;
            return this;
        }

        public UserBuilder withPhoneNumber(String phoneNumber) {
            this.phoneNumber = phoneNumber;
            return this;
        }

        public UserBuilder withAddress(String address) {
            this.address = address;
            return this;
        }

        // The final build() method that returns the User object
        public User build() {
            return new User(this);
        }
    }
}
```

**Step 2: The Client Code**

Ippudu client code chudandi enta clean ga and readable ga undo!

```java
// Main.java (Client)
public class Main {
    public static void main(String[] args) {
        // Create a user with only required fields
        User user1 = new User.UserBuilder("jules_dev", "jules@example.com")
                .build();
        System.out.println(user1);

        // Create a user with some optional fields
        User user2 = new User.UserBuilder("agent_j", "agent.j@swe.com")
                .withFirstName("Jules")
                .withLastName("The Agent")
                .withPhoneNumber("9876543210")
                .build();
        System.out.println(user2);
    }
}
```
Ee `.` chain chestu velle style ni **fluent interface** antaru. Idi code readability ni chala improve chestundi.

### Advantages of Builder Pattern

1.  **Readability:** Object creation code chala clean ga untundi.
2.  **Immutability:** `build()` method call chesaka, object state ni change cheyalem (if setters levu). This makes the object immutable and thread-safe.
3.  **Reduces Constructor Clutter:** Telescoping constructors avasaram ledu.
4.  **Flexibility:** Step-by-step construction process chala flexible ga untundi.

### Where is it used?

-   `java.lang.StringBuilder` and `StringBuffer`.
-   `java.util.stream.Stream.Builder`.
-   Building complex objects like HTTP requests, database queries, etc.

---

**Exercise Time! 🏋️‍♂️**

Build a `Pizza` object using the Builder pattern.
-   **Required:** `size` (e.g., "Medium")
-   **Optional:** `cheese`, `pepperoni`, `mushrooms`, `olives` (all booleans)
-   Create a `Main` class to build two different types of pizzas.

---

**Cliffhanger:** Okay, manam complex objects ni build cheyadam nerchukunnam. Kani oka vela manaku unna object laage, inko object kavali anukondi? For example, oka `Employee` object undi, daanilo 100 fields unnayi. Manam inko `Employee` create cheyali, just name matrame different. Malli builder tho anni fields set cheyadam waste of time kada? How can we **clone** an existing object to create a new one? 🤔 Ee problem ki solution ye **The Prototype Pattern**. Let's dive into the world of cloning next! 🐑🐑✨