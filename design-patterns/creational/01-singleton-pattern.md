# Creational Patterns: Singleton  SINGLE ga undali! 😎

Welcome back! Mana foundation strong ayyindi kabatti, ippudu manam first and most famous creational pattern loki enter avtunnam: **The Singleton Pattern**.

## Singleton Ante Enti?

Ee pattern peru lone meaning undi. "Single".

> The Singleton Pattern ensures a class has only one instance and provides a global point of access to it.

Ante, oka class ki manam **okate okka object** create cheyagalam. Enni sarlu try chesina, ade single object vastundi.

Imagine a country has only one president. The "President" is a singleton.

### Ekkada Vaadali? (When to Use)

System lo okkate undalsina resources ki idi perfect.

-   **Database Connections:** Prati sari kotta connection create cheyakunda, unna connection pool lone okati vaadukuntam.
-   **Logger:** Application antha oke logger instance use cheste, logs anni central ga manage cheyochu.
-   **Configuration Manager:** App settings ni load chese object okkate undali, lekapote inconsistent ga untundi.
-   **Hardware access:** System lo unna printer or graphics card ki access okate point nunchi undali.

### The Core Idea

Singleton implement cheyadaniki 3 rules follow avvali:

1.  **Private Constructor:** Bayata nunchi `new MyClass()` ani evaru call cheyakunda cheyali.
2.  **Private Static Instance:** Class lopalane, a class ki సంబంధించిన static variable lo single instance ni store cheyali.
3.  **Public Static Method:** Aa single instance ni bayata prapanchaniki ivvadaniki `getInstance()` lanti public static method okati undali.

Let's see a diagram to understand this better.

```mermaid
classDiagram
    class Singleton {
        -Singleton()
        -instance: Singleton
        +getInstance(): Singleton
    }

    class Client {
        +doSomething()
    }

    Client --> Singleton : requests instance
```

---

## Implementations: The Fun Part! 💻

Singleton lo chala variations unnayi, especially thread-safety vishayam lo. Interviews lo ekkuva adigedi ikkade!

### 1. Eager Initialization (Mundhe Ready ga undu)

Application start avvagane instance create aipotundi. Simple and thread-safe by default.

```java
// EagerSingleton.java
public class EagerSingleton {

    // 1. Private static instance created at class loading time
    private static final EagerSingleton instance = new EagerSingleton();

    // 2. Private constructor
    private EagerSingleton() {
        System.out.println("Eager Singleton instance created.");
    }

    // 3. Public static method to get the instance
    public static EagerSingleton getInstance() {
        return instance;
    }

    public void showMessage() {
        System.out.println("Hello from Eager Singleton! Hashcode: " + this.hashCode());
    }
}
```

-   **Pros:** Simple, thread-safe.
-   **Cons:** Application start-up lo resource waste avvochu if ee object avasaram lekapoina create avutundi.

### 2. Lazy Initialization (Avasaram Unte Ne)

`getInstance()` call chesinappudu matrame object create avutundi.

```java
// LazySingleton.java
public class LazySingleton {

    private static LazySingleton instance;

    private LazySingleton() {
        System.out.println("Lazy Singleton instance created.");
    }

    public static LazySingleton getInstance() {
        if (instance == null) {
            instance = new LazySingleton();
        }
        return instance;
    }

    public void showMessage() {
        System.out.println("Hello from Lazy Singleton! Hashcode: " + this.hashCode());
    }
}
```

-   **Pros:** On-demand creation.
-   **Cons:** **NOT THREAD-SAFE!** Rendu threads okesari `if (instance == null)` check cheste, rendu kotta objects create avtayi. Singleton rule break!

### 3. Thread-Safe Lazy Initialization (Synchronized Method)

Lazy initialization ni thread-safe cheyadaniki `getInstance()` method ni `synchronized` cheddam.

