# Creational Patterns: Factory Method - The Real Deal! 🏆

Welcome back! Simple Factory tho manam object creation logic ni centralize chesam. Kani, adi Open/Closed Principle ni violate chestondi ani chusam. Kotha type add cheyalante factory class ni modify cheyali.

Ee problem ki solution ye **Factory Method Pattern**. Idi official "Gang of Four" (GoF) design pattern.

> The Factory Method Pattern defines an interface for creating an object, but lets subclasses decide which class to instantiate. Factory Method lets a class defer instantiation to subclasses.

Confusing ga unda? Don't worry. Simple ga cheppalante, ee pattern lo manam object creation responsibility ni **subclasses** ki istestam.

---

## The Core Idea: Defer to Subclasses

Simple Factory lo `if-else` block undi. Factory Method lo, aa `if-else` ni replace chesi, prathi "case" ki oka separate factory class create chestam.

Let's revisit our payment gateway example.

### The Structure

Instead of one `PaymentFactory`, manam oka abstract `PaymentProcessor` create chestam. Ee `PaymentProcessor` lo oka abstract `createPaymentGateway()` method untundi. Ide mana **factory method**.

```mermaid
classDiagram
    direction LR

    Product <|.. ConcreteProductA
    Product <|.. ConcreteProductB

    Creator <|-- ConcreteCreatorA
    Creator <|-- ConcreteCreatorB

    Creator ..> Product : creates

    class Product {
        <<interface>>
        +operation()
    }
    class ConcreteProductA {
        +operation()
    }
    class ConcreteProductB {
        +operation()
    }

    class Creator {
        <<abstract>>
        +createProduct(): Product
        +someOperation()
    }

    class ConcreteCreatorA {
        +createProduct(): Product
    }
    class ConcreteCreatorB {
        +createProduct(): Product
    }
```

Okay, ee diagram ni mana payment example ki map cheddam.

-   **Product** -> `PaymentGateway`
-   **ConcreteProduct** -> `PayPalPayment`, `StripePayment`
-   **Creator** -> `PaymentProcessor` (abstract class)
-   **ConcreteCreator** -> `PayPalProcessor`, `StripeProcessor`

### Let's Code it!

**Step 1: Product Interface and Concrete Products** (Idi same as before)

```java
// PaymentGateway.java (Product)
public interface PaymentGateway {
    void processPayment(double amount);
}

// PayPalPayment.java (Concrete Product)
public class PayPalPayment implements PaymentGateway {
    @Override
    public void processPayment(double amount) {
        System.out.println("Processing payment of $" + amount + " through PayPal.");
    }
}

// StripePayment.java (Concrete Product)
public class StripePayment implements PaymentGateway {
    @Override
    public void processPayment(double amount) {
        System.out.println("Processing payment of $" + amount + " through Stripe.");
    }
}
```

**Step 2: Abstract Creator with the Factory Method**

Ippudu manam abstract `PaymentProcessor` class create chestam. Deenilo business logic (`processOrder`) and oka abstract factory method (`createPaymentGateway`) untayi.

```java
// PaymentProcessor.java (Creator)
public abstract class PaymentProcessor {

    // The "Factory Method"
    protected abstract PaymentGateway createPaymentGateway();

    public void processOrder(double amount) {
        // 1. Create a payment gateway using the factory method
        PaymentGateway gateway = createPaymentGateway();

        // 2. Use the product to do something
        gateway.processPayment(amount);

        System.out.println("Order processed successfully!");
    }
}
```
Chusara? `processOrder` method ki **ela** `PaymentGateway` create avutundo teliyadu. Adi just factory method ni call chestundi. Aa responsibility subclasses di.

**Step 3: Concrete Creators**

Prathi payment type ki, manam oka concrete creator (subclass) create chestam.

```java
// PayPalProcessor.java (Concrete Creator)
public class PayPalProcessor extends PaymentProcessor {
    @Override
    protected PaymentGateway createPaymentGateway() {
        // Subclass decides which concrete product to create
        return new PayPalPayment();
    }
}

// StripeProcessor.java (Concrete Creator)
public class StripeProcessor extends PaymentProcessor {
    @Override
    protected PaymentGateway createPaymentGateway() {
        // Subclass decides which concrete product to create
        return new StripePayment();
    }
}
```

**Step 4: Client Code**

Client code ippudu chala simple. E type of processor kavalo ade create chesukuntundi.

```java
// Main.java (Client)
public class Main {
    public static void main(String[] args) {
        // We need to process a PayPal order
        PaymentProcessor processor = new PayPalProcessor();
        processor.processOrder(100.0);

        System.out.println("--------------------");

        // Now, we need to process a Stripe order
        processor = new StripeProcessor();
        processor.processOrder(250.0);
    }
}
```

### OCP Achieved!

Ippudu, manam kothaga `CreditCardPayment` add cheyalante em cheyali?
1.  `CreditCardPayment` class create cheyali (`implements PaymentGateway`).
2.  `CreditCardProcessor` class create cheyali (`extends PaymentProcessor`).

Anthe! Unna `PaymentProcessor`, `PayPalProcessor`, or `StripeProcessor` classes ni **e matram modify cheyalsina avasaram ledu**. This is the beauty of the Factory Method pattern. It fully respects the Open/Closed Principle.

### When to Use Factory Method?

-   Oka class object creation ni subclasses ki delegate cheyali anukunnappudu.
-   Client code ki concrete classes gurinchi teliyakudadu anukunnappudu.
-   Frameworks and libraries lo idi ekkuvaga use chestaru (e.g., Spring's `BeanFactory`).

---

**Cliffhanger:** Okay, Factory Method tho manam okka object ni create cheyadam chusam. Kani oka vela manaku related objects **family** kavali anukondi? For example, oka UI library lo, Windows style button, checkbox create cheyali. Inko saari Mac style button, checkbox create cheyali. Ee "family of related objects" ni create cheyadaniki inko powerful pattern undi. Adi ye... **Abstract Factory**! Let's explore this "factory of factories" next! 🏭🏭✨