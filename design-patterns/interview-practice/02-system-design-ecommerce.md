# Day 9: System Design with Patterns - E-commerce Checkout 🛒

Welcome to Day 9! Ippudu manam individual patterns ni kalipi, oka complete system ni high-level ga ela design cheyalo chuddam. This is a very common type of system design interview question for mid-level roles.

**Problem:** Design the checkout system for an e-commerce website.

---

## Step 1: Understand the Requirements

A checkout system typically involves:
1.  Collecting payment from the user.
2.  Verifying that the items are in stock.
3.  Calculating shipping costs.
4.  Placing the order.
5.  Notifying the user and other internal systems (like inventory).
6.  The process should be simple for the client (the UI layer).

## Step 2: Identify the Actors and Patterns

Let's break down the problem and map design patterns to each part.

### 1. The Core Checkout Process: **Facade Pattern**

The client (UI controller) shouldn't have to deal with the complexity of `PaymentService`, `InventoryService`, `ShippingService`, etc. We need a single, simple entry point.

-   **Pattern:** **Facade**
-   **Implementation:** We'll create an `OrderFacade` class. It will have one primary method: `placeOrder(cart, userDetails)`. This method will orchestrate all the complex interactions between the various backend services.

### 2. Handling Payments: **Factory & Strategy Patterns**

Users can pay with Credit Card, PayPal, Google Pay, etc. The system should be extensible to support new payment methods in the future.

-   **Pattern 1: Factory Pattern**
    -   **Why?** To create different payment gateway objects without the client knowing the concrete classes.
    -   **Implementation:** A `PaymentGatewayFactory` that returns a `PaymentGateway` interface. `PayPalGateway`, `StripeGateway` will be the concrete products.

-   **Pattern 2: Strategy Pattern**
    -   **Why?** The `Order` object can *have* a payment strategy. This is slightly different from the factory. The factory creates it, but the context (Order) *uses* it as a strategy.
    -   **Implementation:** The `Order` object would be configured with a `PaymentStrategy`. The `processPayment()` method would simply call `paymentStrategy.pay(amount)`.

### 3. Calculating Shipping: **Strategy Pattern**

Shipping costs can vary based on the method: Standard, Express, International.

-   **Pattern:** **Strategy**
-   **Why?** To encapsulate different shipping calculation algorithms and make them interchangeable.
-   **Implementation:** Create a `ShippingStrategy` interface with a `calculate(cart)` method. `StandardShipping`, `ExpressShipping` will be concrete strategies. The client can select a strategy, and the `OrderFacade` will use it.

### 4. Notifying Everyone: **Observer Pattern**

When an order is successfully placed, several things need to happen:
-   The inventory system needs to be updated.
-   An email confirmation must be sent to the user.
-   An analytics event should be logged.

-   **Pattern:** **Observer**
-   **Why?** To create a one-to-many dependency. The `OrderService` (the Subject) state changes to "Placed", and all interested parties (Observers) get notified. This is very loosely coupled.
-   **Implementation:** The `OrderService` will be the `Subject`. We'll have `InventoryObserver`, `EmailObserver`, and `AnalyticsObserver` that all implement the `OrderObserver` interface. When `orderService.placeOrder()` is successful, it calls `notifyObservers()`.

### 5. Database Connection: **Singleton Pattern**

The entire application needs to talk to a database, and we want to manage the connection pool efficiently.

-   **Pattern:** **Singleton**
-   **Why?** To ensure there is only one instance of the `DatabaseConnectionPool` throughout the application, providing a global point of access.
-   **Implementation:** A standard thread-safe Singleton implementation (like Bill Pugh) for the `DatabaseConnectionPool` class.

### 6. Order Processing Job: **Command Pattern**

Sometimes, order processing can be a long-running task that we might want to run in the background, make it retryable, or even undoable (in case of payment failure after stock deduction).

-   **Pattern:** **Command**
-   **Why?** To encapsulate the entire order placement request into a standalone object.
-   **Implementation:** Create an `PlaceOrderCommand` that takes the order details. This command can be put into a queue, and a background worker can process it. This also allows for easy logging and retries. If we add an `undo()` method, we can reverse the steps if a later step fails.

## Step 3: High-Level Diagram

```mermaid
classDiagram
    class OrderFacade {
        +placeOrder()
    }
    class PaymentGatewayFactory {
        +createGateway(type)
    }
    class ShippingStrategy {
        <<interface>>
        +calculate()
    }
    class OrderService {
        +registerObserver(obs)
        +notifyObservers()
    }
    class OrderObserver {
        <<interface>>
        +update(order)
    }
    class DatabaseConnectionPool {
        <<Singleton>>
        +getConnection()
    }
    class PlaceOrderCommand {
        <<Command>>
        +execute()
    }

    OrderFacade --> PaymentGatewayFactory
    OrderFacade --> ShippingStrategy
    OrderFacade --> OrderService
    OrderService o-- "many" OrderObserver
    OrderFacade --> PlaceOrderCommand
    OrderFacade --> DatabaseConnectionPool
```

## Step 4: Explaining Trade-offs

-   **Why Facade?** "I chose Facade to decouple the client (UI) from the complex checkout subsystem. This makes the client code much simpler and allows us to change the backend services without affecting the client."
-   **Why not just one big `OrderService`?** "While we could put all the logic in one class, that would violate the Single Responsibility Principle. Using patterns like Strategy for payments and shipping, and Observer for notifications, makes the system more modular, testable, and compliant with the Open/Closed Principle. We can add new shipping methods or notification types without modifying existing code."

---

**Next Up:** Let's design another common system: a generic Notification Service. This will involve a different set of patterns! 🚀