```java
// ThreadSafeLazySingleton.java
public class ThreadSafeLazySingleton {

    private static ThreadSafeLazySingleton instance;

    private ThreadSafeLazySingleton() {}

    // synchronized makes this method thread-safe
    public static synchronized ThreadSafeLazySingleton getInstance() {
        if (instance == null) {
            instance = new ThreadSafeLazySingleton();
        }
        return instance;
    }
}
```

-   **Pros:** Thread-safe.
-   **Cons:** **Performance issue.** Okasari object create ayyaka kuda, prati call ki lock acquire cheyadam valla performance taggutundi. Overkill!

---

## Interview Traps & Advanced Implementations 🎯

### 4. Double-Checked Locking (The Smart Way)

Performance issue ni solve cheyadaniki vachinde ee pattern. `synchronized` block ni lopaliki teeskelli, `null` check ni rendu sarlu pedatam.

```java
// DoubleCheckedSingleton.java
public class DoubleCheckedSingleton {

    // volatile is important here!
    private static volatile DoubleCheckedSingleton instance;

    private DoubleCheckedSingleton() {}

    public static DoubleCheckedSingleton getInstance() {
        // First check (no lock)
        if (instance == null) {
            // synchronized block only if instance is null
            synchronized (DoubleCheckedSingleton.class) {
                // Second check (with lock)
                if (instance == null) {
                    instance = new DoubleCheckedSingleton();
                }
            }
        }
        return instance;
    }
}
```

-   **Why `volatile`?** Idi chala important interview question! `volatile` keyword guarantee chestundi, multiple threads `instance` variable ki correct value ne chustayani (memory consistency errors prevent chestundi).
-   **Pros:** High performance and thread-safe.
-   **Cons:** Koncham complex to understand.

### 5. Bill Pugh Singleton (The Pro Way)

Idi most widely recommended approach. Idi chala simple, clean, and thread-safe without using `synchronized` or `volatile`.

```java
// BillPughSingleton.java
public class BillPughSingleton {

    private BillPughSingleton() {}

    // Private static inner class to hold the instance
    private static class SingletonHelper {
        private static final BillPughSingleton INSTANCE = new BillPughSingleton();
    }

    public static BillPughSingleton getInstance() {
        return SingletonHelper.INSTANCE;
    }
}
```

-   **How it works?:** Inner static class `SingletonHelper` anedi `getInstance()` method call chesevaraku load avadu. JVM class loading mechanism valla idi automatically thread-safe.
-   **Pros:** Clean, simple, lazy-loaded, and thread-safe. Best of all worlds!
-   **Cons:** Almost none.

---

## Exercise Time! 🏋️‍♂️

Time to get your hands dirty!

**Task:** Create a `ConfigurationManager` class that is a Singleton.
1.  Implement it using **Eager**, **Double-Checked Locking**, and **Bill Pugh** methods (3 separate classes).
2.  Add a method `getSetting(String key)` that returns a dummy value.
3.  Create a `Main` class with multiple threads to test if each implementation truly creates only one instance.
4.  Write comments explaining the trade-offs of each approach you implemented.

---

### Interview Trap Question 🚨

Interviewer meeku ee code snippet chupinchi adugutadu:
"What's wrong with this Singleton implementation if the class is `Serializable`?"

```java
public class SerializableSingleton implements Serializable {
    // some singleton implementation...
}
```

**Answer:** When you deserialize a Singleton object, it creates a **new instance**, breaking the pattern! To fix this, you need to implement the `readResolve()` method.

```java
protected Object readResolve() {
    return getInstance();
}
```

---

Phew! Singleton mida full clarity vachindani anukuntunna. We covered everything from basic to pro-level implementations.

**Cliffhanger:** Ok, manam object ni create cheyadam control chesam. Kani object creation process chala complex ga unte? Anni parameters constructor lo pass cheyadam chala ugly ga untundi kada? 🤔 How do we solve this? Let's find out in the **Builder Pattern**! But wait, before that, let's see how to create objects without even knowing which exact class to create. Confused? Welcome to the **Factory Pattern**! Next up! 🏭✨