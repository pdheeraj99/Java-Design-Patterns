# Creational Patterns: Factory - The Object Factory! 🏭

Namaste! Singleton tho manam object creation ni control chesam. Ippudu inko super useful pattern chuddam: **The Factory Pattern**.

Object creation logic chala complex ga unappudu or client ki teliyakunda objects create cheyali anukunnappudu, ee pattern life-saver laaga pani chestundi.

Ee module lo manam 3 related concepts chustam, as per our roadmap:
1.  **Simple Factory** (A great starting point)
2.  **Factory Method** (An official GoF Design Pattern)
3.  **Abstract Factory** (Another official GoF pattern for creating families of objects)

Let's start with the simplest one!

---

## Part 1: Simple Factory (The Stepping Stone)

**Important Note:** Simple Factory technically oka design pattern kaadu (GoF book lo undadu), kani idi Factory Method ni ardam chesukovadaniki chala manchi foundation.

### The Problem: Tight Coupling!

Imagine you are building a payment processing system. You have different payment methods.

```java
public interface PaymentGateway {
    void pay(double amount);
}

public class PayPal implements PaymentGateway {
    public void pay(double amount) {
        System.out.println("Processing PayPal payment of: " + amount);
    }
}

public class Stripe implements PaymentGateway {
    public void pay(double amount) {
        System.out.println("Processing Stripe payment of: " + amount);
    }
}
```

Ippudu client code lo, user input batti object create cheyali:

```java
// Client code
public class OrderProcessor {
    public void processOrder(String paymentType, double amount) {
        PaymentGateway gateway;

        // This is the problem area!
        if (paymentType.equals("paypal")) {
            gateway = new PayPal();
        } else if (paymentType.equals("stripe")) {
            gateway = new Stripe();
        } else {
            throw new IllegalArgumentException("Invalid payment type");
        }

        gateway.pay(amount);
    }
}
```

Ee code lo problem enti?
1.  **Tight Coupling:** `OrderProcessor` (client) direct ga `PayPal` and `Stripe` (concrete classes) mida depend ayyi undi.
2.  **Violates Open/Closed Principle:** Kothaga `CreditCard` payment add cheyalante, `OrderProcessor` class lo `if-else` block ni modify cheyali. Unna code ni touch cheyalsi vastondi.

### The Solution: Simple Factory

Ee object creation logic antha (`if-else` block) ni oka separate class loki move cheddam. Ade **Simple Factory**.

```mermaid
classDiagram
    class PaymentFactory {
        +createPaymentGateway(type): PaymentGateway
    }
    class OrderProcessor {
        -factory: PaymentFactory
        +processOrder(type, amount)
    }
    class PaymentGateway {
        <<interface>>
        +pay(amount)
    }
    class PayPal {
        +pay(amount)
    }
    class Stripe {
        +pay(amount)
    }

    OrderProcessor --> PaymentFactory : uses
    PaymentFactory ..> PaymentGateway : creates
    PayPal --|> PaymentGateway
    Stripe --|> PaymentGateway
```

Let's write the code for our `PaymentFactory`.

```java
// PaymentFactory.java
public class PaymentFactory {
    public static PaymentGateway createPaymentGateway(String type) {
        if (type.equalsIgnoreCase("paypal")) {
            return new PayPal();
        } else if (type.equalsIgnoreCase("stripe")) {
            return new Stripe();
        }
        // What if we add a CreditCard option tomorrow?
        // We only change THIS file.
        // else if (type.equalsIgnoreCase("creditcard")) {
        //     return new CreditCardPayment();
        // }

        throw new IllegalArgumentException("Payment type " + type + " is not supported.");
    }
}
```

Ippudu mana client code (`OrderProcessor`) chala clean ga aipotundi.

```java
// New Client code
public class OrderProcessor {
    public void processOrder(String paymentType, double amount) {
        // Delegate creation to the factory
        PaymentGateway gateway = PaymentFactory.createPaymentGateway(paymentType);

        // The client doesn't care about which concrete class it is.
        gateway.pay(amount);
    }
}
```

### Advantages of Simple Factory

1.  **Decoupling:** Client code (`OrderProcessor`) ki concrete classes (`PayPal`, `Stripe`) gurinchi teliyakkarledu. Adi just factory ni adugutundi.
2.  **Centralized Logic:** Object creation logic antha okka chota (`PaymentFactory`) undi. So, kothaga `CreditCard` payment add cheyalante, just `PaymentFactory` ni modify cheste saripotundi. Client code remains untouched!

### Disadvantages

Simple Factory kuda Open/Closed principle ni violate chestundi. Endukante, kottha payment type add cheyalante, `PaymentFactory` class ni modify cheyalsi vastondi.

Ee problem ni solve cheyadanike, asaluaina **Factory Method Pattern** vachindi.

---

**Cliffhanger:** `if-else` statements ni modify cheyakunda, kotha payment types ni ela add cheyagalam? How can we make the factory itself extensible without modification? 🤔 The answer lies in the **Factory Method** pattern. Let's explore it next! 🚀