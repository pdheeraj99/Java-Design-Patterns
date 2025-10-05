# Structural Patterns: Adapter - The Translator! 🔌

Namaste, architects of code! 🙏 Manam creational patterns tho object creation ni master chesam. Ippudu, manam create chesina ee objects and classes ni pedda structures ga ela organize cheyalo nerchukundam. Welcome to **Structural Patterns**!

First, manam chudaboye pattern **Adapter**.

### The Problem: Incompatible Interfaces

Imagine this scenario: Meeku America vellaru, kani mee daggara unna phone charger Indian style plug tho undi. Adi US wall socket ki fit avadu. Ee situation lo meerem chestaru? Okka **travel adapter** kontaru. Aa adapter, mee Indian plug ni US socket tho pani chesela chestundi.

Software lo kuda ilanti situations vastayi.
-   Manam oka kotta third-party library ni vaadali anukuntunnam, kani daani method names, parameters mana application vaade daaniki different ga unnayi.
-   Manam oka legacy system tho interact avvali, daani interface chala old ga undi.

Ee "incompatible interfaces" problem ni solve cheyadanike manam **Adapter Pattern** ni vaadutam.

> The Adapter Pattern converts the interface of a class into another interface clients expect. Adapter lets classes work together that couldn't otherwise because of incompatible interfaces.

Simple ga cheppalante, idi oka **translator** or **middleman** laaga pani chestundi.

---

## The Core Idea: Wrap and Translate

Adapter pattern lo, manam oka "wrapper" class (the Adapter) create chestam. Ee class, mana application expect chese interface (`Target`) ni implement chestundi. Lopalane, adi asalu object (`Adaptee`) ni wrap chesi, daaniki calls ni translate chestundi.

```mermaid
classDiagram
    class Client {
        +processPayment(gateway: ModernPaymentGateway)
    }
    class ModernPaymentGateway {
        <<interface>>
        +pay(amount: double)
    }
    class PaymentAdapter {
        -legacyGateway: LegacyPaymentSystem
        +pay(amount: double)
    }
    class LegacyPaymentSystem {
        +processTransaction(value: double)
    }

    Client --> ModernPaymentGateway
    PaymentAdapter ..|> ModernPaymentGateway : implements
    PaymentAdapter o-- LegacyPaymentSystem : wraps
```

### Let's Code it!

Manam oka e-commerce application build chestunnam anukondi. Mana app antha `ModernPaymentGateway` interface ni vaadutundi.

**Step 1: The Target Interface (What our client expects)**

```java
// ModernPaymentGateway.java (Target)
public interface ModernPaymentGateway {
    void pay(double amount);
}
```

**Step 2: The Adaptee (The incompatible, legacy class)**

Manaki `LegacyPaymentSystem` ane oka old library undi. Daani code ni manam marchalemu.

```java
// LegacyPaymentSystem.java (Adaptee)
public class LegacyPaymentSystem {
    public void processTransaction(double value) {
        System.out.println("Legacy Gateway is processing a transaction of: " + value);
    }
}
```
Chusara? Method name (`processTransaction` vs `pay`) and may be parameter names (`value` vs `amount`) different ga unnayi.

**Step 3: The Adapter Class**

Ippudu manam ee renditini kalipadaniki oka Adapter create chestam.

```java
// PaymentAdapter.java (Adapter)
public class PaymentAdapter implements ModernPaymentGateway {

    // The adapter holds a reference to the adaptee.
    private final LegacyPaymentSystem legacyGateway;

    public PaymentAdapter(LegacyPaymentSystem legacyGateway) {
        this.legacyGateway = legacyGateway;
    }

    @Override
    public void pay(double amount) {
        // The adapter translates the call from the target interface to the adaptee's interface.
        System.out.println("Adapter is translating the 'pay' call...");
        legacyGateway.processTransaction(amount);
    }
}
```

**Step 4: The Client Code**

Client ki asalu `LegacyPaymentSystem` undanina vishayam kuda teliyadu. Adi kevalam `ModernPaymentGateway` interface thone matladutundi.

```java
// ECommerceApp.java (Client)
public class ECommerceApp {
    public static void main(String[] args) {
        // The client wants to use a ModernPaymentGateway.

        // We have a legacy system object.
        LegacyPaymentSystem legacySystem = new LegacyPaymentSystem();

        // We can't pass it directly to our app. So, we wrap it in an adapter.
        ModernPaymentGateway gatewayAdapter = new PaymentAdapter(legacySystem);

        // Now, the client can use the legacy system through the adapter seamlessly.
        System.out.println("Client is making a payment...");
        gatewayAdapter.pay(150.75);
    }
}
```
**Output:**
```
Client is making a payment...
Adapter is translating the 'pay' call...
Legacy Gateway is processing a transaction of: 150.75
```
Success! Manam unna legacy code ni marchakunda, mana kotta system lo integrate cheyagaligam.

---

## Interview Focus: Common Questions

-   **"How would you integrate a third-party library with a different API?"**
    -   This is a direct prompt to use the Adapter pattern. Explain how you'd create an adapter that implements your system's required interface and wraps the third-party library's object.

-   **Adapter vs. Facade:**
    -   **Adapter** changes an interface to make it compatible with another. Its purpose is **translation**.
    -   **Facade** provides a simplified, high-level interface to a complex subsystem. Its purpose is **simplification**.

-   **Adapter vs. Bridge:**
    -   **Adapter** is used *after the fact*. You have existing classes with incompatible interfaces and you want to make them work together.
    -   **Bridge** is used *upfront*. You are designing your system from scratch to separate an abstraction from its implementation so they can vary independently.

---

**Cliffhanger:** Adapter pattern tho manam existing interfaces ni "adapt" cheyadam chusam. Kani oka vela manam oka object ki, unna code ni modify cheyakunda, **kotta responsibilities or behaviors** add cheyali anukondi? For example, oka file stream ki compression, tarvata encryption add cheyali... ela? 🤔 Ee "wrapping" idea ni inko level ki teeskelle pattern ye **The Decorator Pattern**. Let's go decorate some objects! 🎨✨